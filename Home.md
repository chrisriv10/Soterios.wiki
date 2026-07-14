# Soterios Wiki

Version-controlled wiki source for [Soterios](https://github.com/chrisriv10/Soterios). These pages mirror the [GitHub Wiki](https://github.com/chrisriv10/Soterios/wiki) and can be synced by maintainers.

## User guides

- [Installation](Installation) — requirements, download, update, uninstall
- [Dashboard](Dashboard) — health score, status cards, workflow
- [Malware Scanning](Scanning) — scan types, scheduling, reports, cancellation
- [Quarantine](Quarantine) — restore, delete, bulk actions
- [System Audits](Audits) — Windows security checks
- [System Tools](System-Tools) — maintenance utilities
- [Process and Network Monitoring](Process-and-Network-Monitoring) — processes, connections, firewall
- [Password Security](Password-Security) — generator, strength checker, breach checks

## Privacy and support

- [Privacy and Security](Privacy-and-Security) — local-first model, external services, data paths
- [Troubleshooting](Troubleshooting) — common issues and FAQ
- [Glossary](Glossary) — security and app terminology

## Developer documentation

- [Development Guide](Development) — setup, architecture, contributing

## Syncing to GitHub Wiki

Maintainers can copy pages to the wiki git repository:

```bash
git clone https://github.com/chrisriv10/Soterios.wiki.git
cp docs/wiki/*.md Soterios.wiki/
cd Soterios.wiki
git add .
git commit -m "Sync wiki from docs/wiki"
git push
```

GitHub Wiki uses page names without the `.md` extension in links (e.g., `[Installation](Installation)`).

