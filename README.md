# NestJS LMS Practice

NestJS practice: a small LMS API with JWT auth, roles and course management on MongoDB.

## Features

- JWT authentication with role guards
- Courses, modules, lessons and enrollments

## Tech stack

NestJS, TypeScript, MongoDB (Mongoose)

## Run locally

```bash
git clone https://github.com/imamhossenbu/nest-practice.git
cd nest-practice
npm install
```

Create a `.env` file with your own values:

```env
PORT=
DB_URL=
JWT_SECRET=
```

Then start it:

```bash
npm run start:dev
```
