# Blog App API

REST API for a small social blogging app, built with Spring Boot. Users register and sign in with JWT, write posts with images, choose who can see each post, and browse a paginated, searchable feed. Images are stored on Amazon S3.

Side project built while studying at Saigon Technology University.

## Tech stack

- Java 17, Spring Boot 3.4
- Spring Web, Spring Data JPA (Hibernate), Bean Validation
- Spring Security as an OAuth2 resource server: stateless JWT (HS256, Nimbus), BCrypt password hashing
- MySQL
- AWS SDK v2 for S3 image uploads
- Lombok, Maven

## Features

- **Authentication:** register and log in; both return a signed JWT. Every other endpoint needs `Authorization: Bearer <token>`.
- **Posts:** create a post with text and several images in one multipart request; images go to S3.
- **Visibility:** each post is `PUBLIC`, `FRIENDS` or `PRIVATE`. On a user's page, the author sees all of their own posts, while other users see only public and friends-only posts.
- **Feed and search:** paginated feed with sorting and keyword search on post content; paginated search for users by full name.
- **Error handling:** a global exception handler returns consistent JSON errors (validation failures, duplicate accounts, authentication errors), plus a custom entry point for 401 responses.
- **Data model:** users, posts, nested comments, reactions (like, dislike, angry, laugh) and follow relationships, with JPA auditing for created/updated timestamps. Comments, reactions and follows are modelled but do not have endpoints yet.

## API

| Method | Path | Description |
|---|---|---|
| POST | `/auth/register` | Create an account, returns a JWT |
| POST | `/auth/login` | Log in, returns a JWT |
| GET | `/blogs?pageNum=0&pageSize=5&sortField=createdAt&sortDirection=desc&searchText=` | Feed, paginated and searchable |
| POST | `/blogs` (multipart: `content`, `visibilityScope`, `images[]`) | Create a post with images |
| GET | `/blogs/my-blog/{userEmail}?pageNum=0&pageSize=5` | A user's posts, filtered by visibility |
| GET | `/users?pageNum=0&pageSize=5&searchText=&sortField=` | Search users |
| GET | `/users/{userEmail}` | User profile |

Updating a profile (`PATCH /users/{userEmail}`) and changing an avatar (`PATCH /users/avatar/{userEmail}`) are planned but not implemented yet.

## Project structure

```
src/main/java/vn/ltdt/SocialNetwork
├── config/         security, CORS, S3 client, constants
├── controllers/    REST endpoints
├── services/       business logic, JWT, S3 uploads
├── repositories/   Spring Data JPA repositories
├── models/         JPA entities (user, blog, comment, reaction, follow, image)
├── dtos/           request and response objects
└── exceptions/     custom exceptions and the global handler
```

## Running locally

Requirements: JDK 17, MySQL, and an S3 bucket with an access key.

1. Create a MySQL database, for example `social_network`.
2. Create `src/main/resources/application.yaml` (it is git-ignored, so your secrets stay local):

   ```yaml
   spring:
     datasource:
       url: jdbc:mysql://localhost:3306/social_network
       username: root
       password: ${DB_PASSWORD}
     jpa:
       hibernate:
         ddl-auto: update

   app:
     secretKey: ${JWT_SECRET}   # HS256 key, at least 32 characters

   aws:
     access-key: ${AWS_ACCESS_KEY}
     secret-key: ${AWS_SECRET_KEY}
     region: ap-southeast-1
     bucket: your-bucket-name
   ```

3. Set `DB_PASSWORD`, `JWT_SECRET`, `AWS_ACCESS_KEY` and `AWS_SECRET_KEY` as environment variables, then run:

   ```bash
   ./mvnw spring-boot:run
   ```

CORS allows `http://localhost:3000` and `http://localhost:5173` for a local front-end.
