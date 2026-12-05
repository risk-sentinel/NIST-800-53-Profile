# CLAUDE.md

## What this repository is

An InSpec (cinc-auditor) profile containing all 1,014 NIST SP 800-53 Rev 5 controls, plus
the Python generator that produces it from NIST's published OSCAL. Every control carries
the NIST control statement, the SP 800-53A assessment procedure, and the discussion text —
and then **skips**. Nothing is automated; a run reports the catalog as *Not Reviewed* in
HDF, which is the intended result, not a bug.

**`controls/`, `inspec.yml`, and `inputs.template.yml` are generated. `inputs.yml` is
generated too, by a separate seeder.** Hand-edits to any of them are lost on the next
regeneration and, for `inputs.yml`, fail CI. Change the generator, then regenerate.

## Commands

```bash
# Run the profile (needs cinc-auditor / inspec on PATH, or the CI container image)
cinc-auditor exec . --input-file inputs.yml --reporter cli
cinc-auditor exec . --input-file inputs.yml --controls AC-2      # one control
cinc-auditor exec . --input-file inputs.yml --tags baseline_moderate

# On a workstation with RVM/rbenv/chruby, prefix every cinc-auditor call:
env -u GEM_HOME -u GEM_PATH cinc-auditor exec . --input-file inputs.yml --reporter cli

# Regenerate controls/, inspec.yml, inputs.template.yml (~16MB OSCAL download)
python3 tools/nist_catalog_to_inspec/generate.py --output . --cache .oscal-cache \
  --ref 78650f02ad9321bb7b817846f8fbd4f2bcd620de
python3 tools/nist_catalog_to_inspec/generate.py --output . \
  --catalog ./NIST_SP-800-53_rev5_catalog.json --no-baselines   # offline

# Regenerate inputs.yml from inputs.template.yml (pure, offline; CI gates for drift)
python3 tools/nist_catalog_to_inspec/seed_sample_odps.py

# Tests
python3 -m pytest tools/nist_catalog_to_inspec/tests/ -q
python3 -m pytest tools/nist_catalog_to_inspec/tests/test_generate.py::test_emitted_ruby_parses
```

Dependencies: `generate.py` is Python stdlib only (YAML is emitted by hand via
`yaml_scalar`/`yaml_block`, deliberately). `seed_sample_odps.py` needs PyYAML. Tests need
pytest; PyYAML is `importorskip`-ed. The profile itself has no `depends:`, no
`libraries/`, and no custom resources — a clone runs as-is.

cinc-auditor is an omnibus install with its own embedded Ruby. A version manager's
`GEM_HOME`/`GEM_PATH` leaks in and makes it load host gems built for a different Ruby ABI,
which fails as `incompatible library version ... openssl.bundle (LoadError)`. Clearing the
two variables is the fix; installing gems into the embedded Ruby is not. See the README's
Prerequisites section.

## Architecture

### Generation pipeline

`tools/nist_catalog_to_inspec/generate.py` fetches NIST's OSCAL catalog plus the four
pre-resolved baseline catalogs from `usnistgov/oscal-content` at a pinned commit, then
`build()` walks every control and enhancement and emits:

- `controls/<ID>.rb` — one file per control, stem is the uppercased OSCAL id
  (`AC-2.rb`, `AC-2.1.rb`), while the InSpec control id is the SP 800-53A display form
  (`AC-2 (1)`). `controls/` is **cleared and rewritten** every run.
- `inspec.yml` — profile metadata plus all 1,600 ODPs declared as `inputs:`.
- `inputs.template.yml` — the same ODPs as a flat worksheet with NIST's raw placeholders.
  Always rewritten.
- `inputs.yml` — seeded once and then never touched by `generate.py`, so organization
  values survive a NIST republish.

`seed_sample_odps.py` is a separate, offline pass that reads `inputs.template.yml` (and
`controls/`) and writes `inputs.yml` with illustrative sample values.

Output is deterministic — no timestamps, no clock reads, stable ordering — so a NIST
republish reviews as a diff rather than as churn. Keep it that way.

### The ODP mechanism

Organization-defined parameters are the reason the control prose is dynamic. OSCAL's
`{{ insert: param, ac-02_odp.01 }}` becomes `#{input('ac_02_odp_01')}` inside a squiggly
heredoc, so control text rewrites itself once `inputs.yml` is filled in. Consequences:

