# Foundation

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: انواع پایه، شناسه‌ها، نتیجه‌ها، خطاها و primitiveهای مستقل از دامنه. ممنوع: منطق تحلیل بازار، تعامل با MT5 یا دسترسی به زیرساخت.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.
