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

## MongoDB Schemas

### UserSchema

The `UserSchema` represents a user of the system. 

Fields:

- `username`: Required, unique string representing the username of the user.
- `password`: Required string for the user's password.
- `email`: Required, unique string for the user's email.
- `type`: String indicating whether the user is a "Student" or "Professor". Defaults to "Student".
- `profilePicture`: String for the URL of the user's profile picture. Defaults to an empty string.
- `firstName`: Required string for the user's first name.
- `lastName`: Required string for the user's last name.
- `dateOfBirth`: Required date object for the user's date of birth.
- `chats`: Array of references to `Chat` documents that the user is part of.
- `school`: Reference to the `School` document that the user attends.
- `favourites`: Array of references to `Course` documents that the user has favorited.

### SchoolSchema

The `SchoolSchema` represents a school.

Fields:

- `name`: Required, unique string for the school's name.
- `location`: Required string for the school's location.
- `type`: Required string indicating the type of school, can be "University", "College", or "High School".
- `website`: String for the school's website. Defaults to an empty string.
- `logo`: String for the URL of the school's logo. Defaults to an empty string.
- `courses`: Array of references to `Course` documents that the school offers.

### QAPairSchema

The `QAPairSchema` represents a question and answer pair.

Fields:

- `chat`: Required reference to the `Chat` document where the Q&A pair originated.
- `course`: Required reference to the `Course` document that the Q&A pair is related to.
- `question`: Required reference to the `Message` document representing the question.
- `answer`: Required reference to the `Message` document representing the answer.
- `keywords`: Required array of strings representing keywords related to the Q&A pair.

### MessageSchema

The `MessageSchema` represents a chat message.

Fields:

- `chat`: Required reference to the `Chat` document where the message was sent.
- `user`: Required reference to the `User` document representing the sender of the message.
- `senderType`: Required string indicating whether the sender is a "User" or a "CourseGPT".
- `content`: Required string for the content of the message.

### FeedbackSchema

The `FeedbackSchema` represents feedback given to a message.

Fields:

- `user`: Required reference to the `User` document of the user giving the feedback.
- `message`: Required reference to the `Message` document that the feedback is for.
- `rating`: Required number between 

