# Sport list

Sports Transcriber ships with volleyball (Spanish) built in. More sports are published in [Sports.json](Sports) on this wiki — the app downloads that file when you open **Configuration → More sports**.

## Currently published

| Sport | Locale | Actions | Zones |
|---|---|---|---|
| Volleyball | en-US | 6 | 6 |
| Handball | es-ES | 7 | 8 |
| Basketball | en-US | 9 | 7 |
| Futsal | es-ES | 7 | 7 |

Each entry carries every name in English and Spanish. The app picks the language closest to the reader's device.

## Adding a sport

If your sport is missing, open an issue or email [info@nowhereman.eu](mailto:info@nowhereman.eu) with:

- **Name** — in as many languages as you can provide
- **Locale** — the language code for speech recognition (e.g. `fr-FR`, `de-DE`)
- **Actions** — the things a player does (serve, shot, tackle, …)
- **Effectivity** — words that mean success and words that mean failure, as spoken during a match
- **Zones** — the areas of the court or pitch, with short codes

We will add it to the list and it becomes available to everyone on the next download.

## Format

The file is a JSON document following version 1 of the schema. Every text field is a `LocalizedText` object — a plain JSON object keyed by language code:

```json
{"en": "serve", "es": "saque", "fr": "service"}
```

The app resolves to the reader's preferred language, falling back to English, then to whatever is available.

See [Sports.json](Sports) for the full file.
