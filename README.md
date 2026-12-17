# Avanti Question Helper

A Manifest V3 Chrome extension that reads a multiple-choice question and its visible options from the active webpage, asks the signed-in Gemini website for a suggestion, and can select the matching option on the source page.

**Maintainer:** Rohit

## What it does

1. The content script looks for question text and answer options on the active page. It includes selectors for common quiz layouts and a more specific detector for Avanti-style question markup.
2. The popup shows the detected question and choices.
3. When you choose **Generate answer**, the background worker opens Gemini in a background tab and submits the question with its options using your existing signed-in Gemini browser session.
4. It parses a matching option from Gemini's response. When a match is found, it asks the content script to select that option and checks the selected index.

The extension does not store a Gemini API key. Gemini can still make mistakes: a matching option is not proof that it is correct. Review the question and suggestion yourself. The page detector is generic and may not work on every site.

## Load the unpacked extension

1. Download or clone this repository to your computer.
2. Open chrome://extensions in Chrome.
3. Turn on **Developer mode**.
4. Select **Load unpacked** and choose the repository folder containing manifest.json.
5. Open a page with a multiple-choice question.
6. Open **Avanti Question Helper** from the Chrome extensions menu.
7. Select **Load question** if the question was not detected automatically, then choose **Generate answer**.
8. Sign in to Gemini in Chrome when prompted.

There is no build step or package installation required for the current files.

## Repository files

| File | Purpose |
| --- | --- |
| manifest.json | Declares the Manifest V3 extension, popup, service worker, content script, and permissions. |
| background.js | Opens Gemini, submits the question/options, parses its response, and requests option selection. |
| content.js | Detects question text/options, reports the current selection, and handles option-selection messages. |
| panel.html | Popup structure and controls. |
| panel.css | Popup styling. |
| panel.js | Loads the active tab's question and renders Gemini's suggested option/status. |
| .gitignore | Excludes local certificate/extension packages and generated files. |

## Permissions and privacy

The manifest currently grants tabs, activeTab, and scripting, and declares broad HTTP/HTTPS host access with a content script matched to all URLs. This is broader than a single-site extension. The content script can read visible page question text and options, and the background worker sends that extracted content to Gemini through the signed-in Gemini website. Review these permissions and the destination page before installing. No private signing key or packaged CRX file is required to load the unpacked source.

## Known limitations

- The extension does not compare Gemini's suggestion with an authoritative answer key.
- The generic question detector may not identify every quiz page correctly.
- Gemini website selectors can change, which may interrupt automated submission or response parsing.
- TODO: Narrow host permissions to the specific websites where the extension is intended to run.
