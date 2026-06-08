# Event-Driven SFTP File Detection with ADF Orchestration

A proof of concept that replaces polling-based Azure Data Factory (ADF) pipelines with a
lightweight, event-driven file detection layer built on Azure Logic Apps.

## The problem

Traditionally, ADF runs on a schedule to check whether a new file has arrived in an SFTP
folder. Most of those runs find nothing and exit, wasting compute and adding monitoring noise.

## The approach

Move the "watching" job off ADF and onto a lightweight Logic App. ADF only runs when a file
has actually arrived.

```
File arrives in SFTP folder
        |
        v
Logic App (detection layer)
  - detect new file
  - confirm upload is complete
  - check for duplicates
  - capture metadata
        |
        v
ADF pipeline (processing layer)
  - ingestion / transformation / load
        |
        v
Downstream (SQL / Storage / etc.)
```

## What it does

1. SFTP-SSH trigger detects a new file (polls the folder on a short interval).
2. File-stability check: reads the file size twice with a delay in between and only proceeds
   if the size stopped changing (the file finished uploading).
3. Duplicate detection: looks up a metadata tracking table (Azure Table Storage) by file name;
   if already processed, the run stops without triggering ADF.
4. Triggers ADF via the REST API, authenticated with the Logic App's managed identity
   (no credentials in the workflow).
5. Passes file metadata to ADF as pipeline parameters.
6. Writes an audit record (file name, path, size, arrival time, trigger time, ADF run ID,
   status, failure reason) for both successful and failed runs.
7. Sends an email alert on success and on failure.

## Azure services used

- Azure Logic Apps (Consumption) - detection layer
- Azure Data Factory - processing layer
- Azure Storage with SFTP enabled - the test SFTP source
- Azure Table Storage - duplicate tracking and audit log
- Azure Key Vault - secret storage
- Managed Identity + RBAC - credential-free auth to ADF and Key Vault
- Office 365 Outlook connector - email alerting

## Security

- No credentials embedded in the workflow.
- ADF is called using the Logic App's system-assigned managed identity (Data Factory
  Contributor role, scoped to the one factory).
- Key Vault holds secrets; the Logic App reads them via managed identity (Key Vault Secrets
  User role).

## Repository contents

- `workflow/workflow.json` - the full Logic App workflow definition
- `docs/architecture.md` - architecture and how each requirement is met
- `docs/requirements-mapping.md` - point-by-point mapping to the POC success criteria

## Known limitations and next steps

- Duplicate detection is name-based. True content-based deduplication (file hashing) would
  require migrating the detection layer to an Azure Function, which can read the file bytes.
- "Event-driven" here still uses short-interval polling under the hood (the SFTP connector
  is timer-based). True push would require files landing in Blob Storage with Event Grid.
- The ADF pipeline logs the received metadata; real ingestion/transformation is the
  production step.
- Scope is a single FI folder (Phase 1), with the FI name hardcoded.
