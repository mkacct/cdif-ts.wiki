[[API|Home#API reference]] › **"@mkacct/cdif"**

`"@mkacct/cdif"` is the package's main module, containing all of its expected featues.

## `CDIF` (_default export_)

```typescript
class CDIF
```

_[[View details: CDIF|API: CDIF]]_

The `CDIF` class contains all of this library's main functionality, both for parsing and serializing cDIF data. Its behavior can be customized by providing a [[configuration object|Configuration]].

## `CDIFPrimitiveValue`

```typescript
class CDIFPrimitiveValue
```

_[[View details: CDIFPrimitiveValue|API: CDIFPrimitiveValue]]_

A `CDIFPrimitiveValue` object represents an encoded cDIF primitive value. When used within a structure to be serialized, its cDIF text will be used as-is, and any preprocessors will be skipped. It is comparable to JavaScript's ["raw JSON"](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/rawJSON) objects.

## Error classes

* **`CDIFError`** – Base class for all cDIF-related errors
* **`CDIFSyntaxError`** – Thrown if input does not conform to cDIF syntax.
* **`CDIFReferenceError`** – Thrown if a component reference cannot be resolved.
* **`CDIFTypeError`** – Thrown if a value is of the wrong type.
* **`CDIFDirectiveError`** – Thrown if directives are used incorrectly.