# Login_register_pages

Angular Authentication Project

This project is a simple, fully functional Angular application that includes Login, Signup, and User Registration pages. It uses Angular Reactive Forms with validation, a fake JWT authentication mechanism, and a dashboard that displays the logged-in user's name. The project is designed to be responsive, cleanly structured, and easy to understand for development and review.

How to Use This Project

Follow the steps below to set up, run, and use the application from start to finish.

1. Install Dependencies

Open a terminal inside the project folder and run:

npm install


This installs all required Angular and project-related packages.

2. Run the Development Server

Start the Angular app by running:

ng serve -o


The application will automatically open in your browser at:

http://localhost:4200/

Application Flow
3. Opening the Application

When you open the project in the browser, the first page shown will be the Login screen by default.

4. Creating a New Account (Signup)

Click on the "Create an account" or "Signup" button (based on your UI).

Fill out the registration form with the required fields:

Full Name

Email

Password

Confirm Password

The form uses built-in validators to check for:

Valid email format

Minimum password length

Matching password and confirm password

Submit the form.

The system will store the user in a static mock database inside the fake backend (interceptor).

If the email already exists, you will see an error message.

5. Logging In

Return to the Login screen.

Enter the registered email and password.

After clicking Login:

The fake backend verifies the credentials.

A fake JWT token is generated and stored in localStorage.

The username is also stored in localStorage.

You will be redirected to the Dashboard.

If the credentials are incorrect, an error message will appear.

6. Dashboard

Once logged in:

The dashboard shows a welcome message that includes the logged-in user's name (retrieved from localStorage).

The page layout is styled with basic CSS for readability and structure.

7. Logging Out

The Logout option clears all authentication data from localStorage and redirects back to the Login page.

Summary

This Angular project demonstrates a complete front-end authentication workflow without using a real backend.
All login, signup, and token authentication logic is handled using Angular services, interceptors, and localStorage, making the app fully functional for testing or demonstration purposes.
