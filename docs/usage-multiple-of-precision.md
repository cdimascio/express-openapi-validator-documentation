---
title: ▪️ multipleOfPrecision
---

Accepts values for `multipleOf` that floating point division misses, such as `2.34` for `multipleOf: 0.01`.

!!! note
    ```javascript
    multipleOfPrecision: 6
    ```

## multipleOfPrecision (optional)

An integer from `0` to `Number.MAX_SAFE_INTEGER`. It is passed to Ajv's [`multipleOfPrecision`](https://ajv.js.org/options.html#multipleofprecision) option for request and response validation.

- omitted or `0` (**default**) - `value / multipleOf` must be an exact integer. In JavaScript `2.34 / 0.01` is `233.99999999999997`, so `2.34` fails `multipleOf: 0.01`.
- `n` - `value / multipleOf` may differ from the nearest integer by at most `1e-n`. With `6`, `2.34` passes `multipleOf: 0.01` and `2.345` still fails.

`null` is treated as omitted. Any other value, such as `2.5`, `-1` or `1e21`, throws when the middleware is created, because Ajv writes the number into generated code as `1e-<precision>`.

```javascript
OpenApiValidator.middleware({
  apiSpec: './openapi.yaml',
  multipleOfPrecision: 6,
});
```

### The tolerance trade-off

The check becomes approximate. With `6`, `2.3400000001` also passes `multipleOf: 0.01`, because `234.00000001` is within `1e-6` of `234`. A higher number makes the check stricter. Floating point error grows with the size of the quotient, so a high number rejects valid values again. With `multipleOf: 0.01`, `1234.56` fails from `11` and `2.34` from `14`. With any precision above `0`, a value whose quotient overflows to `Infinity` passes, such as `1e308` for `multipleOf: 0.03`; use `maximum` to bound such values. For values that must be exact, such as money, use integer minor units (cents) or a string with a `pattern`.