- Every referenced ODP must be declared in `inspec.yml`, or the sentence renders truncated
  at exec time. CI asserts `.inputs | length > 0` on `cinc-auditor json`.
- Literal prose is escaped (`esc_heredoc` escapes `\` and `#{`) before interpolation
  markers are inserted. A quoting regression produces 1,000 unparseable Ruby files, which
  is why the test suite hands emitted controls to `ruby -c`.
- `seed_sample_odps.py` handles two things `generate.py` does not:
  **article collisions** (prose supplies "an", so a value beginning "the …" would render
  "an the …" — it scans the generated controls for these rather than keeping a list), and
  **nested OSCAL inserts** inside parameter text, which it resolves against other seeded
  values and fails loudly if it cannot. The second is a known `generate.py` defect worked
  around in the seeder.

### Deliberate choices — do not "fix" these

- **`impact 0.5` with a skipping `describe`.** This reports *Not Reviewed* in HDF.
  `impact 0.0` would report *Not Applicable*, a different and unearned claim.
- **`desc 'fix'` is stated placeholder text.** 800-53/800-53A publish no remediation; an
  empty field would leave an assessor guessing.
- **Withdrawn controls are skipped** unless `--include-withdrawn`.
- **Baseline membership is a tag** (`baseline_low`/`moderate`/`high`/`privacy`), resolved
  from NIST's own baseline profiles rather than asserted here.
- **`--output` and `--cache` must resolve inside the working tree**; anything outside is
  refused before the first write (`validated_dir`, `resolved_under`).
- **HTTPS only** for fetches; do not weaken TLS verification to work around a Python build
  without a system trust store — set `SSL_CERT_FILE` or pass `--catalog`.
- **`inputs.yml` ships illustrative samples, not anyone's ODPs.** The header says so at
  length; keep that warning intact.

### Source pin

`DEFAULT_REF` is `main`, but real regenerations pin a commit. The current pin
(`78650f02ad9321bb7b817846f8fbd4f2bcd620de`, catalog 5.2.0) is recorded in
`tools/nist_catalog_to_inspec/README.md` — bump it in the same change that regenerates.

## CI gates (`.github/workflows/`)

`profile-lint.yml` runs `ruby -c` over every control in **one** container (not one per
file), `cinc-auditor check` asserting the loaded control count equals the file count
(a profile loading zero controls validates happily), `cinc-auditor json` for load-time
errors, the generator unit tests, an `inputs.yml`-matches-the-seeder drift diff, and a grep
for unresolved `{{ insert:` in shipped artifacts (`inputs.template.yml` is exempt).
Full catalog regeneration is *not* gated — it needs a 16MB third-party download.

`secret-scan.yml` runs TruffleHog verified-only, plus a second job that scans
`tests/trufflehog-fixture/` and **fails if no detection fires** — without it, a regressed
scanner and a clean repo look identical.

The recurring theme in both: a step that assesses nothing while reporting green is treated
as worse than no step. Preserve that when editing workflows.

## Naming

`inspec.yml` carries the revision (`name: nist-800-53-rev5`); the repository name does not.
A Rev 5 → Rev 6 uplift bumps `name:`, the tags, and the release tag — never the repo name.

## Work tracking

Work is tracked on the beads board for this repository (`bd`; embedded Dolt, synced through this
repository's `refs/dolt/data`). In a new clone, run `bd bootstrap` once to fetch the board, and
`git config beads.role maintainer` (or `contributor`). Run `bd prime` at the start of a session:
it prints the workflow and the board's memories, which carry the working agreements. Pull before
and push after claiming or closing a card (`bd dolt pull`, `bd dolt push`). GitHub issues are
imported to cards; pull requests still close them with `Closes #<n>`. If the session-start
`bd prime` output was too large to show and was saved to a file, read that file in full before
starting work.

## No AI-assistant attribution

Commit messages, PR titles and bodies, issue, PR and card comments, code comments and
documentation are written in the project's own voice. Do not name Claude, Claude Code, Anthropic
or any assistant, and do not emit `Generated with …` or `Co-Authored-By: <assistant>` trailers.
A tool default is not an exception: override it, and remove any line that slips through.

Machine-local notes go in `CLAUDE.local.md`, which is not tracked.
