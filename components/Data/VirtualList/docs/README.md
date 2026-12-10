# VirtualList

Windowed virtual list that keeps DOM node count constant even with 10,000+ rows by rendering only visible rows plus an overscan buffer on scroll.

## Props

| Prop | Type | Default | Description |
|---|---|---|---|
| `rows` | `array` | required | Full list of row arrays |
| `columns` | `array` | required | List of `['key' => '...', 'label' => '...']` |
| `rowHeight` | `int` | `40` | Fixed row height in pixels |
| `height` | `int` | `460` | Scroll viewport height in pixels |
| `overscan` | `int` | `6` | Extra buffer rows rendered above/below viewport |
