# Fresh Connect Admin Panel

This project was bootstrapped with [Create React App](https://github.com/facebook/create-react-app).

## Setup and Running Instructions

### Prerequisites
- Node.js (v14 or higher)
- npm (v6 or higher)
- MongoDB running on localhost:27017

### Installation

1. Install dependencies:
```bash
npm install
```

2. Make sure MongoDB is running on your system.

## Available Scripts

In the project directory, you can run:

### `npm start`

Runs the frontend app in the development mode.\
Open [http://localhost:3000](http://localhost:3000) to view it in the browser.

The page will reload if you make edits.\
You will also see any lint errors in the console.

### `npm run server`

Runs the backend server on port 5004.\
API will be available at [http://localhost:5004/api](http://localhost:5004/api).

### `npm run dev`

Runs both the frontend and backend concurrently.\
This is the recommended way to run the application during development.

### `npm test`

Launches the test runner in the interactive watch mode.\
See the section about [running tests](https://facebook.github.io/create-react-app/docs/running-tests) for more information.

### `npm run build`

Builds the app for production to the `build` folder.\
It correctly bundles React in production mode and optimizes the build for the best performance.

The build is minified and the filenames include the hashes.\
Your app is ready to be deployed!

See the section about [deployment](https://facebook.github.io/create-react-app/docs/deployment) for more information.

## Using the Start Script

For convenience, a start script has been provided:

```bash
./start-admin.sh
```

This script will install dependencies and run both the backend and frontend concurrently.

## Troubleshooting

### Common Issues

1. **Backend connection issues**
   - Ensure MongoDB is running on localhost:27017
   - Check if the backend server is running on port 5004

2. **Frontend not loading**
   - Make sure react-scripts is properly installed
   - Check for any console errors in the browser developer tools

3. **API requests failing**
   - Verify that the proxy settings in setupProxy.js are correct
   - Ensure the backend server is running

### `npm run eject`

**Note: this is a one-way operation. Once you `eject`, you can’t go back!**

If you aren’t satisfied with the build tool and configuration choices, you can `eject` at any time. This command will remove the single build dependency from your project.

Instead, it will copy all the configuration files and the transitive dependencies (webpack, Babel, ESLint, etc) right into your project so you have full control over them. All of the commands except `eject` will still work, but they will point to the copied scripts so you can tweak them. At this point you’re on your own.

You don’t have to ever use `eject`. The curated feature set is suitable for small and middle deployments, and you shouldn’t feel obligated to use this feature. However we understand that this tool wouldn’t be useful if you couldn’t customize it when you are ready for it.

## Learn More

You can learn more in the [Create React App documentation](https://facebook.github.io/create-react-app/docs/getting-started).

To learn React, check out the [React documentation](https://reactjs.org/).
# Fresh-Connect
