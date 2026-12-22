# SEAC annotation resources

Included in [data-v1.1.0](https://github.com/drinkaBeer/seac-emergency-decision-support/releases/tag/data-v1.1.0).

## Files

All supplied filenames and file bytes are retained. Each workbook contains one worksheet; the counts below exclude the header row.

| Workbook | Content | Data rows |
|---|---|---:|
| [Action_Category.xlsx](english/Action_Category.xlsx) | Action-category labels | 320 |
| [Action_Transition.xlsx](english/Action_Transition.xlsx) | Adjacent-round action transitions | 256 |
| [Citation_Support.xlsx](english/Citation_Support.xlsx) | Citation-support assessments | 600 |
| [Cognitive_Status.xlsx](english/Cognitive_Status.xlsx) | Epistemic-status labels | 635 |
| [Entity_Recognition.xlsx](english/Entity_Recognition.xlsx) | Entity mentions and classifications | 2,473 |
| [Gate_Reference.xlsx](english/Gate_Reference.xlsx) | Evidence support, applicability and gate-reference labels | 443 |
| [Incident_State.xlsx](english/Incident_State.xlsx) | Incident-state records | 739 |
| [Information_Request.xlsx](english/Information_Request.xlsx) | Information-request records | 10 |
| [Relation_Extraction.xlsx](english/Relation_Extraction.xlsx) | Directed relation records | 1,250 |
| [Scenarios.xlsx](english/Scenarios.xlsx) | Scenario-round observations | 40 |

## Directory layout

```text
data/annotations/
  README.md
  manifest.json
  SHA256SUMS.txt
  english/
    <ten original .xlsx filenames>
docs/annotation/
  README.md
  Annotation_Protocol.pdf
```

## Integrity and downloads

[manifest.json](manifest.json) records the repository path, size, SHA-256, worksheet and data-row count of each supplied file. [SHA256SUMS.txt](SHA256SUMS.txt) covers exactly the ten workbooks and protocol; paths are relative to the repository root. Run `sha256sum -c data/annotations/SHA256SUMS.txt` from that root, or compare hashes with PowerShell `Get-FileHash`.

For a single download, use `seac_annotation_resources_v1.1.0.zip` in the release assets. Extract it alongside the existing repository structure; the ZIP includes the workbooks, protocol and accompanying documentation/manifests. The 306-source-document collection and processed evidence/graph snapshots are separate resources described in [data/processed](../processed/README.md).
