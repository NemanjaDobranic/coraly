# Coraly

A workspace and process management app built with **React, TypeScript and Material UI**. Teams create a workspace, define processes inside it and assign members to each process.

The backend is simulated with JSON Server.

## Features

### Authentication

Login, sign up that also creates a workspace, and password reset.

![Login page](./coraly/public/screenshots/login.png)

![Sign up page](./coraly/public/screenshots/signup.png)

![Reset password page](./coraly/public/screenshots/reset_password.png)

### Processes

Each workspace holds a list of processes. A process is created from a dialog with a name and a color.

![Processes page](./coraly/public/screenshots/processes.png)

![Create process dialog](./coraly/public/screenshots/create_process.png)

### Members

Members of a process are shown in a data grid. They can be added and edited from a dialog or a sidebar form.

![Process members page](./coraly/public/screenshots/process_members.png)

![Member form dialog](./coraly/public/screenshots/member_form_dialog.png)

![Member form sidebar](./coraly/public/screenshots/member_form_sidebar.png)

## Tech stack

| Area | Tools |
|---|---|
| Frontend | React 18, TypeScript, React Router 6 |
| UI | Material UI 5, MUI X Data Grid, Emotion |
| State | Redux |
| Tests | Jest, React Testing Library |
| Mock backend | JSON Server with `json-server-auth` |

## Project structure

```
coraly/src/
├── pages/        Login, Signup, reset-password, board, NotFound
├── components/   shared UI components
├── layouts/      page layouts
├── redux/        store, actions and reducers
├── hooks/        custom hooks
├── config/       app configuration
├── server/       JSON Server database and config
└── __tests__/    unit tests
```

## Getting started

```bash
git clone https://github.com/NemanjaDobranic/coraly.git
cd coraly/coraly
npm install --force
```

`--force` is needed because some dependencies declare older peer versions.

Start the mock server:

```bash
npm run server
```

In a second terminal, start the app on `http://localhost:3000`:

```bash
npm start
```

Run the tests:

```bash
npm test
```

## License

This project is licensed under the [MIT License](https://opensource.org/license/mit/).
