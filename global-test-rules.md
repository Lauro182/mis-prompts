# Global Test Rules

When generating or modifying tests:

## Readability
- Tests must be easy to read and intention-revealing.
- Prefer explicit setup and descriptive names over compact but unclear test code.

## No magic values
- Avoid magic strings or magic numbers when they represent meaningful values.
- Prefer using shared constants instead of inline literals.

Constants usage:
- Use the Groovy `TestConstants` file for Groovy unit tests.
- Use the Java `TestConstants` file for Java acceptance tests.
- Reuse existing constants before introducing new ones.

## Goal
Tests should remain readable, intention-revealing, and maintainable.
