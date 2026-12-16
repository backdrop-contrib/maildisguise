# Mail Disguise

Backdrop CMS module to disguise (obfuscate) email addresses in content, to
make it harder for mail harvester bots. Helps to prevent receiving spam on
exposed email addresses (displayed on your website).

Ships with a filter for content formats, which works for both, mailto links and plain text email addresses.
Also ships with two field formatters for the Email (core) field type.

## Installation

Install this module using the official Backdrop CMS
[instructions](https://docs.backdropcms.org/documentation/extend-with-modules).

Then go to /admin/config/content/formats and enable the filter "Mail address disguise" for the text formats of your choice.

If using with fields, go to
admin/structure/types/manage/CONTENT_TYPE/display/DISPLAY and set the format
to either "Email link (obfuscated)" or "Email plain text (obfuscated)".

## Issues

Bugs and Feature requests should be reported in the
[Issue Queue](https://github.com/backdrop-contrib/maildisguise/issues)

## Similar modules

* [Invisimail](https://backdropcms.org/project/invisimail)
* [SpamSpan](https://backdropcms.org/project/spamspan)

If web accessibility has priority, choose Invisimail. If you want better protection for mailto links, especially if you plan to prefill mail subject or body via url parameters (example: `?subject=Hello%20World`), choose Mail Disguise.

## Current maintainers

* [Indigoxela](https://github.com/indigoxela)

## License

This project is GPL v2 software. See the LICENSE.txt file in this directory for complete text.
