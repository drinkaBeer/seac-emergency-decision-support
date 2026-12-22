# seac-emergency-decision-support
Research data and annotation resources for the SEAC emergency decision-support framework

## Knowledge graph and clause-level evidence store

Versioned data packages and restoration instructions are available in [data/processed](data/processed/README.md) and the [data release](https://github.com/drinkaBeer/seac-emergency-decision-support/releases/tag/data-v1.1.0). API services and credentials are not included.

## Source document directories

- [Laws and regulations](data/2_laws_and_regulations)
- [Standards and technical guidelines](data/3_standards_and_technical_guidelines)
- [Accident reports and case studies](data/4_accident_reports_and_case_studies)
- [Emergency plans and response documents](data/5_emergency_plans_and_response_documents)

Directory names are in English; original document filenames are retained. See [the document catalog](data/processed/documents.csv) and [directory mapping](data/processed/folder_name_mapping.json) for current and legacy paths.

## Annotation resources

The [annotation resource catalog](data/annotations/README.md) provides ten English workbooks and the [annotation protocol](docs/annotation/Annotation_Protocol.pdf). The supplied spreadsheets originate from a working directory explicitly named `SYNTHETIC_DEMO` and are released as **synthetic demonstration data**, not verified raw expert annotations supporting the reported experimental results. The catalog documents each workbook's role, data-row count, provenance and SHA-256.

- Workbooks: [data/annotations/synthetic_demo/english](data/annotations/synthetic_demo/english).
- Protocol: [docs/annotation](docs/annotation/README.md).
- Convenient download: [seac_annotation_resources_v1.1.0.zip](https://github.com/drinkaBeer/seac-emergency-decision-support/releases/download/data-v1.1.0/seac_annotation_resources_v1.1.0.zip).

## Latest release

[data-v1.1.0](https://github.com/drinkaBeer/seac-emergency-decision-support/releases/tag/data-v1.1.0) adds these annotation resources. The original filenames and contents of all eleven supplied files are preserved. All 306 source documents and the validated evidence-store/graph ZIPs retain their previous bytes; the older releases remain available. The two processed-data ZIPs intentionally retain their v1.0.0 filenames. API implementations, credentials and connection settings are excluded.
