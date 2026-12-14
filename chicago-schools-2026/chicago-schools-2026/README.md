# Chicago school report cards 2026

`schools.json` holds every Chicago public and charter school (617) from the
2026 Illinois Report Card. The Chicago School Report Cards page and its
WordPress fragment load it from:

https://klingnerjohn.github.io/ilschooldistrictcards/chicago-schools-2026/schools.json

Each row is an array in the order listed under `fields`. Percentages are
0-100; `null` means ISBE did not report the value (usually too few students).
Teacher absence = 100 minus ISBE's "Teacher Attendance Rate".

The fragment carries only a search index (name, type, grades, enrollment) and
must list the schools in the same order as this file. If you replace this file
with new data, rebuild the fragment from the same data.
