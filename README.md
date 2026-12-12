# Immersive English Translator

A Tampermonkey userscript for Safari that translates web pages into English, Simplified Chinese, or Traditional Chinese.

[Install or update in Tampermonkey](https://raw.githubusercontent.com/ghzhang233/immersive-translator/main/translator.user.js)

Open the link in Safari with Tampermonkey enabled. If you already have the script, choose **Update** for your existing installation. Keep one copy enabled.

Tampermonkey checks this URL for new versions. To publish an update, increment `@version` in `translator.user.js` and commit the file to `main`. Keep the script name, namespace, and update URLs unchanged.

## Controls

- Tap the **switch** to translate the current page or bring back the original. Reloading or opening another page restores your Auto preference.
- Tap the **language label** to change the target language, display mode, or translation engine. Drag either side to reposition the control.
- Set **Auto translate on new pages** to choose your default. Site pauses and privacy settings still apply.

## Privacy

Translation sends eligible text to the selected provider. Avoid using it for confidential content. The script skips Chinese source text, editable fields, and detected password and payment forms. These checks can miss sensitive text.

Enter any provider credentials in the translator settings. Tampermonkey stores them separately from the script. Never put credentials in the source or a GitHub issue.
