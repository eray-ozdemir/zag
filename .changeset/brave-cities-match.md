---
"@zag-js/collection": patch
---

Select, Listbox: Fix issue where typing to find an item skips labels that start with an accented letter or `İ`, such as
"Évora" or "İzmir". Typeahead now ignores case and accents, as in Menu.
