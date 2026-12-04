---
layout: default
title: Privacy Policy - Subwave
---

# Privacy Policy — Subwave – Live Subtitle Translator

**Last updated:** December 4, 2026

Subwave translates the captions of the video you are watching and shows them over the video. This policy explains exactly what the extension does with data.

## What we do not do
- We do not collect, store, sell or share your name, email, browsing history, account information or any personal data.
- We have no servers and no analytics, advertising or tracking code. The developer never receives your data.
- We do not execute remote code. All code ships inside the extension package.

## What the extension processes, and where it goes
| Data | Purpose | Where it goes |
|---|---|---|
| Caption text of the video you are watching | Translate it into your chosen language | Sent to Google Translate (`translate.googleapis.com`). If you choose the optional Gemini engine, it is sent to the Google Gemini API (`generativelanguage.googleapis.com`) using your own API key instead. When Chrome's built-in on-device translator is available it may be used and nothing leaves your device. |
| Captions published by the video site | Source for the subtitles | Downloaded from the video site you are already on (for example YouTube). If a caption already exists in your language, it is shown directly and not sent for translation. |
| Your settings (language, size, colour, position, keep-words list) | Remember your preferences | Stored with `chrome.storage.sync`, which Chrome may sync across your own signed-in browsers. |
| Cached captions and translations of recent videos | Load subtitles faster | Stored only on your device with `chrome.storage.local`; older entries are removed automatically. |
| Gemini API key (optional) | Authenticate the Gemini engine | Stored only on your device with `chrome.storage.local`; never synced and never sent anywhere except to Google's Gemini API. |

Translation requests contain only caption text and the target language. They do not include your identity, the video address or your browsing history.

## Permissions
- **Websites:** the extension runs automatically on YouTube, Netflix and Prime Video. On any other website it does nothing until you click **Enable on this website** in the popup and approve Chrome's permission prompt.
- **Export and diagnostics:** "Export SRT" saves a file on your device. "Copy diagnostics" copies technical status text to your clipboard only when you press it.

## Your choices
You can turn the extension off at any time, remove granted website permissions in Chrome's extension settings, or uninstall the extension to delete its stored data.

## Contact
Questions about this policy: contact the developer through https://mostafamohamed.website/

## Changes
If this policy changes, the date above will be updated and the changes described in the extension's release notes.
