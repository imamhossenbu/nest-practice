<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="NestJS LMS Practice cover with a sample of its code">

# NestJS LMS Practice

**NestJS practice: a small LMS API with JWT auth, roles and course management on MongoDB**

<img src="https://img.shields.io/badge/NestJS-E0234E?style=flat-square&logo=nestjs&logoColor=white" alt="NestJS">
<img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
<img src="https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white" alt="MongoDB">

</div>

---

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
