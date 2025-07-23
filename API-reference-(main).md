API documentation for the package's main module, imported from `"@mkacct/cdif"`:

## Class `CDIF` _(default export)_

_TODO_

### Constructor

```typescript
new CDIF(options?: CDIFOptions)
```

_TODO_

### static `getCdifVersion()`

_TODO_

### static `Symbol`

_TODO_

### static `OMIT_PROPERTY`

_TODO_

### `parse()`

_TODO_

### `parse()`

_TODO_


## Class `CDIFPrimitiveValue`

_TODO_

## Error classes

* **`CDIFError`** – Base class for all cDIF-related errors
* **`CDIFSyntaxError`** – Thrown if input does not conform to cDIF syntax.
* **`CDIFReferenceError`** – Thrown if a component reference cannot be resolved.
* **`CDIFTypeError`** – Thrown if a value is of the wrong type.
* **`CDIFDirectiveError`** – Thrown if directives are used incorrectly.