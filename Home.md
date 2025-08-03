# Step 1: Prerequisites
Before you begin, ensure you have the following installed on your machine:

* Node.js & npm: Download and install Node.js from [https://nodejs.org/.](https://nodejs.org/.). npm (Node Package Manager) is included with Node.js.

* VS Code: Install Visual Studio Code, if you haven't already.

# Step 2: Create a New React Project
Open your terminal or command prompt and navigate to the directory where you want to create your project. Use a tool like Vite to quickly create a new React project.

Run the following command to create a new project called meal-planner:
``npm create vite@latest meal-planner -- --template react``
Navigate into the new project directory:
``cd meal-planner``

# Step 3: Install Dependencies
Now, install all the libraries the application uses, including Firebase, Tailwind CSS, Framer Motion, and Lucide-React.
``npm install firebase tailwindcss postcss autoprefixer framer-motion lucide-react``
After installation, set up Tailwind CSS by generating its configuration files:
``npx tailwindcss init -p``

# Step 4: Configure Tailwind CSS
You need to configure Tailwind to find and process your React component files.

Open the tailwind.config.js file and replace its contents with the following:
``/** @type {import('tailwindcss').Config} */
export default {
  content: [
    "./index.html",
    "./src/**/*.{js,ts,jsx,tsx}",
  ],
  theme: {
    extend: {},
  },
  plugins: [],
}
``
Next, open ``src/index.css`` and import the Tailwind directives. You can remove any existing CSS in this file.
``
@tailwind base;
@tailwind components;
@tailwind utilities;
``

# Step 5: Migrate the Application Code
Now, you can copy the code from the "weekly-meal-planner" artifact into your new project.

Delete the default `App.css` and `App.jsx` files in the `src` directory.

Create a new `App.jsx` file and paste the entire code from the provided React immersive into it.

Add the Inter font to your `index.html` file by adding the following line inside the `<head>` tag:

`<link rel="preconnect" href="https://fonts.googleapis.com">`
`<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>`
`<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap" rel="stylesheet">`


# Step 6: Configure Firebase and Gemini API
The code provided in the immersive uses placeholder variables for Firebase and the Gemini API (__firebase_config, __initial_auth_token, etc.). These are specific to this environment and must be replaced with your own credentials.

Firebase:

* Go to the [Firebase Console](https://console.firebase.google.com/).

* Create a new project.

* Add a web app to your project to get your `firebaseConfig` object.

* The immersive's code is set up for anonymous authentication, which you should enable in the Firebase Console under Authentication > Sign-in method.

* In your `App.jsx` file, find the line `const firebaseConfig = ...` and replace the placeholder object with your actual `firebaseConfig` from the Firebase Console. You can also define the appId here.

Gemini API:

* Go to Google AI Studio at [https://aistudio.google.com/app/apikey](https://aistudio.google.com/app/apikey) to generate an API key.

* In `App.jsx`, find the line `const apiKey = "";` and replace the empty string with your Gemini API key.

Remove the Placeholder Variables: Since you're no longer in the Canvas environment, you should remove the placeholder variables. Find the following lines and either comment them out or remove them, as they will cause errors:

`// const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : {};`
`// const initialAuthToken = typeof __initial_auth_token !== 'undefined' ? __initial_auth_token : null;`
`// const appId = typeof __app_id !== 'undefined' ? __app_id : 'default-app-id';`


# Step 7: Run the Application
With all the setup complete, you can now start your local development server.

`npm run dev`

Your app will be available at `http://localhost:5173` (or a similar address) in your web browser. You can now start using and modifying the application locally.

