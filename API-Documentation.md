## User API
- `GET /api/users/:userId`: Retrieves user details for the provided userId.
- `POST /api/users`: Creates a new user. Request body should contain user details.
- `PUT /api/users/:userId`: Updates user details for the provided userId. Request body should contain updated fields.
- `DELETE /api/users/:userId`: Deletes the user with the provided userId.

## Chat API
- `GET /api/users/:userId/chats/:chatId`: Retrieves chat details for the provided chatId for a userId.
- `POST /api/users/:userId/chats`: Creates a new chat for a userId. Request body should contain chat details.
- `PUT /api/users/:userId/chats/:chatId`: Updates chat details for the provided chatId for a userId. Request body should contain updated fields.
- `DELETE /api/users/:userId/chats/:chatId`: Deletes the chat with the provided chatId for a userId.

## Message API
- `GET /api/users/:userId/chats/:chatId/messages/:messageId`: Retrieves message details for a messageId inside a chatId for a userId.
- `POST /api/users/:userId/chats/:chatId/messages`: Creates a new message for a chatId for a userId. Request body should contain message details.
- `PUT /api/users/:userId/chats/:chatId/messages/:messageId`: Updates message details for a messageId inside a chatId for a userId. Request body should contain updated fields.
- `DELETE /api/users/:userId/chats/:chatId/messages/:messageId`: Deletes the message with the messageId inside a chatId for a userId.

## QAPair API
- `GET /api/users/:userId/chats/:chatId/qaPairs/:qaPairId`: Retrieves QAPair details for a qaPairId inside a chatId for a userId.
- `POST /api/users/:userId/chats/:chatId/qaPairs`: Creates a new QAPair for a chatId for a userId. Request body should contain QAPair details.
- `PUT /api/users/:userId/chats/:chatId/qaPairs/:qaPairId`: Updates QAPair details for a qaPairId inside a chatId for a userId. Request body should contain updated fields.
- `DELETE /api/users/:userId/chats/:chatId/qaPairs/:qaPairId`: Deletes the QAPair with the qaPairId inside a chatId for a userId.

## Feedback API
- `GET /api/users/:userId/chats/:chatId/messages/:messageId/feedbacks/:feedbackId`: Retrieves feedback details for a feedbackId for a messageId inside a chatId for a userId.
- `POST /api/users/:userId/chats/:chatId/messages/:messageId/feedbacks`: Creates a new feedback for a messageId inside a chatId for a userId. Request body should contain feedback details.
- `PUT /api/users/:userId/chats/:chatId/messages/:messageId/feedbacks/:feedbackId`: Updates feedback details for a feedbackId for a messageId inside a chatId for a userId. Request body should contain updated fields.
- `DELETE /api/users/:userId/chats/:chatId/messages/:messageId/feedbacks/:feedbackId`: Deletes the feedback with the feedbackId for a messageId inside a chatId for a userId.

## Course API
- `GET /api/schools/:schoolId/courses/:courseId`: Retrieves course details for a courseId for a schoolId.
- `POST /api/schools/:schoolId/courses`: Creates a new course for a schoolId. Request body should contain course details.
- `PUT /api/schools/:schoolId

/courses/:courseId`: Updates course details for a courseId for a schoolId. Request body should contain updated fields.
- `DELETE /api/schools/:schoolId/courses/:courseId`: Deletes the course with the courseId for a schoolId.

## School API
- `GET /api/schools/:schoolId`: Retrieves school details for the provided schoolId.
- `POST /api/schools`: Creates a new school. Request body should contain school details.
- `PUT /api/schools/:schoolId`: Updates school details for the provided schoolId. Request body should contain updated fields.
- `DELETE /api/schools/:schoolId`: Deletes the school with the provided schoolId.