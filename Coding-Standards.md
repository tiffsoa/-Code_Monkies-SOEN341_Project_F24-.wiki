# Coding Standards
To maintain uniformity and improve collaboration across the team, the following coding standards must be adhered to throughout the project:
## HTML Naming Conventions
1. Element IDs and Classes:
* Use camelCase for all HTML id and class names.
* Example:
<div id="userForm"></div>
<button class="submitButton"></button>
2. File Names:
* Use lowercase with hyphens to separate words.
* Example: create-group.html, user-profile.html

## View Function Naming
1. Function Names:
* Use camelCase for all view function names.
* Example:
def createGroupPage(request):
    # Function implementation
2.File Names:
* Use lowercase with underscores for Python files.
* Example: views.py, user_management.py

## CSS Naming Conventions
1. Classes and IDs:
* Use camelCase for consistency with HTML.
* Avoid underscores or hyphens in class and ID names.
2. Component Prefixes:
* For reusable components, prefix the class name with the component name.
* Example:
.buttonPrimary {
    /* styles */
}

## JavaScript Naming Conventions
1. Variables and Functions:
* Use camelCase for variables and function names.
* Example:
let userList = [];
function addUser() {
    // Function implementation
}

2. Constants:
* Use UPPER_SNAKE_CASE for constants.
* Example:
const MAX_USERS = 100;

## General Guidelines
1. Always write descriptive and meaningful names for variables, functions, and files.
2. Avoid abbreviations unless widely understood (e.g., msg for message).
3. Include comments for complex logic and document your functions using docstrings (Python) or JSDoc (JavaScript).
4. Follow proper indentation and line spacing:
* 4 spaces for Python.
* 2 spaces for HTML, CSS, and JavaScript.
5. Linting and Formatting:
* Use tools like Prettier (HTML, CSS, JS) and Black (Python) to format code before committing.

## Version Control Standards
1. Commit messages should be concise and follow this structure:
* [Component/Feature]: Short description
* Example: [LoginPage]: Add user authentication API integration
2. Follow branching conventions:
* Feature branches: feature/<feature-name>
* Bugfix branches: bugfix/<bug-description>







