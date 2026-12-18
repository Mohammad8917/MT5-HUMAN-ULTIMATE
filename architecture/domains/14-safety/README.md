# Safety

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: سیاست اقدام، مجوز، تأیید انسانی، اقدامات ممنوع و رفتار fail-closed. ممنوع: تضعیف محدودیت‌های ایمنی محصول.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.
