# 🎉 Bubbles Word Writer 2.7.2

**Platform:** Windows 10 and Windows 11, 64-bit  
**Installer filename:** `Bubbles-Word-Writer-Setup-2.7.2.exe`

[⬇️ View published downloads](https://github.com/KernFerm/BubblesWordWriter/releases)

Bubbles Word Writer is a private, local-first Windows word processor with a familiar old-school desktop workflow. It does not require an account or cloud storage, and it has no advertising, telemetry, or analytics.

## 🌟 Release Highlights

- Familiar menus, ribbon controls, document tabs, and printable pages
- Rich-text formatting, paragraph styles, lists, tables, links, and images
- Print, PDF export, headers, footers, page numbers, and page layout controls
- Comments, Track Changes, document comparison, references, and citations
- Find and replace with case, whole-word, regular-expression, and selection options
- Local recovery, version history, templates, backups, and automatic saving
- Print, Web, Draft, Outline, Reading, and Focus views
- English, Spanish, and Arabic interfaces with right-to-left support
- Local spelling, writing suggestions, dictionary, thesaurus, and autocorrect tools
- Optional local OCR, Windows dictation, text-to-speech, and Ollama assistance
- Optional self-hosted collaboration and restricted local extensions
- Editable text support for 88 document, data, configuration, and programming extensions

## 🆕 What Changed In 2.7.2

- Updated the Windows desktop runtime and document editor.
- Updated the networking component used for optional collaboration.
- Clarified how to check for updates and install them manually if needed.

## ✍️ Writing And Editing

Bubbles Word Writer provides everyday desktop writing tools without requiring an online service:

- Font family, size, color, highlighting, bold, italic, underline, and strikethrough
- Superscript, subscript, alignment, spacing, indentation, and text direction
- Headings, paragraph styles, bulleted lists, numbered lists, and task lists
- Tables with row, column, cell, border, shading, alignment, sorting, and formula tools
- Images with crop, rotation, flip, wrapping, opacity, brightness, contrast, and compression
- Shapes, decorative text, equations, symbols, links, captions, and page breaks
- Reusable templates and customizable keyboard shortcuts, toolbar items, and ribbon groups

## 📚 References And Review

- Table of contents
- Footnotes and endnotes
- Captions and tables of figures
- Bookmarks and cross-references
- Citations, bibliography libraries, and indexes
- Comments, replies, resolution, and reopening
- Track Changes with individual and bulk accept/reject controls
- Document comparison and revision combination
- Mail merge from XLSX, CSV, and JSON data
- Printable envelopes and label sheets

## 📁 Document Compatibility

The application opens and saves its native `.btw` format plus common Word Open XML, OpenDocument, RTF, Markdown, HTML, plain-text, data, configuration, and programming-language files.

Use `.btw` for the most complete preservation of Bubbles Word Writer features. Complex DOCX, ODT, or legacy DOC content may be simplified when the source format contains features that do not have an exact equivalent. Legacy `.doc` conversion has the best results when LibreOffice is installed locally.

See the [complete supported-file table](README.md#-supported-file-types) for all 88 accepted extensions.

## 🔒 Privacy

- No required account or sign-in
- No advertising
- No publisher-operated telemetry or analytics
- No sale or collection of document content
- No automatic cloud upload
- Documents and application data remain on the local device by default

Network access occurs only after a user requests a network feature, such as checking for updates, opening an external link, or joining a specified collaboration server.

## 🛠️ Install Or Upgrade

1. Save all open documents.
2. Close Bubbles Word Writer.
3. Open GitHub Releases and download `Bubbles-Word-Writer-Setup-2.7.2.exe` once it appears.
4. Run the installer.
5. Read and accept the license agreement.
6. Complete the installation and launch the application.

Installing over an older version upgrades the application while preserving saved documents and normal application data.

The application installs for the current Windows user at:

```text
%LOCALAPPDATA%\Programs\Bubbles Word Writer
```

## 🔄 Update Behavior

Choose **Help > Check for Updates**. If the app offers a newer version, follow its prompts. If automatic downloading is unavailable, download and run the newer installer from GitHub Releases.

## 🔐 Installer Verification

Use the SHA-256 digest displayed beside the published installer on GitHub Releases to verify your download.

The installer is intentionally not digitally signed. Windows may display a Microsoft Defender SmartScreen warning. Download the installer only from the official `KernFerm/BubblesWordWriter` repository.

## ⚠️ Known Limitations

- Installer-only releases require manual downloading and installation.
- Complex DOCX and ODT layouts may not round-trip perfectly.
- Legacy `.doc` files are import-only and may lose formatting without LibreOffice.
- Password encryption applies to native `.btw` documents, not encrypted Office files.
- PDF is an export and print format, not an editable import format.
- Collaboration requires a separately operated collaboration service.
- The installer is unsigned.

## 🗑️ Uninstalling

Open **Windows Settings > Apps > Installed apps**, select **Bubbles Word Writer**, and choose **Uninstall**.

The uninstaller can optionally remove settings, recovery and history data, templates, clipboard history, extensions, and cached profile data. These choices are unchecked by default. Documents saved outside the application profile are never removed.

## 🆘 Help And Information

- [User Guide](README.md)
- [Privacy Policy](PRIVACY.md)
- [Security Information](SECURITY.md)
- [Complete Changelog](CHANGELOG.md)
- [GitHub Repository](https://github.com/KernFerm/BubblesWordWriter)

Made by **bubblesthedev**.
