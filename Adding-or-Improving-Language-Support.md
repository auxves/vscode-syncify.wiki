### Where are the language files?

All language files should be placed at the extension root folder. They should also follow the following naming scheme: `package.nls.<language>.json`

Currently supported languages: 

- [x] English (en)
- [x] Simplified Chinese (zh-CN)
- [ ] Traditional Chinese (zh-TW)
- [x] French (fr)
- [x] German (de)
- [x] Italian (it)
- [x] Spanish (es)
- [x] Japanese (ja)
- [x] Korean (ko)
- [x] Russian (ru)
- [x] Bulgarian (bg)
- [x] Hungarian (hu)
- [x] Portuguese (pt-br)
- [x] Turkish (tr)

`package.nls.json` is the default localization file if your language is not supported.

### How to support my language?

1. Find your language id [here](https://code.visualstudio.com/docs/getstarted/locales#_available-locales) (e.g `Japanese` > `ja`, `Korean` > `ko`).

2. Fork the Syncify repository and start debugging it in VSCode

2. Copy `package.nls.json` and rename it to `package.nls.<your-language>.json`.

3. Update the values to accommodate for your language in the new file.

4. Restart the extension and make sure everything works properly.

5. Follow the Localization Checklist.

6. Open a Pull Request with your changes

### Localization Checklist

1. The language file is a single key-value JSON object. 
2. Both keys and values must be strings. No null/number/array/object.
3. Use the camel case naming convention for keys. (e.g `doSomething`)
4. Similar keys should be positioned near each other.
5. Use this format: `(type) areaUsed.something`