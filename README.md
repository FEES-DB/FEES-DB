# FEES-DB Database

**Version:** 1.0

## Overview

FEES-DB documents video-based specialist classifications of pharyngeal residue in the valleculae and pyriform sinuses during flexible endoscopic evaluation of swallowing (FEES). Residue severity is represented using the Yale Pharyngeal Residue Severity Rating Scale (YPRSRS).

## Data dictionary

| Variable | Description | Expected values |
| --- | --- | --- |
| `ID` | Sequential video identifier | Video number in ascending order |
| `Video#` | Video filename | MP4 filename |
| `ClassifVAL1` | First specialist classification of vallecular residue | 0–5 |
| `ClassifVAL2` | Second specialist classification of vallecular residue | 0–5 |
| `ClassifSP1` | First specialist classification of pyriform sinus residue | 0–5 |
| `ClassifSP2` | Second specialist classification of pyriform sinus residue | 0–5 |

## Classification scheme

| Code | Meaning |
| --- | --- |
| 0 | Unable to classify residue in the corresponding anatomical region |
| 1 | None |
| 2 | Trace |
| 3 | Mild |
| 4 | Moderate |
| 5 | Severe |

Codes 1–5 correspond to the YPRSRS severity levels. Code 0 indicates an inability to classify and must not be interpreted as absence of residue or as a YPRSRS severity level. The first and second classification fields are retained separately; the source documentation does not specify a consensus or aggregation rule.

## Access and use

Access conditions, permitted uses, and redistribution rights must be confirmed with the dataset rights holder. See [LICENSE.md](LICENSE.md).

## Scientific citation

When using FEES-DB in scientific work, cite the associated article:

Magalhães DDD, Machado LS, Costa BOI, Silva RG, Onofri SMM, Pernambuco L. The development of an open video database to rate pharyngeal residue severity (FEES-DB). *International Journal of Language & Communication Disorders*. doi: 10.1111/1460-6984.70389.

DOI: https://doi.org/10.1111/1460-6984.70389

See [CITATION.md](CITATION.md) for the full author list, BibTeX and classification scale reference. The article DOI is not a separate dataset DOI.

## Reference

Neubauer PD, Rademaker AW, Leder SB. The Yale Pharyngeal Residue Severity Rating Scale: An Anatomically Defined and Image-Based Tool. *Dysphagia*. 2015;30(5):521–528. https://doi.org/10.1007/s00455-015-9631-4. PMID: 26050238.
