[[API|Home#API reference]] › **"@mkacct/cdif/postprocessors"**

`"@mkacct/cdif/postprocessors"` contains included parser postprocessors to make advanced configuration of the parser more convenient. Note that the exported functions are not postprocessor functions themselves; rather, they return postprocessor functions. (See the documentation on [[postprocessors|Postprocessors and preprocessors#Postprocessors]] for more information.)

## `postprocessType()`

```typescript
function postprocessType(
    type: string,
    fn: ParserPostprocessorFunction
): ParserPostprocessorFunction
```

Returns a postprocessor that applies the given postprocessor function (`fn`) if the parsed value has the given type name (`type`). (Otherwise it returns void, continuing to the next postprocessor as usual.)

(_Note:_ `fn`'s declared type is more specific than `ParserPostprocessorFunction` to ensure TypeScript's automatic type narrowing behaves as expected, but it is more meaningfully described simply as `ParserPostprocessorFunction`.)

**Parameters**:

* `type`: `string` – the type identifier to postprocess
* `fn`: `ParserPostprocessorFunction` – the postprocessor function to apply if the type matches

**Returns**:

* `ParserPostprocessorFunction` – the postprocessor function