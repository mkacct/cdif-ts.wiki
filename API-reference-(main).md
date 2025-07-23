API reference for the package's main module, imported from `"@mkacct/cdif"`:

## Class `CDIF` (_default export_)

_TODO_

### Constructor

```typescript
public constructor(options?: CDIFOptions)
```

_TODO_

**Parameters**:

* `options`: `CDIFOptions` (_Optional_) – customize the behavior of the parser and/or serializer

**Throws**:

* `Error` – if `options` is invalid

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

**Parameters**:

* `cdifText`: `string` – a valid cDIF string (read from a file or otherwise)

**Returns**:

* `number | undefined` – the cDIF major version, or `undefined` if no "cDIF" directive is present

**Throws**:

* `CDIFDirectiveError` – if an initial "cDIF" directive is present but has an invalid version string

### `parse()`

```typescript
public parse(cdifText: string): unknown
```

_TODO_

**Parameters**:

* `cdifText`: `string` – a valid cDIF string (read from a file or otherwise)

**Returns**:

* `string` – `cdifText` converted to a JS value (usually an object or array)

**Throws**:

* `CDIFError` – if a postprocessor function tries to omit the root value
* `CDIFSyntaxError` – if the input has invalid syntax
* `CDIFDirectiveError` – if an unknown directive is encountered, or a directive is used incorrectly
* `CDIFDirectiveError` – if `allowUnexpectedVersionString` is false and the "cDIF" directive is used with an unexpected version string
* `CDIFReferenceError` – if a component reference is not defined
* `CDIFReferenceError` – if a circular component reference is encountered
* `CDIFTypeError` – if a spread expression is used with a component of the wrong type

### `serialize()`

```typescript
public serialize(value: unknown): string
```

_TODO_

**Parameters**:

* `value`: `unknown` – a JS value (usually an object or array) to be converted

**Returns**:

* `string` – `value` converted to a cDIF data string

**Throws**:

* `CDIFError` – if any value is a `CDIFPrimitiveValue` created with the wrong cDIF version
* `CDIFError` – if a preprocessor function tries to omit the root value, or, in strict mode, a collection value
* `CDIFSyntaxError` – if an object property name is not a valid cDIF name
* `CDIFSyntaxError` – if a preprocessor function returns a type name that is not a valid cDIF type name
* `CDIFTypeError` – if a circular reference is encountered
* `CDIFTypeError` – in strict mode, if any value is of a disallowed type

### `serializeFile()`

```typescript
public serializeFile(value: unknown, options?: FileOptions): string
```

_TODO_

**Parameters**:

* `value`: `unknown` – a JS value (usually an object or array) to be converted
* `options`: `FileOptions` (_Optional_) – customize the behavior of the file formatter

**Returns**:

* `string` – `value` converted to a cDIF file string

**Throws**:

* `Error` – if `options` is invalid
* `CDIFError` – if any value is a `CDIFPrimitiveValue` created with the wrong cDIF version
* `CDIFError` – if a preprocessor function tries to omit the root value, or, in strict mode, a collection value
* `CDIFSyntaxError` – if an object property name is not a valid cDIF name
* `CDIFSyntaxError` – if a preprocessor function returns a type name that is not a valid cDIF type name
* `CDIFTypeError` – if a circular reference is encountered
* `CDIFTypeError` – in strict mode, if any value is of a disallowed type

### `createPrimitiveValue()`

```typescript
public createPrimitiveValue(cdifText: string): CDIFPrimitiveValue
```

_TODO_

**Parameters**:

* `cdifText`: `string` – valid cDIF text representing a primitive value

**Returns**:

* `CDIFPrimitiveValue` – a cDIF primitive value object representation of the primitive value

**Throws**:

* `CDIFSyntaxError` – if `cdifText` is not a valid cDIF primitive value

## Class `CDIFPrimitiveValue`

_TODO_

### `cdifVersion`

```typescript
public readonly cdifVersion: number
```

_TODO_

### `cdifText`

```typescript
public readonly cdifText: string
```

_TODO_

## Error classes

* **`CDIFError`** – Base class for all cDIF-related errors
* **`CDIFSyntaxError`** – Thrown if input does not conform to cDIF syntax.
* **`CDIFReferenceError`** – Thrown if a component reference cannot be resolved.
* **`CDIFTypeError`** – Thrown if a value is of the wrong type.
* **`CDIFDirectiveError`** – Thrown if directives are used incorrectly.