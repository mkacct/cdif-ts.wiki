You can pass a configuration object (`CDIFOptions`) to the `CDIF` constructor to customize the behavior of the parser and/or serializer. All values are optional, and will fall back to a default value if they are omitted or `undefined`. The available options in `CDIFOptions` are as follows:

## `cdifVersion`

```typescript
cdifVersion?: number;
```

Major version of the cDIF specification by which the parser and serializer should abide.

**Default value**: the latest cDIF version

## `parser`

```typescript
parser?: ParserOptions;
```

Options pertaining to the parser. The available options in `ParserOptions` are as follows:

### `useBigInt`

```typescript
useBigInt?: boolean;
```

If `true`, integer values will be parsed as `bigint` to preserve precision of large integers.

**Default value**: `false`

### `postprocessors`

```typescript
postprocessors?: ReadonlyArray<ParserPostprocessorFunction>;
```

Array of postprocessor functions, in order of precedence. Postprocessor functions are called for each value after parsing. They can be used to customize the behavior of the parser (ex. to instantiate objects of the appropriate class). See the documentation on [[postprocessors|Postprocessors and preprocessors#Postprocessors]] for more information.

**Default value**: `[]`

### `allowUnexpectedVersionString`

```typescript
allowUnexpectedVersionString?: boolean;
```

If `true`, the version string in a `# cDIF` directive will not be validated. If `false`, an error will be thrown if the `# cDIF` directive's version string is invalid or does not match the cDIF version in use.

**Default value**: `false`

## `serializer`

```typescript
parser?: SerializerOptions;
```

Options pertaining to the serializer. The available options in `SerializerOptions` are as follows:

### `strict`

```typescript
strict?: boolean;
```

Whether the serializer should operate in "strict mode." In general, strict mode throws an error if a value cannot be serialized, while non-strict mode omits the value or replaces it with null. The following table lists all specific differences:

| Case                        | Strict mode            | Non-strict mode            |
|-----------------------------|------------------------|----------------------------|
| Value is `NaN`              | `CDIFTypeError` thrown | Value replaced with `null` |
| Value is a symbol           | `CDIFTypeError` thrown | Value omitted              |
| Value is a function         | `CDIFTypeError` thrown | Value omitted              |
| Value in collection omitted | `CDIFError` thrown     | Value replaced with `null` |

**Default value**: `true`

### `indent`

```typescript
indent?: string | null;
```

String to use to indent a level in the serialized cDIF text (ex. `"\t"` or `"    "`), or `null` to output as one line.

**Default value**: `null`

### `structureEntrySeparator`

```typescript
structureEntrySeparator?: "," | ";";
```

Separator between object or collection entries in the serialized cDIF text.

**Default value**: `","`

### `addFinalStructureEntrySeparator`

```typescript
addFinalStructureEntrySeparator?: boolean;
```

Whether a separator should be added after the last entry in an object or collection.

**Default value**: if `structureEntrySeparator` is `";"` then `true`, else `false`

### `preprocessors`

```typescript
preprocessors?: ReadonlyArray<SerializerPreprocessorFunction>;
```

Array of preprocessor functions, in order of precedence. Preprocessor functions are called for each value before serialization. They can be used to customize the behavior of the serializer (ex. to add type names to values). See the documentation on [[preprocessors|Postprocessors and preprocessors#preprocessors]] for more information.

**Default value**: `[]`