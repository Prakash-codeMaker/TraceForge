# TraceForge

TraceForge is a local-first agent trace debugging and regression testing tool.

> **Current status:** prototype / hosted-preparation stage. Review the security and deployment documentation before exposing an instance to the public internet.

## What it does

- Ingests recorded agent execution traces.
- Redacts configured secrets before persistence.
- Surfaces evidence-linked failure signals.
- Exports portable regression cases.
- Replays recorded tool responses offline without invoking real external tools.
- Provides a local web interface for inspecting traces, failures, cases, and replay results.

## Quick start (Windows)

1. Extract the release archive.
2. Run `quickstart-windows.bat`.
3. Open `http://127.0.0.1:8741`.
4. On first run, create the owner password in the terminal.

The default owner login identifier is `owner@traceforge.local`; the password is created locally and is not shipped in the repository.

## Security notes

- Do not expose a local development instance directly to the public internet.
- Review `SECURITY.md` and `DEPLOYMENT.md` before deployment.
- Configure a strong unique owner password and keep secrets out of traces.
- Back up the SQLite database and protect the persistent storage.
- This release provides single-owner authentication, not multi-tenant SaaS authentication.

## Development

Run the project's test suite using the commands documented in the development section of the README supplied with the release. See `TEST_REPORT.md` for the verification scope and limitations.

## License

No license is granted by this README. Add an explicit license before inviting external reuse.
