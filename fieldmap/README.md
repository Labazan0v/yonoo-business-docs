# Fieldmap

Offline JSON structure comparison for analysts reviewing API changes. Open Fieldmap.html in a modern browser. The UI is in Russian. No build, account, server, analytics or dependencies are required.

## Try the included example

1. Open Fieldmap.html. “До” is the previous response and “После” is the next response.
2. “Изменения” shows four differences. Quantity changed from string to number. Price disappeared, while unitPrice and currency appeared. Check possible renames with the API owner.
3. Select “Поля” or “Markdown” to document the second sample. Leave one input empty to document the other.
4. Select “JSON Schema” for a draft 2020-12 schema. “Скачать” downloads the current output. “Копировать” needs clipboard access.
5. Use “Очистить” to clear both examples. “Пример” replaces both inputs with demo data.

## Interpretation

The root is $. Arrays merge observations at [] regardless of ordering. A missing field can reflect sampling or an empty array. Changes to values alone are ignored. Numeric observations use number. Duplicate keys follow JSON.parse semantics. The schema describes observed types, allows additional keys and omits required flags. Review it against the actual contract before using it for validation.

Use synthetic examples. Files and clipboard contents remain under your control. Inputs are limited to one million characters each, depth 80 and 10,000 paths per sample. Large inputs may slow the browser.

## Development

Run `node test.cjs` with Node.js 20 or newer. For a manual check, compare the demo, export the schema, and enter malformed JSON to confirm export is disabled. Include synthetic inputs and expected paths in bug reports. Never include credentials or client payloads.

## License

MIT. See LICENSE.
