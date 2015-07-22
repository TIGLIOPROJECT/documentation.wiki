# Design Summary

This will be a Javascript library which provides a plugin which can be activated on a text input element in any HTML page to add the following Leiden+ functionality:

1. Syntax/error highlighting on user input
2. Helper menu which provides one-click access to common (or all?) Leiden+ (per screenshot)
![](https://raw.githubusercontent.com/TIGLIOPROJECT/documentation/master/img/leidenhelper.png)
3. Try It! functionality which submits to an endpoint which can validate and convert to/from Leiden+/XML
4. Context-sensitive documentation with examples

Configurable options:

1. location of tryit! endpoint
2. location of documentation service endpoint?
3. grammar to use (text, translation, literary, etc.) - maybe defaults configurable + user-selectable

# Useful starting points

The following code from SoSOL can provide some frame of reference, and examples:

[Leiden Helper menu](https://github.com/sosol/sosol/blob/master/app/views/ddb_identifiers/_leiden_helpers.haml)

[Leiden javascript](https://github.com/sosol/sosol/blob/master/public/javascripts/leiden.js)

[Leiden translation javascript](https://github.com/sosol/sosol/blob/master/public/javascripts/translation_leiden.js)

[Papyri.info Leiden+ docs converted to markdown] (https://github.com/papyri/site-docs/blob/master/leiden_plus.md)

