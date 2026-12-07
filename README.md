# clew

**clew** is a provenance vocabulary for agentic workflows: what a workflow is,
how each step ran, where each value came from and how it was checked, and how
people judged what departed from the standards. It extends
[W3C PROV-O](https://www.w3.org/TR/prov-o/) and
ProvONE, and is the vocabulary of
the records kept by arakni, SIFT's agentic runtime.

- **Namespace:** `https://w3id.org/clew#`
- **The vocabulary:** <https://w3id.org/clew>, as HTML documentation in a
  browser, or as Turtle or JSON-LD by content negotiation
- **JSON-LD context:** <https://w3id.org/clew/context.jsonld>

## Files

| File | What it is |
| --- | --- |
| `index.html` | The documentation: each term, with its own anchor (`#Deviation`) |
| `clew.ttl` | The vocabulary, as Turtle |
| `clew.jsonld` | The vocabulary, as JSON-LD |
| `context.jsonld` | The JSON-LD context records use |

These files are generated from arakni's own definitions of its terms, so
arakni's records and this vocabulary can't drift apart. Please don't edit
them here: a change to a term is made in arakni, and the files published
again. The vocabulary's version is its own (`owl:versionInfo`), raised
whenever its terms change.

## Using it

Refer to terms by their full IRIs (`https://w3id.org/clew#Deviation`), or
with the prefix `clew:`. In JSON-LD, use the context:

```json
{
  "@context": "https://w3id.org/clew/context.jsonld"
}
```

Prefer the `https://w3id.org/clew` addresses to this site's: they're
permanent, and will follow the vocabulary if it moves.

## Issues

Questions and suggestions are welcome as GitHub issues. We aren't taking pull
requests for now.

## License

Copyright © 2026 Smart Information Flow Technologies, LLC.

The clew vocabulary is licensed under the
[Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/)
(CC BY 4.0): you may use, share, and adapt it, with credit to SIFT. See
[LICENSE](LICENSE).
