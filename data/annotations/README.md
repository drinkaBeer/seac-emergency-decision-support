# SEAC annotation resources

Included in [data-v1.1.0](https://github.com/drinkaBeer/seac-emergency-decision-support/releases/tag/data-v1.1.0).

## Provenance and intended use

These ten English workbooks were supplied from a working directory explicitly named `SEAC_Annotated_Labels_SYNTHETIC_DEMO`. They are published as **synthetic demonstration resources** for inspecting the annotation schema, sample identifiers, label fields and cross-table structure. Several tables contain illustrative placeholder text such as action/evidence tokens. Columns named `annotator_a`, `annotator_b`, `gold_label` or equivalent describe the table schema; their presence does not establish genuine independent expert assessment. These files have not been verified as the raw annotations underlying the paper's experimental results and must not be represented as such. Row counts below describe supplied records, not validated experimental sample counts.

The [annotation protocol](../../docs/annotation/Annotation_Protocol.pdf) describes task definitions and coding rules. It is a separate methodological document: its discussion of expert procedures does not certify the provenance of these demonstration tables. Reconcile demonstration conventions with original archived annotation records before using them to substantiate empirical claims.

## Files

All supplied filenames and file bytes are retained. Each workbook contains one worksheet; the counts below exclude the header row.

| Workbook | Content | Data rows |
|---|---|---:|
| [Action_Category.xlsx](synthetic_demo/english/Action_Category.xlsx) | Action-category labels | 320 |
| [Action_Transition.xlsx](synthetic_demo/english/Action_Transition.xlsx) | Adjacent-round action transitions | 256 |
| [Citation_Support.xlsx](synthetic_demo/english/Citation_Support.xlsx) | Citation-support assessments | 600 |
| [Cognitive_Status.xlsx](synthetic_demo/english/Cognitive_Status.xlsx) | Epistemic-status labels | 635 |
| [Entity_Recognition.xlsx](synthetic_demo/english/Entity_Recognition.xlsx) | Entity mentions and classifications | 2,473 |
| [Gate_Reference.xlsx](synthetic_demo/english/Gate_Reference.xlsx) | Evidence support, applicability and gate-reference labels | 443 |
| [Incident_State.xlsx](synthetic_demo/english/Incident_State.xlsx) | Incident-state records | 739 |
| [Information_Request.xlsx](synthetic_demo/english/Information_Request.xlsx) | Information-request records | 10 |
| [Relation_Extraction.xlsx](synthetic_demo/english/Relation_Extraction.xlsx) | Directed relation records | 1,250 |
| [Scenarios.xlsx](synthetic_demo/english/Scenarios.xlsx) | Scenario-round observations | 40 |

## Directory layout

```text
data/annotations/
  README.md
  manifest.json
  SHA256SUMS.txt
  synthetic_demo/english/
    <ten original .xlsx filenames>
docs/annotation/
  README.md
  Annotation_Protocol.pdf
```

## Integrity and downloads

[manifest.json](manifest.json) records the repository path, size, SHA-256, worksheet and data-row count of each supplied file. [SHA256SUMS.txt](SHA256SUMS.txt) covers exactly the ten workbooks and protocol; paths are relative to the repository root. Run `sha256sum -c data/annotations/SHA256SUMS.txt` from that root, or compare hashes with PowerShell `Get-FileHash`.

For a single download, use `seac_annotation_resources_v1.1.0.zip` in the release assets. Extract it alongside the existing repository structure; the ZIP includes the workbooks, protocol and accompanying documentation/manifests. The 306-source-document collection and processed evidence/graph snapshots are separate resources described in [data/processed](../processed/README.md).

No workbook or PDF was edited, recalculated or translated during this upload. No API implementation, credentials or connection settings are included.
