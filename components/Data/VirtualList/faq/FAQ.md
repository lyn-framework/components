# VirtualList FAQ

**Q: Why must `rowHeight` be fixed?**
Fixed row heights allow O(1) scroll offset math (`floor(scrollTop / rowHeight)`) with zero DOM measurement jank.
