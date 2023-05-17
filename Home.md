# Welcome to the coursegpt wiki!

## Project Folder Structure

Our project is organized into two main directories: `client` and `server`.

- client/
  - public/
  - src/
    - components/
    - pages/
    - redux/
    - api/
    - styles/
    - App.js
    - index.js

- server/
  - controllers/
  - models/
  - routes/
  - utils/
  - index.js


### Client Directory

This directory holds all of the frontend code related to React.js.

- `public/` - This is where the static files would go.

- `src/` - This directory will contain all the custom code.

  - `components/` - These are the building blocks of any React UI. A component could be a button, a form, a modal, etc.

  - `pages/` - These are sections of the site, such as a home page, about page, contact page, etc.

  - `redux/` - This is where Redux-related files, such as actions, reducers, and store, would go.

  - `api/` - This is where you could put your API-related files, such as Axios configuration.

  - `styles/` - This is where you can store CSS or styling files.

  - `App.js` - This is the root component of your app.

  - `index.js` - This is the JavaScript entry point.


### Server Directory

This directory contains all the backend code related to Express.js and Node.js.

- `controllers/` - This directory contains the controllers that handle the logic for different routes.

- `models/` - This directory contains the schema definitions for your Mongoose models (MongoDB).

- `routes/` - This directory contains the route definitions for your API.

- `utils/` - This directory can be used to hold utility functions.

- `index.js` - This is the entry point to your app on the server-side.



