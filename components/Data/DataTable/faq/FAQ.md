# DataTable FAQ

**Q: Does DataTable require any npm packages?**
No. It compiles straight from PHP to a tiny reactive island using Lyn's 5.3 KB runtime.

**Q: How should I handle 50,000+ rows?**
Use server-side pagination (`lyn make:crud`) or the `VirtualList` component.
