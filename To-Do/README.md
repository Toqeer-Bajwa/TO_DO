# To-Do App (React + Vite)

A clean and interactive To-Do application built with React and Vite, featuring CRUD operations and browser local storage persistence.

## Overview

This project helps users manage daily tasks with a simple UI and immediate feedback.

Main capabilities:

- Add new tasks
- Edit existing tasks
- Mark tasks as completed or pending
- Delete tasks
- Persist tasks in browser local storage so data remains after refresh

## Tech Stack

- React 19
- Vite 8
- Tailwind CSS 4
- ESLint 9

## Project Structure

```text
To-Do/
	public/
	src/
		assets/
		components/
			TodoForm.jsx        # Add new todos
			TodoItem.jsx        # Display, edit, toggle, and delete a todo
			index.js
		contexts/
			ToDoContext.js      # Context, provider, and custom hook
			index.js
		App.jsx               # Core app logic + local storage sync
		App.css
		index.css
		main.jsx
	eslint.config.js
	index.html
	package.json
	vite.config.js
```

## How It Works

### State Management

The app stores todos in React state in App.jsx.

Each todo object uses this shape:

```js
{
	id: number,
	todo: string,
	completed: boolean
}
```

The Todo Context provides actions to child components:

- addTodo(todo)
- updateTodo(id, todo)
- deleteTodo(id)
- toggleComplete(id)

### Local Storage Persistence

Persistence is implemented in App.jsx using two parts:

1. Lazy initial state
	 - On first render, todos are loaded from local storage using useState(() => ...).
	 - Stored data is validated with Array.isArray before use.

2. Save on change
	 - A useEffect with [todos] dependency writes the latest todos to local storage whenever state changes.

Storage key:

- todos

## Setup and Run

### Prerequisites

- Node.js 18+ (recommended)
- npm (comes with Node.js)

### Install Dependencies

```bash
npm install
```

### Start Development Server

```bash
npm run dev
```

Then open the local URL shown in terminal (usually http://localhost:5173).

### Build for Production

```bash
npm run build
```

### Preview Production Build

```bash
npm run preview
```

### Lint the Project

```bash
npm run lint
```

## Available Scripts

- npm run dev: Starts Vite dev server with HMR
- npm run build: Creates production build
- npm run preview: Serves production build locally
- npm run lint: Runs ESLint checks

## UI Behavior

- New todos are inserted at the top of the list.
- Completed todos are visually differentiated.
- Completed todos are read-only and cannot be edited.
- Edit button toggles input mode and saves updated text.

## Known Notes

- Data is stored in browser local storage, so it is device and browser specific.
- Clearing browser storage or using private mode may remove saved todos.
- id values are generated with Date.now(); creating many todos in the same millisecond could theoretically collide.

## Troubleshooting

### Todos disappear after refresh

Checklist:

- Ensure local storage is enabled in the browser.
- Open DevTools -> Application -> Local Storage and verify key todos exists.
- Confirm stored value is valid JSON array.
- If value is corrupted, clear the todos key and reload.

### Changes are not saved

Checklist:

- Verify there are no runtime errors in browser console.
- Confirm the useEffect that writes local storage runs on todos changes.
- Confirm delete/update operations return updated arrays correctly.

## Future Improvements

- Add filters (All, Active, Completed)
- Add due dates and priority labels
- Add drag-and-drop reordering
- Add unit tests for reducers/actions
- Add optional cloud sync and authentication

## License

This project is currently unlicensed. Add a LICENSE file if you plan to distribute it.
