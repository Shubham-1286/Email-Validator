# validateEmail

`validateEmail` is a simple single-page HTML project that allows a user to enter an email address and validate it using client-side JavaScript.

## Overview

This project demonstrates a minimal email validation page built with:
- HTML for structure
- CSS for styling
- JavaScript for validation logic

The interface provides a text input field and a Validate button. When the button is clicked, the application checks whether the entered email contains both `@` and `.` characters and displays a success or error message.

## Project Structure

- `validateEmail.html` — the complete application file containing markup, styles, and script.
- `README.md` — this file, describing the project.

## Features

- Responsive centered layout using Flexbox.
- Clean dark-themed design with high contrast.
- Client-side email validation with instant feedback.
- Success and error state messages clearly displayed.
- Prevents form submission to ensure validation happens before any page refresh.

## How it Works

1. The user types an email address into the input field.
2. The user clicks the `Validate` button.
3. The `validateEmail()` JavaScript function runs.
4. The script checks:
   - whether the input is empty
   - whether the input contains `@`
   - whether the input contains `.`
5. The result is shown in the `#result` message area.

## Validation Logic

The application uses a basic validation rule:
- If the input is empty, it shows an error telling the user to enter an email.
- If the input does not contain both `@` and `.`, it shows an invalid email message.
- Otherwise, it shows a message that the email address is valid.

## Usage

To use this project:
1. Open `validateEmail.html` in any modern web browser.
2. Enter an email address in the field.
3. Click `Validate`.
4. Read the message displayed below the form.

## Example

Valid email example:
- `example@gmail.com`

Invalid email examples:
- `examplegmail.com` (missing `@`)
- `example@com` (missing `.`)
- `` (empty input)

## Notes and Limitations

- This validation is intentionally simple and does not cover all valid email formats.
- It only checks for the presence of `@` and `.` and does not verify placement rules or domain validity.
- For production-grade validation, consider using a regular expression or server-side validation.

## Recommended Improvements

Possible enhancements include:
- adding a more complete email regex pattern
- trimming whitespace from the input before validation
- supporting an `email` input type for native browser validation
- showing inline validation as the user types
- separating CSS and JavaScript into dedicated files for maintainability

## Browser Support

This project works in all modern browsers, including:
- Google Chrome
- Mozilla Firefox
- Microsoft Edge
- Safari

## License

This project is free to use and modify for learning or demonstration purposes.
