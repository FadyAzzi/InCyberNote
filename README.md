<h1 align="center">InCyberNote</h1>

<p align="center">
  <strong>An incident, threat hunt and advisory case inventory for Windows. Write it up once, find it years later, and keep every case on your own machine or your own file share.</strong>
</p>

<p align="center">
  <img alt="platform" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078d4">
  <img alt="dependencies" src="https://img.shields.io/badge/dependencies-none-brightgreen">
  <img alt="telemetry" src="https://img.shields.io/badge/telemetry-none-555">
</p>

---

## What it is

Incident write-ups usually end up as a folder of Word documents and a
spreadsheet of numbers somebody has to remember to update. A year later nobody
can answer "have we seen this IP before?", "what was our mean time to detect?"
or "which cases involved that account?" without opening every file.

InCyberNote is a record keeper for that work. An analyst writes the case up -
incident, threat hunt, advisory, phishing triage, or anything else there is a
template for - and the application keeps it encrypted, indexed and searchable
for as long as you keep the vault. When somebody needs it, any record or set of
records comes back out as a report.

It is built for analysts, not for an administrator: one installer, no server,
no database to run, no account to create.

---

## Download

Grab the latest **`InCyberNoteInstaller.exe`** from the
[Releases page](https://github.com/FadyAzzi/InCyberNote/releases) or
[Direct Link](https://github.com/FadyAzzi/InCyberNote/releases/latest/download/InCyberNoteInstaller.exe).

Run it and follow the wizard.

**Requirements:** Windows 10 or 11, 64-bit. Nothing else.

Nothing else to install. The installer carries everything InCyberNote needs,
and it works fully offline.

---

## Features

### Write it up

- Nine built-in templates: Incident Report, Threat Hunt, Cyber Security
  Advisory, Phishing Triage, Malware Analysis Note, Vulnerability Note,
  Post-Incident Review, Detection Rule Record and Purple Team Test.
- A properties table at the top - severity, status, TLP, time to detect and
  respond in days, hours and minutes, source of detection, contributors - and
  named sections underneath for the narrative.
- A timeline of events with a date picker and a Now button, a paragraph per
  event, the responder picked from the team's roster, and screenshots on each
  row - pasted from the clipboard or chosen from disk.
- Affected hosts and users as a number, with an optional list of the actual
  hostnames and usernames beside it. Fill the list from a CSV file in one go;
  the application hands out a template with the exact column it reads.
- Evidence attached with its SHA-256, tasks grouped by incident-response phase,
  MITRE ATT&CK techniques, and links between related records.

### Find it later

- A search language: `type:incident status:open severity:<=2 year:2026
  tag:ransomware -tag:test`, plus `ioc:`, `attack:`, `assignee:me`, `since:`,
  `until:` and quoted phrases.
- Filter any list by contributor, source of detection, tool, impact, verdict or
  tag, each a dropdown built from what is actually in your records.
- A dashboard for the period you choose: mean time to detect, median time to
  close, false positive rate, the oldest open case, and every case still open.

### Indicators

Paste a threat report or an alert and the indicators come out of it - IPs,
domains, URLs, hashes, email addresses and more - including defanged forms such
as `hxxp://` and `1.2.3[.]4`. One indicator, every case it has ever appeared in:
the question a folder of documents can never answer.

### Templates

Build your own with sixteen field types and eight section types, export and
import them as `.icnt` files so a whole team uses the same forms. Built-in
templates are never edited in place; editing one makes a copy, and editing a
template makes a new version while existing records stay on the one they were
written against.

### Export

- PDF, HTML, Markdown, plain text and JSON.
- Full, executive summary, or redacted for sharing outside the organisation.
- One record, a filtered set as separate files, or one combined document.
- Reports carry the application's own dark design, and the TLP marking is drawn
  as FIRST TLP 2.0 specifies, at the top and foot of every page.

---

## Working as a team

Put a vault on a **file share** and point everybody's copy at it.

- Two analysts can work the same case at the same time, in different
  sections. Each section is locked while somebody is typing in it, and the other
  person sees whose name is on it.
- Saves appear on the other screens in well under a second where the share
  delivers change notifications, and within a couple of seconds where it does
  not.
- Roles - Admin, Lead, Analyst, Contributor, Reviewer, or your own - come from
  the Windows account, so there is no second login.

Two things it will not do, stated plainly:

- **Sync folders are refused.** A shared vault cannot live in OneDrive,
  SharePoint or Dropbox. Sync clients have no file locking, and two people
  saving at once produce "conflicted copy" files instead of an error.
- **Roles are enforced by the application, not by Windows.** Anybody who can
  reach the vault folder and knows its passphrase can read the files. Where a
  restriction has to genuinely hold, set it as a permission on the folder.

---

## What it is not

Not a SIEM, a detection product or a response platform. It does not ingest
alerts, connect to security tooling, run playbooks or enrich indicators. It is
the place the write-up lives.

---

## Privacy

Records, evidence and the search index are encrypted at rest. A personal vault
is tied to your Windows account, so a copy of the folder is useless on another
machine; a shared vault is encrypted with a passphrase your team holds.

InCyberNote collects no telemetry and needs no account. It makes two network
requests, both optional and both switchable off in Settings: a check for a newer
version, and a download of the public MITRE ATT&CK technique list. Neither
carries anything about your vault.

Uninstalling removes the application and never your case files. They stay in
`%LOCALAPPDATA%\InCyberNote` until you delete them yourself.

---

## Author

**Fady Azzi**

Copyright © 2026 Fady Azzi. All rights reserved.

---

## NOTE

Some anti-virus products or EDRs might block the download of the exe file, as it
is not yet signed with a code-signing certificate. You can download the zip file
as a workaround.

Please download the latest exe or zip version from the "Releases" section on the
right, or use the direct links below.

Direct link to the exe is:
https://github.com/FadyAzzi/InCyberNote/releases/latest/download/InCyberNoteInstaller.exe

Direct link to the zip is:
https://github.com/FadyAzzi/InCyberNote/releases/latest/download/InCyberNoteInstaller.zip
