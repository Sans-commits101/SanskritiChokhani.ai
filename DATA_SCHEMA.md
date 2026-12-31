# Portfolio content schema

All content files live in `public/data/` and are loaded independently by `public/js/custom.js`. A failed request displays a section-specific error without preventing other sections from rendering.

- `projects.json`: `{ "projects": [...] }`. Each item has `id`, `title`, `category`, `summary`, `subtitle`, `period`, `label`, `fact`, and `body`. `label` and `fact` supply the card header. `body` contains trusted, locally authored HTML for the detail dialog.
- `work-experience.json`: `{ "experiences": [...] }`. Each item has `id`, `title` (company), `summary` (role), `category` (dates/location), `subtitle`, `initials`, and trusted HTML `body`.
- `education.json`: `{ "education": [...] }`. Each school has `institution`, `initials`, `date`, `location`, `degree`, `summary`, and `courseGroups`. Each group has `name` and a `courses` string array. An optional `recognition` array lists honors and leadership; each entry has `name` and an `items` string array.
- `skills.json`: `{ "categories": [...], "tools": [...] }`. Categories contain `name`, `skills` (objects with `label`), and `note`. Tools are strings.
- `highlights.json`: `{ "highlights": [...] }`. Each highlight has `title`, `description`, and `organization`.

These collections are tailored to the portfolio's existing content. Do not invent achievements, and keep course cases distinguished from employment results.
