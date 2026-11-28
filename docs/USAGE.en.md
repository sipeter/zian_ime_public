# ZianIME user guide

[Overview](../README.en.md) · [简体中文](USAGE.md) · [Privacy](https://sipeter.github.io/zian_ime_public/privacy.html)

For 0.9.7.0; older versions may differ. Update through your existing channel. The independent preview app and standard app keep separate data.

## Enable the keyboard

Open ZianIME and follow the prompts to enable and select it in Android keyboard settings. Android shows a general warning for third-party keyboards; read this product's privacy policy for its actual data handling. The setup card hides once ZianIME is enabled and selected.

If a field uses another keyboard, select ZianIME with the system input-method switcher; its location varies by device. Microphone permission is needed for speech, not typing.

## Speech input

Open a text field, use the keyboard's voice control, then review the result. The speech recognition model is bundled and copied and verified locally on first use. No download, model selection or PC is needed. Allow time and free storage for initial preparation and loading.

Settings → Voice includes recognition language, number normalization, punctuation and trailing punctuation. Chinese output script is shared with keyboard settings; interface language does not choose recognition language. Names, specialist terms and noisy audio may be misrecognized. Check important text before sending.

## Choose a keyboard

Go to Settings → Keyboard → Change keyboard and select Pinyin, Zhuyin or 86 Wubi. Editing a scheme's settings does not select it. While typing, long-press the Chinese/English key to change Chinese schemes; short-press to switch Chinese and English.

| Scheme | Details |
| --- | --- |
| Full Pinyin | Default Chinese scheme, 26-letter layout |
| Xiaohe double Pinyin | Select in Pinyin settings; use Xiaohe initial/final mappings. Help is on that page |
| Zhuyin | Standard Daqian layout with tones; usage and dictionary license are on its settings page |
| 86 Wubi | Root hints, related-word suggestions and fast-entry options; root reference and licenses are on its settings page |

Pinyin, Zhuyin and Chinese speech support Simplified or Traditional output. Wubi uses its own dictionary. Japanese and Korean interface languages do not provide those composition keyboards.

## Clipboard, phrases and history

Clipboard history is off by default. When enabled, it saves copied text when Android permits access: 20 entries by default, configurable from 1 to 200. Turning it off deletes saved clipboard history; phrases are separate. Sensitive-content labels affect collection but cannot reliably identify all private content.

Add, edit and delete reusable phrases. Clipboard and phrase lists offer previews and full-text viewing; copying or pasting uses the complete original text.

Text history in Settings → General is off by default and records completed speech results only. Browse, search, copy and delete records. Optional cleanup retains the latest 30 calendar days. Turning recording off does not delete existing entries. Previews leave the original unchanged; a result labeled Excerpt is not a full record.

## Backup and restore

In Settings → General → Backup and restore, select learned words, settings and optionally recognition history and phrases, then choose a destination. Clipboard history is excluded. Exported backups are not encrypted; store them appropriately.

Restoring replaces selected data, including the complete phrase collection and history for matching dates. Review the preview and confirmation first. A local copy lets you undo the last restore; uninstalling removes it. Deleting app data does not delete exported files.

## Troubleshooting

**Speech returns no result?** Check microphone permission, the selected keyboard and text-field focus. Initial loading may take time. Check whether another app is using the microphone. For repeated failures, report your version, device and steps.

**Scheme did not change?** Editing options does not select a scheme. Use Change keyboard; Xiaohe is a Pinyin mode.

**Will reinstalling restore everything?** Uninstalling removes private app data and the undo-restore copy. Manually back up anything you want to keep first.

## Contact support

Email: [support@ziansoft.com](mailto:support@ziansoft.com). Problems and suggestions: [GitHub Issues](https://github.com/sipeter/zian_ime_public/issues/new/choose).

Include app and Android versions, device model, reproduction steps, actual and expected results. Use non-sensitive examples. Do not post private recordings, input history, complete backups or credentials in public Issues.
