# Soterios Wiki

Version-controlled wiki source for [Soterios](https://github.com/chrisriv10/Soterios). These pages mirror the [GitHub Wiki](https://github.com/chrisriv10/Soterios/wiki) and can be synced by maintainers.

## User guides

- [Installation](Installation) — requirements, download, update, uninstall
- [Dashboard](Dashboard) — health score, status cards, workflow
- [Malware Scanning](Scanning) — scan types, scheduling, reports, cancellation
- [Quarantine](Quarantine) — restore, delete, bulk actions
- [Windows Debloat](Windows-Debloat) — review and remove optional Store apps for the current user
- [System Audits](Audits) — Windows security checks
- [System Tools](System-Tools) — maintenance utilities
- [Process and Network Monitoring](Process-and-Network-Monitoring) — processes, connections, firewall
- [Password Security](Password-Security) — generator, strength checker, breach checks
- [Browser Extension](Browser-Extension) — local-first credential and phishing protection with explicit online-service controls

## Privacy and support

- [Privacy and Security](Privacy-and-Security) — local-first model, external services, data paths
- [Troubleshooting](Troubleshooting) — common issues and FAQ
- [Glossary](Glossary) — security and app terminology

## Developer documentation

- [Development Guide](Development) — setup, architecture, contributing

## Syncing to GitHub Wiki

Maintainers can sync pages to the wiki git repository with the repository helper (it also converts relative links to GitHub Wiki page URLs):

```bash
npm run sync-wiki
```

For a manual copy, run `node tools/convert-wiki-links.js Soterios.wiki` after copying the Markdown files and before committing.

GitHub Wiki uses page names without the `.md` extension in links (e.g., `[Installation](Installation)`).

