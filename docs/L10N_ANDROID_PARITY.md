# Localization parity with Android (#51), step 1: measurements

Run `python3 tools/l10n_android_report.py <BeyGram repo> .` (read-only, needs only Python 3).

## Current baseline (2026-12-04)

Measured with the read-only script at iOS PR head `9a30621a36976ea1ae03abfc904915aca1ec6968` (localization source file blob `37229d14611be0c7a5516ae68637985eafb7b9b4`), against Android `DEV` `ff4b1c322cfe57072df1348a01c690f0a204ca65`:

| | Android | iOS (`BeyGramLocalizationTables`) |
|---|---|---|
| Languages | ru (default), en, de, es, fr | ru, en |
| Strings | 5278 per language | 284 (ru and en) |
| Placeholder mismatches between Android languages | 0 | not checked |
| iOS strings with text equal to at least one Android string | | 81 (ru), 79 (en) |

These are counts and literal-text matches only. Equal text does **not** establish equal meaning or semantics, and a match is not a key mapping. The script's first reported Android key for a matching iOS string is only an example candidate.

Findings:
- Android `docs/i18n-qa.md` may be out of date; verify against current Android docs before relying on its language/key-count statements.
- iOS keys are dotted names (`common.back`), Android keys are resource names (`common_back`). Step 2 of #51 asks for the Android names as iOS identifiers, so a mapping or a rename is needed.
- The literal match report must not be used as an automatic mapping: e.g. `commonDelete` matches `chat_send_failure_discard` in Russian despite the labels suggesting different meaning.

## Historical snapshot (2026-11-24)

The original PR measurement used Android `DEV` from that date (SHA was not recorded in the report): 4727 strings per language in ru/en and 4723 in de/es/fr; iOS had 284 strings in ru/en, with 78 Russian and 76 English literal-text matches. This is retained only as historical data and is superseded by the dated baseline above.

Not done: the semantic key-mapping table, the XML-to-Swift converter, de/es/fr iOS tables, and language picker. A decision is needed first: keep Swift tables (generated from Android XML) or move to `.strings` files.
