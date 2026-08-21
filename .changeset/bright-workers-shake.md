---
'vite-plugin-entry-shaking': patch
---

Transform Vite module requests whose ids include query or hash suffixes, including module Worker entry requests such as `?worker_file&type=module`.
