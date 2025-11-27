# Dependencies 

## ckeditor/ckeditor 

Described here: https://avan.tech/item115387

Related to https://avan.tech/ckeditor-securitystatus Tiki is safe

## league/commonmark: current 1.6.7

Cross-site scripting (XSS) vulnerability in the [Attributes extension](https://commonmark.thephpleague.com/extensions/attributes/) of the league/commonmark library (versions 1.5.0 through 2.6.x) allows remote attackers to insert malicious JavaScript calls into HTML.

Patched in 2.7.0

Workarounds
If upgrading is not feasible, please consider:

Disabling the AttributesExtension for untrusted users
[Filtering the rendered HTML through a library like HTMLPurifier](https://commonmark.thephpleague.com/security/#additional-filtering)
