# Bibliography Path Audit

A citation tool can stop loading references when its saved file path has a small fault. Bibliography Path Audit reads the known local path fields and shows what to check. Use it when a bibliography exists in your vault but Citations or Citation Extended cannot find it.

The audit is read-only. It shows a path candidate for you to copy after review. It does not change citation settings, rename files, or import reference records. Every feature in this plugin is free and runs locally in your vault.

## Features

### Read known local fields

Choose Citations or Citation Extended in the audit window. Citations uses its saved export path and format. Citation Extended lists entries with an explicit local-file or vault-file source and a supported format. Select one local profile and check it. The list uses database numbers; it does not read custom database names.

Remote and unknown sources are skipped. The window shows a skipped-source count without their stored values. A missing settings file, invalid JSON, or an unknown schema gives an unsupported-settings message. The plugin reads the two known settings files under the vault configuration folder.

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/local-fields.png" alt="Local profiles and skipped remote sources" width="720">

### Show path faults

Quoted text shows leading and trailing spaces. The candidate removes edge spaces and normalizes vault separators. An initial slash gets a warning because a vault-relative match cannot prove that a desktop absolute path is valid. A file ending in .bib.md or .json.md gets a hidden Markdown suffix warning.

Review the warning before you copy the candidate. A hidden suffix can mean that a reference export was saved as a note. The audit keeps that suffix in the candidate when it is part of the existing file name. Decide which file your citation tool should use.

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/path-faults.png" alt="A trailing space and its trimmed candidate" width="720">

### Check a format sample

The audit checks whether the vault-relative candidate exists and is a file. It then inspects up to 4096 characters for a BibTeX entry prefix or CSL JSON records. When the limit cuts a CSL JSON array, the audit checks the first complete record. A sample can match, disagree with the selected format, or be inconclusive. The selected format comes from the citation settings.

The public vault adapter reads a complete file. The plugin checks its size first and omits content reads above 2 MiB. A matching sample is a useful diagnostic clue. It cannot prove that later entries, required fields, or citation keys are correct.

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/format-sample.png" alt="A valid local BibTeX path and matching sample" width="720">

### Offer local matches

When a candidate is missing, the audit can show matching files in the same folder. Matching compares the base name without a final Markdown suffix and ignores letter case. The list contains up to eight results. It does not search the whole vault.

The path candidate is a read-only text field. Select and copy its text with the normal keyboard or selection controls. A same-name file is a candidate for review, not a promise that its contents suit the citation tool. The report shows names without opening a browser.

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/local-matches.png" alt="A missing bibliography and a matching Markdown file" width="720">

### Label external paths

Windows drive paths, UNC paths, home shorthand, and common desktop root folders are labeled outside the vault. They remain unchecked on desktop and mobile. The audit does not read these locations. Parent traversal and hidden path segments are rejected before adapter access.

This distinction matters when you sync a vault between devices. A path under another computer's user folder can refer to a real file there while it has no meaning in the current vault. Copy the bibliography into the vault through your normal file workflow if you need a vault-relative path.

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/external-paths.png" alt="An external desktop bibliography is unchecked" width="720">

<img src="https://raw.githubusercontent.com/theluckystrike/bibliography-path-audit/HEAD/docs/audit.gif" alt="Open and review a local bibliography path audit" width="720">

## Install

For a manual install, place main.js, manifest.json, and styles.css from one release in the bibliography-path-audit folder under your vault's plugins folder. Restart the app or reload community plugins, then enable Bibliography Path Audit. Use a matching set of release files.

To install from the community directory, open Settings, then Community plugins, then Browse, and search for Bibliography Path Audit. The manifest records the minimum supported app version. The plugin is licensed under MIT.

## Usage

Open the command palette and run Bibliography Path Audit: Audit a bibliography path. Choose the citation tool. Select a local profile, then select Check selected profile. Read the saved value, warning text, sample result, and candidate path together.

If the candidate is correct, copy it into the citation tool yourself. Run the check again after you save the citation tool's settings. Close and reopen the audit to load changed settings. An unsupported-settings message can mean that the citation tool has not saved its configuration yet.

## Settings

After a minor or major update, this plugin opens one What's new tab in the background. The tab and settings card suggest other NoteMods plugins and Zovo Chat and link to notemods.com for feedback ([privacy](https://notemods.com/privacy/)). The tab sends no data. Turn the tab off in Settings.

The plugin settings contain an Open audit button and the supported field scope. The audit has no saved preferences. Citation settings remain the source of the path and format.

## Privacy and network

Bibliography Path Audit is free and needs no account. It makes no network requests, sends no vault data, and includes no telemetry.

## FAQ

Which formats are checked? BibTeX or BibLaTeX under the biblatex setting, and CSL JSON under csl-json. Hayagriva, Readwise, and Zotero API sources are outside this release's format check.

What was not tested? Linux CI, light themes, physical mobile devices, Windows desktop, symlink escapes, live citation plugin releases, and large reference collections were not tested. Tests use local settings fixtures and format samples. The plugin uses no Node or Electron API, but that does not prove device behavior.

Can the sample validate my bibliography? No. Use your reference manager or bibliography parser for a full check. An incomplete JSON sample is reported as incomplete. A folder, unreadable file, or oversized file gets a separate result.

## Support

Use the project issue tracker for a defect report after publication. Include the app version, citation tool, selected format, and the result label. Remove private paths and credentials before you share a report. The publisher is theluckystrike at notemods.com.
