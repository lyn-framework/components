# DataTable

Advanced zero-dependency data table for Lyn with instant client-side search, column sorting (`ASC`/`DESC`), multi-row selection, per-page selector, and pagination.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `rows` | `array` | required | List of associative row arrays (each with `id`) |
| `columns` | `array` | required | List of `['key' => '...', 'label' => '...']` |
| `perPage` | `int` | `15` | Initial page size |
| `title` | `string` | `''` | Optional header title |
| `searchPlaceholder` | `string` | `'Search...'` | Search input placeholder |

## Install via Lyn Studio
Open **Lyn Studio → UI & Generator → Online Explorer** and click **+ Install** on `DataTable`.
