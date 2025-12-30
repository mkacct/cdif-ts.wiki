The behavior of the parser and serializer can be customized using postprocessors and preprocessors respectively. These are functions added to the [[parser configuration's postprocessors array|Configuration: Parser#postprocessors]] and [[serializer configuration's preprocessors array|Configuration: Serializer#preprocessors]] respectively, to modify values after decoding and before encoding respectively. You can use included functions from the [[postprocessors|API: Postprocessors]] and [[preprocessors|API: Preprocessors]] modules of this package, as well as write your own.

## Postprocessors

Postprocessor functions are used to customize the behavior of the parser. For example, they may be used to account for cDIF type names, instantiate objects of appropriate classes, or omit certain properties from the output.

After a parsed value is decoded but before it is returned, all registered postprocessors will be called in sequence. The first one not to return void will take effect. If all postprocessors return void, the value will not be modified.

Postprocessor functions must conform to the `CDIFParserPostprocessorFunction` type, which is as follows:

```typescript
type CDIFParserPostprocessorFunction = (data: {
    key: null | string | number;
    type: string | undefined;
    value: unknown;
}) => PostprocessorResult | typeof CDIF.OMIT_PROPERTY | void

type PostprocessorResult = {
    value: unknown;
}
```

`CDIFParserPostprocessorFunction`'s singular argument is an object with the following properties:

* `key`: `null | string | number` – the key of the current value in its containing object/array, or `null` if it is the root value being parsed
* `type`: `string | undefined` – the cDIF type name of the current value if it is a typed structure, or `undefined` otherwise (if it is a primitive value or anonymous structure)
* `value`: `unknown` – the current value being postprocessed

It may return one of the following values:

* `{value: /* value */}` – replace the value with `value`
* `CDIF.OMIT_PROPERTY` – omit the property from its containing object
* void – try the next postprocessor

(_Note:_ `CDIFParserPostprocessorFunction`'s declared type is more specific than it appears here. This is because if `type` is defined, it can be assumed `value` is at least of type `object`. The declared type accounts for this to ensure TypeScript's automatic type narrowing behaves as expected.)

## Preprocessors

Preprocessor functions are used to customize the behavior of the serializer. For example, they may be used to assign cDIF type names to values, omit certain properties from serialization, or replace values that cannot be serialized as-is.

Before a value is serialized, all registered preprocessors will be called in sequence. The first one not to return void will take effect. If all preprocessors return void, the value will not be modified.

Preprocessor functions must conform to the `CDIFSerializerPreprocessorFunction` type, which is as follows:

```typescript
type CDIFSerializerPreprocessorFunction = (data: {
    key: null | string | number;
    value: unknown;
}) => PreprocessorResult | typeof CDIF.OMIT_PROPERTY | void

type PreprocessorResult = {
    value: unknown;
    type?: string;
}
```

`CDIFSerializerPreprocessorFunction`'s singular argument is an object with the following properties:

* `key`: `null | string | number` – the key of the current value in its containing object/array, or `null` if it is the root value being serialized
* `value`: `unknown` – the current value being preprocessed

It may return one of the following values:

* `{value: /* value */}` – replace the value with `value`
* `{type: /* type name */, value: /* value */}` – replace the value with `value` (must be an object) and assign it the type name `type`
* `CDIF.OMIT_PROPERTY` – omit the property from its containing object
* void – try the next preprocessor

(_Note:_ `PreprocessorResult`'s declared type is more specific than it appears here, since `type` is only allowed if `value` is of type `object`. The union type is not shown here for simplicity's sake.)