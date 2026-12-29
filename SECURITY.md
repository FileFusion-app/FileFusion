# Security Policy

## Local-Only Processing Architecture

FileFusion ([https://filefusion.app](https://filefusion.app)), its official Windows app, and its official browser extensions process all user files, chat archives, and text prompts locally on the user's device.

- **Zero file uploads:** Selected files are never transmitted to FileFusion servers or external APIs.
- **No cloud database:** FileFusion stores no user documents, chat transcripts, or masking lookup tables on any server.
- **Independent verification:** Follow [docs/ZERO_UPLOAD_VERIFICATION.md](./docs/ZERO_UPLOAD_VERIFICATION.md) or [https://filefusion.app/security](https://filefusion.app/security) to inspect network requests and offline behavior directly in browser Developer Tools.

## Reporting a Vulnerability

If you discover a security or privacy issue in [filefusion.app](https://filefusion.app), the FileFusion Windows app, or an official FileFusion browser extension:

1. **Please do not post exploitable security vulnerabilities in public GitHub Issues.**
2. Email **[contact@filefusion.app](mailto:contact@filefusion.app)** with:
   - Affected URL or extension version
   - Browser and operating system
   - Clear steps to reproduce

We review all security reports promptly and will follow up directly.
