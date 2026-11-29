# Gamer Diagnostics / 错误记录器

Gamer DSH Plugin 1.0.8 adds a local diagnostics recorder to the plugin configuration page.

## What is recorded

- QR generation failures (QR_GENERATION_FAILED)
- Desktop pairing service connection failures (PAIRING_SERVICE_UNAVAILABLE)
- Pairing revoke failures (PAIRING_REVOKE_FAILED)
- Uncaught browser errors and unhandled promise rejections

Each record contains an ISO timestamp, severity, stable error code, a short message and (when available) a bounded stack/detail string.

## Where logs are stored

Logs are stored in the DSH plugin page's browser localStorage under gamer.diagnostics.v1. The recorder retains at most 300 records. It does not upload logs automatically.

Open **Gamer → 错误记录器 / Diagnostics** to:

- Review the latest 30 entries.
- Export the full retained log as a JSON file.
- Copy the retained log as JSON.
- Clear local logs.

To request help, export the JSON file and attach it to the support conversation. The assistant cannot directly read localStorage on the user's device until the user exports or shares the log.

## Privacy

The recorder attempts to redact common API-key, token, authorization, password and secret patterns, and truncates long messages/details. This is best-effort redaction, not a guarantee that arbitrary personal information is removed. Review the exported file before sharing it. Pairing QR contents, API keys and passwords should never be pasted into diagnostic messages.

## Limitations

The recorder captures errors raised in the plugin page and the pairing calls made by the plugin UI. It cannot read the desktop runtime's terminal output, operating-system logs, DSH host-process logs or errors from other plugins. Those require separate log collection from the relevant application/runtime.
