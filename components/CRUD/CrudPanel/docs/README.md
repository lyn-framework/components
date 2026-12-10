# CrudPanel

Complete interactive Create, Read, Update, Delete panel with live search, pagination, inline validation, and row editing.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `title` | `string` | required | Panel heading |
| `columns` | `array` | required | List of `['key' => '...', 'label' => '...', 'required' => bool]` |
| `initialRows` | `array` | `[]` | Initial records |
| `perPage` | `int` | `10` | Rows per page |
