# Lyn Components

Official online component library for [Lyn](https://github.com/lyn-framework/lyn), browsable and 1-click installable directly inside **Lyn Studio** (`/_lyn/studio` → **UI & Generator → Online Explorer**).

## Directory Structure

Every component lives under `components/<Category>/<ComponentName>/` with separate folders for its source, demo, docs, and FAQ, mapped by the root [`registry.json`](registry.json):

```text
components/
  <Category>/
    <ComponentName>/
      component/<ComponentName>.lyn   # installable Lyn component
      demo/Demo.lyn                   # interactive demo
      docs/README.md                  # props & usage documentation
      faq/FAQ.md                      # frequently asked questions
```

MIT licensed.