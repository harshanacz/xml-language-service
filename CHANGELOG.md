# Changelog

## Unreleased

- `XMLAttribute.valueEnd` is now exclusive, like `nameEnd`. Use
  `text.slice(valueStart, valueEnd)` to read the full value without quotes.
  Callers that previously added one to the end offset should remove that adjustment.
