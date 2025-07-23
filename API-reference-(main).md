API documentation for the package's main module, imported from `"@mkacct/cdif"`:

## Class `CDIF` _(default export)_

_TODO_

### Constructor

```typescript
public constructor(options?: CDIFOptions)
```

_TODO_

### static `Symbol`

```typescript
public static readonly Symbol
```

_TODO_

### static `OMIT_PROPERTY`

```typescript
public static readonly OMIT_PROPERTY: unique symbol
```

_TODO_

### static `getCdifVersion()`

```typescript
public static getCdifVersion(cdifText: string): number | undefined
```

_TODO_

### `parse()`

```typescript
public parse(cdifText: string): unknown
```

_TODO_

### `serialize()`

```typescript
public serialize(value: unknown): string
```

_TODO_

### `serializeFile()`

```typescript
public serializeFile(value: unknown, options?: FileOptions): string
```

_TODO_

### `createPrimitiveValue()`

```typescript
public createPrimitiveValue(cdifText: string): CDIFPrimitiveValue
```

_TODO_

## Class `CDIFPrimitiveValue`

_TODO_

## Error classes

* **`CDIFError`** – Base class for all cDIF-related errors
* **`CDIFSyntaxError`** – Thrown if input does not conform to cDIF syntax.
* **`CDIFReferenceError`** – Thrown if a component reference cannot be resolved.
* **`CDIFTypeError`** – Thrown if a value is of the wrong type.
* **`CDIFDirectiveError`** – Thrown if directives are used incorrectly.