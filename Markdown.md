# Clownfish - markdown

As a content creator, you can use the Markdown language to create simple HTML elements. Clownfish uses the [Flexmark](https://github.com/vsch/flexmark-java) system, which is equipped with extensions. These extensions can be enabled via the properties table.
Flexmark uses the [CommonMark](https://spec.commonmark.org/0.28/) specifiaction.

To specify a content field, that can be edited with markdown language, you have to create a [[class]] with a markdown type field.

The following extensions are currently available:

|  Extension   |   Property name   |
|--------------|-------------------|
|    AbbreviationExtension  |   markdown_AbbreviationExtension  |
|    AdmonitionExtension    |   markdown_AdmonitionExtension    |
|    AnchorLinkExtension    |   markdown_AnchorLinkExtension    |
|    AsideExtension         |   markdown_AsideExtension         |
|    AttributesExtension    |   markdown_AttributesExtension    |
|    StrikethroughExtension |   markdown_StrikethroughExtension |
|    TablesExtension        |   markdown_TablesExtension        |
|    JekyllTagExtension     |   markdown_JekyllTagExtension     |

To use an extension, it is entered in the table on the properties page. For example, to use the _TablesExtension_, enter `markdown_TablesExtension` with the value `on` as the property. To switch off an extension, you can delete the property or set the value to something else than `on`.

Further informations on extension can be found [here](https://github.com/vsch/flexmark-java/wiki/Extensions).