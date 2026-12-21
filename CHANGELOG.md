# Changelog

## 0.1.0-RC.11 - 2026-12-21

### Enhancements

- Speed up CBOR deserialization with literal-int type dispatch, in-place reads for common value heads, faster bignum, float and decimal conversion, and fast paths for unions, lists and maps.

### Bug fixes

- Add continuous fuzz testing with php-fuzzer. Fuzzing found and fixed leaked InvalidArgumentException from timestamp parsing in the CBOR, JSON and XML deserializers, array and object values for text members in the JSON deserializer, non-scalar map keys in CBOR documents, short date-time values in TimestampFormat, query string handling in SignatureV4, trailing newlines in isValidHostLabel, and bare IPv6 hosts in parseURL.
