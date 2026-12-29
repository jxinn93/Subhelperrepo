# Privacy Policy for SubHelper

**Effective Date:** December 29, 2026

SubHelper is designed with **data minimization and payload anonymization** in mind. We do not collect, store, sell, or share personally identifiable information or browsing history.

## 1. Local Data Processing
- **Subtitle Interception & Tokenization:** Subtitles from supported streaming platforms (YouTube and Netflix) are intercepted and segmented into clickable words locally in your browser using `Intl.Segmenter`.
- **Settings Storage:** Your extension preferences (selected translation output language, target Anki deck, flashcard note type, and enabled/disabled state) are stored strictly locally using `chrome.storage.local`.
- **Anki Export:** Flashcards you choose to save are sent directly to your local Anki Desktop instance via AnkiConnect (`http://127.0.0.1:8765`). This data never leaves your device.

## 2. Third-Party API Processing
When you click a word in the subtitle overlay to request a translation or explanation, SubHelper transmits **only the minimum required text payload**:
- The **isolated target word** you clicked.
- The **current subtitle sentence** for contextual analysis.

This text payload is sent securely to:
- **Google Cloud Translation API** (for word translation)
- **Google Gemini API** (for contextual meaning, pronunciation, and topic explanations)

No user account details, IP logging by SubHelper, browsing history, video URLs, or full subtitle transcripts are attached to these requests. Please refer to Google's Privacy Policy for how Google processes API requests.

## 3. Data Retention & Sharing
SubHelper does not maintain any external backend servers or databases. We do not retain your data, display advertisements, use analytics trackers, or sell/transfer data to third parties.

## 4. Changes to This Policy
If this privacy policy is updated in future versions of the extension, the revised policy will be posted in this repository with an updated effective date.

## 5. Contact
If you have any questions about this privacy policy, please open an issue in this GitHub repository or contact the developer via the support email listed on the Chrome Web Store page.