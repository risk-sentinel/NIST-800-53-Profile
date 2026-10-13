# Attributing Results to a Boundary and a Resource

Several scanners assess one system. Each writes its own HDF results document, and each describes what it scanned in its own terms: an image digest, an account number, a repository URL. This guide says which HDF fields to fill so that every one of those documents can be traced to the same authorization boundary and to the same specific resource, and which of those fields the tools read today.

It complements the [label keys reference](label-keys-reference.md), which defines the label keys themselves.

Behaviour described here was checked against `hdf` v3.7.2.

## Two questions, five carriers

Attribution answers two questions: *which boundary does this result belong to*, and *which resource inside it*. HDF answers them in different places, and no single field does both.

| Carrier | Where | Answers | Kind |
|---|---|---|---|
| `systemRef` | results root | Which boundary | Reference to the hdf-system document |
| `componentId` | `components[]` | Which resource | Identity: an RFC 4122 UUID, the join key across documents |
| `labels` | `components[]` and `baselines[]` | Which boundary, which logical component | Grouping: free-form `key: value` strings |
| `externalIds` | `components[]` | Which resource, in another system's terms | Foreign keys, keyed by scheme |
| `resource` / `resourceId` | `baselines[].requirements[].results[]` | Which thing inside the resource | The package, file or URL one result is about |

Each component type also has its own descriptive fields (`arn`, `resourceId`, `hostname`, `imageId`, `url`, `commit`, …). Those are facts the scanner reported about the resource. They are evidence for an identity, not the identity.

The rule that follows from the table: **identity goes in `componentId`, grouping goes in `labels`, and another system's identifier goes in `externalIds`.** A label is never an identity, because two resources may share every label, and an identifier is never a label, because `hdf system create` turns labels into a selector.

## Where labels are allowed

In a results document, labels are allowed in exactly two places, and they do different jobs.

- **`components[].labels`** describe what was assessed. `hdf convert --labels` and `hdf label set` write them, on every component in the document. `hdf label show` and the HTML report display them, and `hdf system create` copies them into the new component's `targetSelector`.
- **`baselines[].labels`** describe a set of findings. `hdf query --baseline-label` filters on them, the MCP `hdf_inspect` tool lists them, and the engine's merge writes `tool`, `toolVersion` and `sourceDocument` there (see [Merge Provenance Keys](label-keys-reference.md#merge-provenance-keys)).

The other document types (system, plan, amendments, evidence package) each allow one `labels` object at the root, describing the document as a whole.

Set the boundary labels in **both** places. A results document does not record which baseline assessed which component, and a multi-source view pools every source's components at the root while keeping the findings under their baselines. The baseline's labels are therefore the only attribution a finding carries once documents are combined:

```bash
hdf query results.json --baseline-label system:Portal-Prod --count
# 0    with the labels on components only
# 16   with the same labels on the baseline
```

## Boundary-level and ephemeral components

Not every component deserves a place in the system document. The test is whether the thing outlives the scan that found it.

| | Boundary-level | Ephemeral |
|---|---|---|
| What it is | A named, lasting part of the system | One short-lived instance of such a part |
| Typical types | `cloudAccount`, `repository`, `application`, `containerPlatform`, `database`, `network`, a long-lived `cloudResource` (a bucket, a load balancer) | `host` in an auto-scaling group, `containerInstance`, a short-lived `cloudResource` (an instance), a per-build `artifact` or `containerImage` digest |
| In the hdf-system document | Declared, with a `componentId` minted once | Not declared one by one |
| `componentId` in results | The declared UUID, the same in every scanner's document | Derived from the instance's own identifier, or omitted |
| Attributed to the boundary by | `componentId` and labels | Labels naming the boundary-level component it is an instance of |
| Its own identity | `componentId` | Type fields (`containerId`, `resourceId`, `arn`, `hostname`) and `externalIds` |

A container image shows both sides. The repository `registry.example.com/portal/web` is boundary-level: it is the thing the system document names. Each digest built from it is ephemeral: record it in the component's `imageId` and `integrity[]`, under the repository's labels.

### Boundary-level components

Mint the UUID once, record it in the system document, and give that same UUID to every scanner's results for the component:

```bash
hdf convert grype.json -o grype.hdf.json \
  --labels system=Portal-Prod,component=WebTier,environment=production \
  --component-id 3f2504e0-4f89-11d3-9a0c-0305e82c3301

hdf convert trivy.json -o trivy.hdf.json \
  --labels system=Portal-Prod,component=WebTier,environment=production \
  --component-id 3f2504e0-4f89-11d3-9a0c-0305e82c3301
```

The shared `componentId` is what makes the two documents describe one resource. The engine's merge keeps one component per `componentId`; components without one are all kept, so the same resource scanned twice appears twice. System drift matches components by `componentId` before it falls back to name, and plans, amendments and evidence packages bind to a component through `componentRef`, which is a `componentId`.

### Ephemeral components

An instance is replaced before anyone can register it, so it borrows its attribution:

