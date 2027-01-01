# Make.com Red-Error Instant Decoder 🛠️

A free, zero-dependency browser utility that translates raw **Make.com** red error bubbles into plain-English explanations, step-by-step triage checks, and duplicate-safe recovery rules.

👉 **[Launch Live Decoder Tool](https://makerescueops.github.io/error-decoder/)**

---

## Why This Exists
When a live Make.com scenario suddenly stops with a red error bubble, hitting **Retry** blindly often causes duplicate customer emails, double-charged invoices, or corrupted Google Sheets. 

This tool gives no-code builders, freelancers, and operations teams an instant, calm way to diagnose what broke before touching the scenario.

## Supported Error Types
- **`BundleValidationError`**: Missing required fields, null values, and mapping mismatches.
- **`400 Bad Request` / JSON Parsing**: Broken JSON syntax, unescaped quotes, and trailing commas.
- **`401 Unauthorized` / `403 Forbidden`**: Expired OAuth tokens, invalid API keys, and scope limits.
- **`429 Too Many Requests`**: API rate limits and safe throttling strategies.
- **`500 / 502 / 503` Server Timeouts**: How to check destination apps before retrying to prevent duplicates.
- **Scenario Auto-Deactivation**: Fixing repeated consecutive errors that force Make.com to turn scenarios OFF.

## Privacy & Architecture
- **100% Client-Side**: Runs entirely in your browser using pure HTML5, CSS3, and vanilla JavaScript.
- **Zero Data Collection**: Pasted error logs never leave your device. No servers, no databases, and no tracking scripts.

## Free Triage Checklist & Complete Field Manual
- 📋 **Free Notion Checklist**: [Make.com Red-Error Triage Checklist](https://app.notion.com/p/1-Free-Make-com-Red-Error-Triage-Checklist-Quick-Reference-4403cfeefe91804ea9ffd2cbf326f2c3)
- 📘 **Complete 17-Page Offline Manual (v2.6)**: Includes 15+ error playbooks, copy-paste Make formulas (`ifempty`, `formatDate`), a Red-to-Green case study, and AI diagnostic prompts → [Get the Field Manual](https://ghiwan.gumroad.com/l/make-error-rescue)

## License
Released under the [MIT License](LICENSE).
