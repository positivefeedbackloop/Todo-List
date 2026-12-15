# Todo List

A small to-do list web app built with React and Vite. Tasks are saved in the browser, so they are still there after a refresh.

## Features

- Add a new task with the form at the top
- Check a task to mark it complete, uncheck it to reopen it
- Delete a task with the Delete button
- Tasks persist between visits using the browser's localStorage

## Built with

- React 18 (components and hooks: `useState`, `useEffect`)
- Vite
- JavaScript, HTML, and CSS

## What I practiced

- Splitting a UI into components (`NewTodoForm`, `TodoList`, `TodoItem`)
- Managing state with immutable updates (add, toggle, delete)
- Syncing state to localStorage with `useEffect`

## Run it locally

```bash
npm install
npm run dev
```

Then open the local address that Vite prints in the terminal.
