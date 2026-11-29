# Task 4: Web Forms and Native Validation

## 1. Registration Form

The registration form is created for Jimma Community Library. It collects personal information, account details, membership type, interests and education level.

The form uses different HTML input types, including text, email, telephone, date, number, password, radio buttons, checkboxes, select and textarea.

It also uses labels, fieldsets and legends to make the form clear and accessible.

## 2. Native Browser Validation Tests

| Field | Input Used | Expected Result | Actual Result |
|---|---|---|---|
| Full Name | Empty | Browser prevents submission | Passed |
| Email | hanantest.com | Browser shows invalid email message | Not tested |
| Full Name | A | Browser rejects a name shorter than 2 characters | Not tested |
| Username | abc | Browser rejects username shorter than 4 characters | Not tested |
| Age | 150 | Browser rejects number above 100 | Not tested |
| Date of Birth | 2021-01-01 | Browser rejects date after maximum date | Not tested |
| Password | abc | Browser rejects password shorter than 8 characters | Not tested |
| Agreement | Unchecked | Browser prevents submission | Not tested |

The empty Full Name test was performed successfully. The browser displayed "Please fill out this field."

## 3. GET and POST Methods

The registration form uses the POST method to send information in the request body.

The search form uses the GET method. GET sends search information in the URL as a query string.

For example:

`/search?q=library`

## 4. Button Types

- Submit: Sends the form information.
- Reset: Clears the form and returns fields to their initial values.
- Button: Creates a general button that does not submit or reset a form by default.

## 5. Why Browser Validation Is Not Enough

Browser validation helps users enter correct information before submitting a form. However, it can be bypassed. A real server must also validate and check all submitted information to protect the system and its data.

