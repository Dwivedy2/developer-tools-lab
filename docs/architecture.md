# JSON Formatter – Software Design Document

**Version:** 1.0  
**Status:** Approved Architecture  
**Technology:** HTML, CSS, Vanilla JavaScript

## 1. Project Overview

A browser-based developer utility to format, minify, and validate JSON data.

All processing will happen locally in the browser. No backend, database, or external API is required.

## 2. Technology Stack

- HTML5 – Structure
- CSS3 – Styling
- Vanilla JavaScript – Application logic
- Browser JSON API – JSON parsing and serialization
- GitHub Pages – Deployment

## 3. Functional Requirements

### 3.1 Format JSON
- Accept JSON input.
- Validate input automatically.
- Convert valid JSON into readable, indented JSON.
- Display the result in the output textarea.

### 3.2 Minify JSON
- Accept JSON input.
- Validate input automatically.
- Remove unnecessary whitespace and indentation.
- Preserve all JSON data and values.

### 3.3 Validate JSON
- Validation will happen automatically when Format or Minify is clicked.
- Empty input and invalid JSON will be handled separately.
- No separate Validate button is required.

### 3.4 Copy Output
- Copy the currently displayed output.
- Copy must work for both current and outdated output.
- Disable Copy when no output exists.

### 3.5 Clear
- A single Clear button will clear both textareas.
- Clear existing error messages.
- Reset output-related state.

## 4. UI Structure

### Input Section
- Input textarea.
- Format button.
- Minify button.

### Output Section
- Output textarea.
- Copy button.
- Output status indicator.

### Common Controls
- Clear button.
- Error message area.

## 5. Output Status

Three possible states:

| Status | Meaning |
|---|---|
| Fresh | Output matches current input |
| Outdated | Input has changed since processing |
| No Output | No output has been generated |

The UI must display the word **OUTDATED**, not STALE.

When input changes, previous output must remain visible.

If the input is restored to the previously processed value, the output becomes Fresh again.

## 6. Error Handling

- Empty input: Display "Please enter JSON."
- Invalid JSON: Display a meaningful syntax error.
- Valid JSON: Execute the requested operation.
- Failed processing: Preserve previously generated output.
- If previous output does not match current input, keep the OUTDATED indicator visible.

## 7. Application State Design

Initial state variables:

- `input` – Current user input.
- `output` – Last successfully generated output.
- `lastProcessedInput` – Input used to generate the output.
- `error` – Current operation error, if any.

Derived values:

- `hasOutput` – Whether output exists.
- `isStale` – Whether current input differs from last processed input.

The internal variable may be called `isStale`, but the UI must display OUTDATED.

## 8. Function Responsibilities

- `formatJSON()` – Format JSON.
- `minifyJSON()` – Minify JSON.
- `validateJSON()` – Validate JSON syntax.
- `copyOutput()` – Copy output.
- `clearFields()` – Reset the application.

Functions should have clear and separate responsibilities.

## 9. Folder Structure

```text
json-formatter/
├── index.html
├── css/
│   └── style.css
├── js/
│   └── app.js
└── README.md
```

## 10. Testing Requirements

- Valid JSON formatting.
- Valid JSON minification.
- Empty input handling.
- Invalid JSON handling.
- Previous output preservation.
- Outdated status tracking.
- Restoring previous input.
- Copying fresh and outdated output.
- Clear functionality.

## 11. Future Enhancements

- Syntax highlighting.
- Dark mode.
- JSON tree viewer.
- JSON difference checker.
- Advanced error highlighting.

These features are outside the initial release scope.

## 12. Development Milestones

1. Basic UI development.
2. JSON formatting.
3. JSON minification.
4. Validation and application state.
5. Copy and Clear functionality.
6. Testing and code review.
7. Deployment.

## 13. Engineering Principles

- Keep the application simple.
- Follow separation of concerns.
- Avoid unnecessary abstractions.
- Preserve user data whenever possible.
- Use input as the source of truth.
- Derive state wherever practical.
- Write readable and maintainable code.
- Test edge cases before deployment.