- `labels.system` and `labels.component` name the boundary-level component it is an instance of. This is what ties it to the boundary.
- Its type fields and `externalIds` say which instance it was: `hdf label set results.json --external-id aws=i-0abc123def456`.
- A `componentId` is optional. Give it one when two scanners assess the same instance and their results need to line up. Derive it from the instance's own identifier, so that both scanners arrive at the same value without coordinating. A name-based (version 5) UUID does this, and HDF accepts any RFC 4122 UUID:

```bash
python3 -c "import uuid; print(uuid.uuid5(uuid.NAMESPACE_URL, 'arn:aws:ec2:us-east-1:123456789012:instance/i-0abc123def456'))"
```

Deriving the UUID is a convention for producers to agree on, not something HDF defines. Do not use `--generate-component-id` for this: it writes a random UUID, which a second scanner cannot reproduce.

### Inside the resource

`results[].resource` and `results[].resourceId` name the thing one result is about: for example `package` and a purl, `file` and a path, `url` and an address. The converter sets them from the scanner's output, and not every converter does yet. They locate a finding inside a component. They do not identify the component.

## The label set

Use the same values on every component and every baseline of every document for the boundary.

| Key | Value | Notes |
|---|---|---|
| `system` | The system document's `name`, character for character | Names the boundary |
| `component` | The boundary-level component's `name` in the system document | Names the logical component, for an instance as much as for the component itself |
| `environment` | `production`, `staging`, … | |
| `region`, `team` | As they apply | |

Three cautions:

- **Keep identifiers out of labels.** A CMDB asset ID, an ARN or an eMASS ID belongs in `externalIds`. See [External IDs Are Not Labels](label-keys-reference.md#external-ids-are-not-labels).
- **Leave `tool`, `toolVersion` and `sourceDocument` alone on baselines.** The merge writes them and overwrites whatever was there.
- **Expect labels you did not write.** Some converters add their own: `aws-config` writes `account`, `provider` and `region`; `grype` and `trivy` write `architecture`. Keep them; they are the scanner's facts.

## Putting it together

For each source, one conversion and one post-processing step:

```bash
# 1. Convert, stamping the component with the boundary labels and its identity
hdf convert scan-output.json -o scan.hdf.json \
  --labels system=Portal-Prod,component=WebTier,environment=production \
  --component-id 3f2504e0-4f89-11d3-9a0c-0305e82c3301

# 2. Point the document at the boundary and repeat the labels on its baselines
jq --arg ref portal-prod.hdf-system.json '
  .systemRef = $ref
  | .baselines |= map(.labels = ((.labels // {}) + {
      system: "Portal-Prod", component: "WebTier", environment: "production"
    }))' scan.hdf.json > scan.attributed.hdf.json

# 3. Confirm the result is still valid HDF
hdf validate scan.attributed.hdf.json
```

Step 2 uses `jq` because no `hdf` command writes `systemRef` on a results document or labels on a baseline. `(.labels // {}) + {…}` merges, so labels a producer already set are kept.

Then the findings can be selected by boundary and by component:

```bash
hdf query scan.attributed.hdf.json --baseline-label system:Portal-Prod
hdf query scan.attributed.hdf.json --baseline-label 'component:Web*'
```

Repeating `--baseline-label` is OR, not AND: two flags select baselines matching either expression.

`--labels` and `--component-id` apply to every component in the document. They fit a document with one component, which is what most scanners produce. A document with several components needs its identities and labels set by the producer, or one component at a time with `jq`.

## What the tools read today

Some attribution the schema allows is not yet acted on by a command. Plan around these in v3.7.2:

| Field | Read by | Not read by |
|---|---|---|
| `componentId` | merge (one component per id), `hdf diff` of two system documents, `hdf events derive` (the entity key), `componentRef` in plans, amendments and evidence packages | |
| `baselines[].labels` | `hdf query --baseline-label`, MCP `hdf_compliance groupBy=tool`, MCP `hdf_inspect` | `hdf diff --group-by` |
| `components[].labels` | `hdf label show`, `hdf system create`, the HTML report | `hdf query`, `hdf diff --group-by` |
| `targetSelector` | Carried from the system document into a plan, shown by `hdf system info`, compared by system drift | Anything that matches results to a system component |
| `systemRef` on results | The HTML report | `hdf events derive` and `hdf evidence build` take the system document as an argument instead |

Three consequences:

- **`hdf diff --system` groups by baseline name.** It assigns a requirement to a system component when the requirement's baseline is listed in that component's `baselineRefs`. Labels and `targetSelector` play no part, so keep `baselineRefs` in the system document in step with the baseline names the scanners emit.
- **`hdf diff --group-by labels.<key>` does not resolve from either label location.** The group column is empty. Group by `baseline`, or filter with `hdf query --baseline-label` first.
- **`hdf system create` copies every component label into `targetSelector`**, including the ones a converter added, under the bare key (`component`, not `labels.component`). Review the selector after bootstrapping a system document, and remove keys that describe one scan rather than the component, such as `architecture`.
