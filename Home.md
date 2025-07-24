This is a parser and serializer for [cDIF](https://github.com/mkacct/cdif/blob/main/spec.md), an intuitive and versatile textual data interchange format.

Check the [README](https://github.com/mkacct/cdif-ts#readme) for installation and basic usage examples.

## Guides

* [[Configuration]] – Description of available configuration options when constructing the CDIF object
    * [[File formatter configuration|Configuration (file formatter)]] – Description of available configuration options when serializing to a file string
* [[Postprocessors and preprocessors]] – Advanced configuration of parsing (postprocessors) and serialization (preprocessors)

## API reference

* [[Main|API: main]] – `"@mkacct/cdif"`: The package's main module, containing all of the expected features
* [[Postprocessors|API: postprocessors]] – `"@mkacct/cdif/postprocessors"`: Included parser postprocessor functions for convenience of advanced configuration
* [[Preprocessors|API: preprocessors]] – `"@mkacct/cdif/preprocessors"`: Included serializer preprocessor functions for convenience of advanced configuration