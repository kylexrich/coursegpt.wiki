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
- `rating`: Required number between 1 and 5 representing the rating of the message.
- `comment`: String for additional comments about the message. Defaults to an empty string.

### CourseSchema

The `CourseSchema` represents a course offered by a school.

Fields:

- `courseName`: Required string for the name of the course.
- `courseCode`: Required string for the course code.
- `department`: Required string for the department the course belongs to.
- `school`: Reference to the `School` document that offers the course.
- `promptTemplates`: Array of strings for GPT-3 prompt templates related to the course.

### ChatSchema

The `ChatSchema` represents a chat between a user and a CourseGPT.

Fields:

- `user`: Reference to the `User` document of the user in the chat.
- `messages`: Array of references to `Message` documents sent in the chat.
- `course`: Reference to the `Course` document that the chat is related to.