[[API|Home#API reference]] › [["@mkacct/cdif"|API: Main]] › **CDIFPrimitiveValue**

```typescript
class CDIFPrimitiveValue
```

A `CDIFPrimitiveValue` object represents an encoded cDIF primitive value. When used within a structure to be serialized, its cDIF text will be used as-is, and any preprocessors will be skipped. It is comparable to JavaScript's ["raw JSON"](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/rawJSON) objects.

## Instance

### `cdifVersion`

```typescript
public readonly cdifVersion: number
```

The major version of cDIF used by the `CDIF` instance that created this `CDIFPrimitiveValue`. (A `CDIFPrimitiveValue` can only be serialized by the same `CDIF` instance that created it.)

### `cdifText`

```typescript
public readonly cdifText: string
```

The cDIF text representation of the primitive value.