# Civil 3D Dynamo Quantity Extraction

A Dynamo graph for extracting geometric measures and counts from a road design opened in Autodesk Civil 3D and organizing the results as construction quantities. It was demonstrated as part of a workflow connecting a digital model, service classification, and cost references.

The graph supports quantity extraction from the model. It does not, by itself, select or validate payable services or cost compositions.

## Workflow

```mermaid
flowchart LR
    A[Civil 3D road design] --> B[Surfaces, alignments, and point groups]
    B --> C[Quantitativos.dyn]
    C --> D[Geometric measures and counts]
    D --> E[Technical checking of units and measurement rules]
    E --> F[Service classification and cost review]
```

## Repository contents

| File | Purpose |
|---|---|
| `Quantitativos.dyn` | Dynamo graph used in the demonstration |
| `README.md` | Inputs, execution steps, checking guidance, and limitations |

No sample project drawing is included. Before publishing project examples or spreadsheets, confirm authorization to share them and remove confidential or identifiable information.

## Requirements

- Autodesk Civil 3D 2026
- Dynamo integrated with Civil 3D, version 4.1.2.5356
- Microsoft Windows
- No external Dynamo packages or custom nodes were required in the demonstrated version

Open the graph in Dynamo integrated with Civil 3D while the source drawing is open.

## What the graph reads

In the demonstrated execution, the user specifies the surface list. The case study used the surfaces `Volume01` and `Estrada_Datum`. The graph also reads alignments and point groups.

- Surfaces and alignments are listed when associated with the `QTO` folder.
- Point groups are queried separately.
- For ordinary surfaces, the graph reads `Surface.Area`.
- For volume surfaces, it reads adjusted cut and fill volumes and may use alternative properties when necessary.
- Alignments are recorded through `Length`, in metres.
- Point groups are recorded by count.
- When a description contains semicolon-separated parts, the workflow can generate separate cut (`.01`) and fill (`.02`) rows. Otherwise, it records only the larger measure; it does not automatically add cut and fill.

## How to run

1. Back up the drawing before running the graph.
2. Open the Civil 3D drawing containing the surfaces, alignments, and point groups to be queried.
3. Confirm that the objects to be listed are associated with the `QTO` folder, as expected by the graph.
4. Open Dynamo integrated with Civil 3D and load `Quantitativos.dyn`.
5. Enter or check the required surface names. The case study used `Volume01` and `Estrada_Datum`; replace them with names from your drawing.
6. Review all inputs and the execution mode before running the graph.
7. Run the graph and check every result and unit before exporting or using the quantities.
8. Record the drawing, Civil 3D, and Dynamo versions, plus every input change.

Confirm the input configuration directly in the supplied `.dyn` file: node names, output paths, and execution mode may vary between versions.

## Checking the output

Before using extracted quantities, verify that:

- each object is associated with the expected surface, alignment, or point group;
- each unit matches the unit shown in the output;
- cut and fill were separated or recorded by the larger measure according to the object description;
- results agree with the drawing properties and the applicable service measurement rule.

Keep the original output and record any unit conversion in separate fields, including the factor applied and its justification. Do not overwrite extracted values without preserving provenance.

## Limitations

The graph does not autonomously classify the payable service and does not determine material category or strength, construction method, equipment, material source, average haul distance, compaction criteria, or contractual measurement rules. Those attributes must come from the design, specifications, or a documented technical decision.

Running the graph is not independent validation of the quantities. Results must be checked by a qualified professional against the native drawing, its properties, and the applicable measurement rules. Service and cost-composition selection requires separate contextual analysis.

The graph was demonstrated in one Brazilian road-earthwork case. Its use in other projects, software versions, disciplines, or jurisdictions was not validated by that demonstration.

## Reproducibility record

For each execution, record at least:

- graph version or identifier;
- Civil 3D and Dynamo versions;
- drawing identifier and date;
- surface and object names used;
- user-changed inputs and options;
- output file and units;
- conversions performed after extraction;
- checks and adjustments made by the responsible professional.

## Related repositories

- [INTERFACE](https://github.com/nicholasborges92/INTERFACE) — local demonstrator for quantities, mappings, and preliminary costs
- [auditoria_nlp_sicro](https://github.com/nicholasborges92/auditoria_nlp_sicro) — audit and text-classification baseline for SICRO records mapped to ABNT NBR 15965

## License

No license has been selected yet. Public access to this repository should not be interpreted as permission to reuse, modify, or redistribute its contents.

---

## Resumo em português

Este repositório contém o grafo Dynamo `Quantitativos.dyn`, desenvolvido para extrair medidas geométricas e contagens de um desenho rodoviário aberto no Civil 3D e organizar os resultados em uma planilha de quantitativos.

O grafo foi utilizado em uma demonstração de integração entre modelo digital, classificação de serviços e referências de custos. Ele auxilia a extração de dados do modelo, mas não seleciona nem valida, por si só, serviços ou composições de custos.

Requisitos da versão demonstrada: Autodesk Civil 3D 2026, Dynamo integrado ao Civil 3D 4.1.2.5356 e Microsoft Windows, sem pacotes externos. Antes de executar, faça uma cópia de segurança do desenho, confira a associação dos objetos à pasta `QTO` e revise os nomes das superfícies e demais entradas.
