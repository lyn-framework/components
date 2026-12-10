# Pagination

Zero-JS windowed pagination bar that works seamlessly with SSR and Lyn's built-in SPA navigation.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `page` | `int` | required | Current 1-based page |
| `lastPage` | `int` | required | Total number of pages |
| `total` | `int` | required | Total matching items |
| `perPage` | `int` | `20` | Items per page |
| `baseUrl` | `string` | `'?page='` | URL prefix ending with page param |
