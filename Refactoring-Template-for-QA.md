# Code Review Commenting Guidelines

## Overview

When performing code reviews, we base our comments and suggestions on the established best practices outlined in the [Refactoring Catalog](https://refactoring.com/catalog/). This catalog serves as a comprehensive resource for improving code quality by recommending effective refactoring techniques.

## Purpose of Using the Catalog

- Ensure code is clean, maintainable, and readable.

- Provide constructive feedback grounded in industry-standard practices.

- Promote consistent coding standards across the project.

## Commenting Approach

- When commenting on code, we refer to specific refactoring techniques from the catalog. This allows developers to clearly understand the reasoning behind suggested changes and provides actionable guidance for improvement.

### Examples of Common Refactoring References:

- Remove Duplicate Code: Applied when redundant code is detected, ensuring the codebase remains clean and concise.

- Replace Temp with Query: Recommended when temporary variables can be eliminated by directly applying expressions for improved clarity.

- Introduce Parameter Object: Used when a function has multiple parameters, making it more maintainable by encapsulating related data into a single object.

- Rename Variable: Suggested when variable names are unclear or misleading, enhancing code readability.

- Consolidate Conditional Expression: Encouraged when multiple conditions can be simplified into a single, clear expression.

### Example Comment

`The useState declaration for selectedLocation is duplicated, which is unnecessary. Removing the redundant state declaration avoids confusion and ensures cleaner code. This follows the Remove Duplicate Code refactoring from the catalog.`

By consistently applying the principles from the Refactoring Catalog, we ensure our code remains scalable, maintainable, and easy to read.