# Student Registry

A student records app with a NestJS and MySQL API and a Next.js front end, for adding, viewing, editing and deleting students.

## What it does

- Stores each student's first name, last name, email, age, registration number, course and course grade. Email and registration number must be unique.
- **Add Student:** a form that creates a record.
- **View Students:** a table of all records.
- **Edit Student:** load a student by registration number, change the fields and save.
- **Delete Student:** delete a student by registration number.
- Light and dark mode on the home page.

### API

The backend runs on port 3000 (or `PORT`) and allows requests from any origin.

| Method | Path | Does |
|---|---|---|
| `GET` | `/students` | List all students |
| `GET` | `/students?registrationNumber=...` | Find students by registration number |
| `GET` | `/students/:id` | Get one student |
| `POST` | `/students` | Create a student (JSON body) |
| `PUT` | `/students/:id` | Update a student |
| `DELETE` | `/students/:id` | Delete a student |

## Data

No data is included. Records are stored in a local MySQL database called `student_db`.

## How to run

You need Node.js and a MySQL server on `localhost:3306`. The backend connects as user `root` with an empty password (set in `src/app.module.ts`; change it there if your setup differs).

### 1. Create the database

```sql
CREATE DATABASE student_db;
```

The `student` table is created automatically when the backend starts (TypeORM `synchronize: true`, which is meant for development only).

### 2. Start the backend (repo root)

```bash
npm install
npm run start:dev
```

The API is now at http://localhost:3000.

### 3. Start the front end (second terminal)

```bash
cd student-registry-frontend
npm install
npm run dev -- -p 3001
```

Open http://localhost:3001. The front end calls the API at `http://localhost:3000`, so the backend must be running.

### Tests

```bash
npm test           # unit test
npm run test:e2e   # end-to-end test (needs the MySQL database)
```

Both are the default NestJS starter tests: they only check that `GET /` returns "Hello World!". The student API has no tests yet.

## Project structure

```
src/                         NestJS backend
src/student/                 student entity, service and controller
test/                        end-to-end test
student-registry-frontend/   Next.js front end
  app/page.js                home page
  pages/                     add, view, edit and delete pages
```

## Author

[George Sichinga](https://georgesichinga.github.io)
