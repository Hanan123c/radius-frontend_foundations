# Task 3: Typography and Styling Architecture

## 1. Why is a token named `--color-primary` and not `--blue`?

`--color-primary` describes the purpose of the color in the design. This makes the code easier to maintain because the color can be changed without changing the variable name.

## 2. Why style with classes and not IDs?

Classes can be reused on different HTML elements, while IDs should be unique on a page. Classes also have lower specificity, making CSS easier to maintain and override.

