## 📨 Contact Form with JavaScript Validation ##
## 🎯 Objective ##

-Build a simple Contact Form with client-side validation for user inputs — Name, Email, and Message — using HTML, CSS, and JavaScript.

-🛠️ Tools & Technologies

-HTML5 – For form structure

-CSS3 – For styling and layout

-JavaScript (Vanilla JS) – For form validation and user feedback

-VS Code – Code editor

-Chrome Browser – For testing

## 📋 Features ##

1. ✅ Input fields: Name, Email, and Message
2. ✅ Client-side validation using JavaScript
3. ✅ Prevents form submission on invalid input
4. ✅ Real-time error messages displayed below inputs
5. ✅ Email validation using Regex
6. ✅ Displays success message when all inputs are valid (no backend submission)

## 💻 Project Structure ##
contact-form-validation

-index2.html        # Main HTML form

-style2.css         # CSS styling for the form

-script1.js         # JavaScript validation logic

## ⚙️ How It Works ##

-The user fills in the Name, Email, and Message fields.

-On clicking Submit, JavaScript checks:

-If all fields are non-empty

-If the email is valid (using regex)

-If validation fails → Error messages appear below each input.

-If validation passes → A success message is displayed.

-The form does not actually send data to a server (client-side only).

-🧩 Example Email Validation Regex
-const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

## 🧠 Concepts Learned ##

-HTML form elements and attributes

-CSS form layout and styling

-DOM manipulation with JavaScript

-Event listeners (onsubmit, preventDefault())

-Regular Expressions (Regex) for input validation

-Providing real-time user feedback

## 🚀 How to Run ##

-Open the project folder in VS Code.

-Right-click on index.html and select “Open with Live Server” (if using VS Code Live Server extension).

-Fill out the form and test various input cases:

-Empty fields

-Invalid email format

-Valid input (should show success message)

## 🧪 Test Cases ##
Test Case	Input	Expected Result
Empty name/email/message	Leave one or more fields empty	Show “This field is required” error
Invalid email	test@.com	Show “Invalid email address”
Valid inputs	All fields filled correctly	Show “Form submitted successfully!”
Special characters in name	@#%$	Show “Invalid name” or similar (optional)
## 📄 Outcome ##

-By completing this project, you’ll learn:

-How to build and validate forms with JavaScript

-How to use regex for email checking

-How to provide visual feedback for users

-How to prevent form submission until all inputs are valid
