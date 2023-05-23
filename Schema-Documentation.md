## Chat Schema

- `user`: ObjectId (ref: User) [required]
- `messages`: Array of ObjectId (ref: Message)
- `course`: ObjectId (ref: Course)
- `deleted`: Boolean (default: false)
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)

## Course Schema

- `courseName`: String [required]
- `courseCode`: String [required]
- `department`: String [required]
- `school`: ObjectId (ref: School) [required]
- `promptTemplates`: Array of String

## Feedback Schema

- `user`: ObjectId (ref: User) [required]
- `message`: ObjectId (ref: Message) [required]
- `rating`: Number [required] (min: 1, max: 5)
- `comment`: String (default: '')
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)

## Message Schema

- `chat`: ObjectId (ref: Chat) [required]
- `user`: ObjectId (ref: User) [required]
- `senderType`: String [required] (enum: ['User', 'CourseGPT'])
- `content`: String [required]
- `deleted`: Boolean (default: false)
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)

## QAPair Schema

- `chat`: ObjectId (ref: Chat) [required]
- `course`: ObjectId (ref: Course) [required]
- `question`: ObjectId (ref: Message) [required]
- `answer`: ObjectId (ref: Message) [required]
- `keywords`: Array of String [required]
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)

## School Schema

- `name`: String [required, unique]
- `location`: String [required]
- `type`: String [required] (enum: ['University', 'College', 'High School'])
- `website`: String (default: '')
- `logo`: String (default: '')
- `courses`: Array of ObjectId (ref: Course)
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)

## User Schema

- `email`: String [required, unique]
- `password`: String [required]
- `type`: String (enum: ['Student', 'Professor', 'Admin', 'Developer'], default: 'Student')
- `profilePicture`: String (default: '')
- `firstName`: String [required]
- `lastName`: String [required]
- `dateOfBirth`: Date [required]
- `chats`: Array of ObjectId (ref: Chat)
- `school`: ObjectId (ref: School)
- `favourites`: Array of ObjectId (ref: Course)
- `createdAt`: Date (auto-generated)
- `updatedAt`: Date (auto-generated)