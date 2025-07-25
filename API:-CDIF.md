[[API|Home#API reference]] › [["@mkacct/cdif"|API: Main]] › **CDIF**

```typescript
class CDIF
```

The `CDIF` class contains all of this library's main functionality, both for parsing and serializing cDIF data. Its behavior can be customized by providing a [[configuration object|Configuration]].

## Constructor

```typescript
public constructor(
    options?: CDIFOptions
)
```

Creates an instance of the cDIF parser/serializer. You can pass a `CDIFOptions` object (see [["Configuration"|Configuration]] for details) to customize its behavior.

**Parameters**:

* `options`: `CDIFOptions` (_Optional_) – customize the behavior of the parser and/or serializer

**Throws**:

* `Error` – if `options` is invalid

## Static

### `Symbol`

```typescript
public static readonly Symbol: {...}
```

An object containing "protocol" symbols used by the cDIF API, comparable to JavaScript's built-in ["well-known Symbols"](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Symbol#static_properties). These symbols are as follows:

* `CDIF.Symbol.preprocess` – Key denoting a method that will be called as a serializer preprocessor function for an object when using `usePreprocessMethods()`. (_Note:_ The serializer does not look for this method by default. This symbol is only meaningful when using `usePreprocessMethods()`. See [[that preprocessor's own documentation|API: Preprocessors#usePreprocessMethods]] for more information.)

### `OMIT_PROPERTY`

```typescript
public static readonly OMIT_PROPERTY: unique symbol
```

When returned from a postprocessor or preprocessor function, denotes that the property should be omitted. (See [["Postprocessors and preprocessors"|Postprocessors and preprocessors]] for more information.)

### `getCdifVersion()`

```typescript
public static getCdifVersion(
    cdifText: string
): number | undefined
```

Determines the major version of cDIF declared by a cDIF file. This method can be used before instantiating a `CDIF` object, and may be useful if you're parsing a cDIF file of unknown version.

**Parameters**:

* `cdifText`: `string` – a valid cDIF string (read from a file or otherwise)

**Returns**:

* `number | undefined` – the cDIF major version, or `undefined` if no "cDIF" directive is present

**Throws**:

* `CDIFDirectiveError` – if an initial "cDIF" directive is present but has an invalid version string

## Instance

### `parse()`

```typescript
public parse(
    cdifText: string
): unknown
```

Converts a cDIF string to a JavaScript value. The cDIF string may (or may not) include `#` directives and other file format elements.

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
public serialize(
    value: unknown
): string
```

Converts a JavaScript value to a cDIF data string. It will not contain the `# cDIF` directive or any other file format elements.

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
public serializeFile(
    value: unknown,
    options?: FileOptions
): string
```

Converts a JavaScript value to a cDIF file string (suitable for writing to a file). It may contain various file format elements (such as the `# cDIF` directive) depending on a provided `FileOptions` object (see [["Configuration (file formatter)"|Configuration (file formatter)]] for details). (_Note:_ If `options` is not set, the behavior is equivalent to that of `serialize()`.)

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
public createPrimitiveValue(
    cdifText: string
): CDIFPrimitiveValue
```

Creates a `CDIFPrimitiveValue` instance for the primitive value represented by the provided cDIF text. (See [[that class's documentation|API: CDIFPrimitiveValue]] for more information.)

**Parameters**:

* `cdifText`: `string` – valid cDIF text representing a primitive value

**Returns**:

* `CDIFPrimitiveValue` – a cDIF primitive value object representation of the primitive value

**Throws**:

* `CDIFSyntaxError` – if `cdifText` is not a valid cDIF primitive value