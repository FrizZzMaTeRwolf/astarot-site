# Astarot informational site

Static pages only. No account, forms, payments, analytics, advertising scripts, cookies, external fonts or dependencies.

- / — public application index (only confirmed RuStore listings).
- /wordbox/privacy/ — Russian WordBox policy, version-specific note.
- /wordbox/privacy/en/ — English translation from the app resources.
- /404.html — missing page.

For local review, use `python -m http.server 8765` from the directory and open http://127.0.0.1:8765/. Stop the server after review.

For GitHub Pages, publish from the selected branch root. Configure the custom domain only after ownership verification; create DNS records following the current GitHub Pages setup guidance, then enable HTTPS. The public domain configuration is not included in this repository yet.

When the advertised version becomes public, update the version note to match the actual live version and keep the policy synchronized with the app.
- /privacy/ — product policy directory: WordBox and SudokuBox (local RU/EN), and Pulsefolio (official external product policy).

- /sudokubox/privacy/ and /sudokubox/privacy/en/ — version-specific SudokuBox policies.
