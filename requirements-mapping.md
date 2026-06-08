# Requirements Mapping

How this POC maps to the original design document's objectives, technical considerations, and
success criteria. Items marked "partial" or "next step" are noted honestly.

## Phase 1 objectives

| Objective | Status | How |
|---|---|---|
| Detect new file arrival | Done | SFTP-SSH trigger on a 1-minute interval |
| Confirm file upload is complete | Done | Two size reads with a delay; proceed only if size unchanged |
| Capture metadata | Done | Captured and written to the tracking/audit table |
| Trigger ADF | Done | HTTP POST to ADF createRun REST API |
| Pass metadata into ADF | Done | Sent as pipeline parameters; confirmed received |
| Process file successfully | Done (POC) | Pipeline runs and logs metadata; real ingestion is the production step |
| Log all actions | Done | Run history plus audit table |

## Metadata fields

| Field | Status |
|---|---|
| FI Name | Done (hardcoded for single-folder scope) |
| File Name | Done |
| Full Path | Done |
| File Size | Done (real value from metadata read) |
| Created Date | Partial (uses response date as stand-in) |
| Modified Date | Partial (uses response date as stand-in) |
| Environment | Done |
| Correlation ID | Done (GUID per run) |

## Key technical considerations

| Consideration | Status | Approach used |
|---|---|---|
| File stability validation | Done | "File size unchanged" over a delay |
| Duplicate detection | Done | Metadata tracking table (name-based) |
| Security | Done | Managed Identity + RBAC + Key Vault |
| Auditing | Done | Arrival time, trigger time, ADF run ID, status, failure reason - success and failure paths |
| Alerting | Done | Email on success and failure (marked optional in the doc) |

## Success criteria

| Criterion | Met |
|---|---|
| New file arrival detected automatically | Yes |
| ADF triggered only when work exists | Yes |
| File metadata passed successfully | Yes |
| Processing completes successfully | Yes |
| Duplicate processing prevented | Yes |
| Logging and auditing available | Yes |

## Honest limitations / next steps

- **Content-based duplicate detection.** Current dedup keys on file name. Catching "same
  content under a different name" requires hashing the file bytes, which is best done in an
  Azure Function (the design doc's recommended Phase 2 migration).
- **True event-driven.** The SFTP connector polls on a timer. Genuine push-based events would
  use Blob Storage with Event Grid rather than an SFTP source.
- **Secret-less connectors.** Key Vault holds secrets and the Logic App reads them via managed
  identity, but the SFTP and Table managed connectors still cache their own credentials - a
  Consumption-tier limitation. Standard tier or the Function approach would remove that.
- **Real processing and multi-folder scale** are deliberately out of Phase 1 scope.
