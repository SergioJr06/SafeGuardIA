# SafeGuard IA — Dataset provenance and attribution

**Dataset:** EPI IA, version 1 (27 March 2026; exported 28 March 2026 UTC)  
**Dataset compilation and model training:** Sérgio Eduardo Pereira Fonseca Júnior  
**Compilation record:** [Roboflow project](https://universe.roboflow.com/srgios-workspace-shtzf/epi-ia) · [Version 1](https://universe.roboflow.com/srgios-workspace-shtzf/epi-ia/dataset/1)

This document records the immediate sources of the images imported into the SafeGuard IA project, as reconstructed from the Roboflow annotation batch history. It is a provenance and attribution record, not a license grant. The compiled dataset export previously declared “Public Domain”; that description must not be interpreted as applying to the complete mixed-source collection.

## Source inventory

The counts below are the images recorded in the import batches, before version-level augmentation. Multiple batches from the same project are combined. The licenses are the declarations observed on the linked source project pages during the review, not independent verification of copyright or permission for each underlying image.

| Source project / credited creator | Imported images | Declared license / status |
|---|---:|---|
| [PPE5 — PPE5](https://universe.roboflow.com/ppe5/ppe5-zgtue) | 1,314 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Safety Boot — Mee](https://universe.roboflow.com/mee-rvkqv/safety-boot-hzck2) | 151 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| non boot — piloo (workspace: `piloo`) | 50 | Unverified; exact source page and license not recovered |
| [Earplugs — Willy Alcantara](https://universe.roboflow.com/willy-alcantara/earplugs-c1kb1) | 166 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [Earplugs — lei](https://universe.roboflow.com/lei-w1bza/earplugs-7wavj) | 600 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [PPE 2 - Reduced — EPP Internship](https://universe.roboflow.com/epp-internship-0rrmj/ppe-2-reduced) | 1,656 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| PPE Detection — Projelerim (workspace: `projelerim-7far0`) | 850 | Unverified; source license and underlying image rights require review |
| [apd — TA Desna](https://universe.roboflow.com/ta-desna/apd-xpg9h) | 664 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [PPE4 — PPE4](https://universe.roboflow.com/ppe4/ppe4-c9p7v) | 1,652 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [TA APD — TA Desna](https://universe.roboflow.com/ta-desna/ta-apd) | 600 | Public Domain (as declared by source) |
| [Safety-boots detection — construction PPE dataset](https://universe.roboflow.com/construction-ppe-dataset/safety-boots-detection) | 50 | Public Domain (as declared by source) |
| [Construction Site Safety — Roboflow Universe Projects](https://universe.roboflow.com/roboflow-universe-projects/construction-site-safety) | 314 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| [EPI — Augusto de Lara Projects](https://universe.roboflow.com/augusto-de-lara-projects/epi-1qrdw) | 582 | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Manually uploaded images — reported as self-obtained by the project author | 35 | Author-supplied; individual rights have not been independently checked |
| **Total** | **8,684** | **Mixed provenance; not wholly Public Domain** |

### Summary

| Status | Images |
|---|---:|
| Declared CC BY 4.0 | 7,099 |
| Declared Public Domain | 650 |
| Source license unverified | 900 |
| Author-supplied | 35 |
| **Total** | **8,684** |

The counts match the total shown in the source project inventory. They do not establish the number of individually rights-verified or unique images.

## Dataset preparation and exported version

The source collections were combined into a dataset with 13 detection classes. Images and annotations were exported in YOLOv8 format. The version includes the following preprocessing and training augmentation settings:

- Automatic image orientation, including removal of EXIF orientation information.
- Resize by stretching to 640 × 640 pixels.
- Three outputs per training example.
- Random brightness adjustment from −25% to +25%.
- Gaussian blur up to 2.5 pixels.
- Salt-and-pepper noise affecting up to 1.49% of pixels.

| Exported partition | Images |
|---|---:|
| Training | 20,175 |
| Validation | 1,349 |
| Test | 610 |
| **Total exported (including augmented images)** | **22,134** |

These transformations and the compilation are modifications to the source material; they do not replace the underlying source licenses.

## Unresolved provenance and redistribution

The exact source pages and license records for `piloo/non boot` and `projelerim-7far0/PPE Detection` were not recovered in the review. The import screenshots for the latter show filenames beginning with `istockphoto`, which warrants additional review of the original images and any stock-image permissions. A filename alone does not establish whether the material is licensed or infringes rights.

No permission is asserted for any material with unresolved provenance. Do not treat this document as permission to redistribute the images. Preserve any additional source credits, copyright notices, license notices and disclaimers supplied with the originals. Where appropriate, verify the underlying image rights and applicable privacy or publicity permissions before redistribution. If permission cannot be established, exclude the relevant material from redistributed datasets and consider retraining using verified sources.

## Separation of licenses

- Third-party images and annotations retain their applicable source terms; the source table is intended to preserve attribution information.
- Any license for project code or fine-tuned YOLO weights is separate from the dataset licenses. See [Ultralytics licensing guidance](https://www.ultralytics.com/license) for the underlying YOLO model and software.
- This document does not waive third-party rights, grant a new license for the entire collection, certify compliance, or establish that the exported images are all in the public domain.

For CC BY 4.0 materials, consult the [license deed](https://creativecommons.org/licenses/by/4.0/) and [legal code](https://creativecommons.org/licenses/by/4.0/legalcode).

## Nota em português

Este inventário documenta as fontes imediatas identificadas na auditoria do dataset EPI IA v1. As licenças são declarações dos projetos de origem e não garantias de titularidade de cada imagem. A coleção é composta por fontes com diferentes condições de uso e não deve ser apresentada integralmente como domínio público. Os 900 registros com licença não verificada, as permissões das imagens de terceiros e os direitos associados às fotografias precisam ser revistos antes de eventual redistribuição.
