# Resume Namaste Haifa QR Ordering

**Say:** “Resume Namaste Haifa ordering from HANDOFF.md. Test the customer and staff paths against a sandbox, not the live restaurant.”

[GitHub](https://github.com/uv-sends-it/namaste-haifa-ordering)

This site links customer table QR pages to staff order views. [README](README.md) describes the pages, menu, hosting and Firebase setup. Treat historical demo settings as examples, not a production security standard.

1. Inspect source and current deploy config without sending a live order. Use a dedicated test backend and test menu. Do not reuse any real PIN, staff shortcut or private service credential.
2. Trace one synthetic table order through customer submission, staff receipt and completion. Test repeated submission and status changes. Verify rules block public access to records or actions that should be staff-only.
3. Keep hosting, Firebase rules and menu edits separate. Update sandbox documentation and show screenshots or test evidence before requesting any live change. Never use a client-only PIN as the production authorization boundary. Do not print tokens, submit production orders or change public QR codes without approval.
