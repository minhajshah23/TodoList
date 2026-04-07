# iTask - Todo Manager

A clean and minimal todo app built with React and Tailwind CSS. Todos persist across sessions using localStorage.

## Features

- Add, edit, and delete todos
- Mark todos as complete with a strikethrough
- Toggle visibility of finished todos
- Data saved to localStorage — survives page refresh
- Responsive design with Tailwind CSS

## Tech Stack

- [React](https://react.dev/) + [Vite](https://vitejs.dev/)
- [Tailwind CSS](https://tailwindcss.com/)
- [react-icons](https://react-icons.github.io/react-icons/)
- [uuid](https://www.npmjs.com/package/uuid)

## Getting Started

### Prerequisites

- Node.js (v18 or higher)
- npm

### Installation

```bash
# Clone the repository
git clone https://github.com/your-minhajshah23/TodoList.git

# Navigate into the project
cd TodoList

# Install dependencies
npm install

# Start the development server
npm run dev
```

Then open [http://localhost:5173](http://localhost:5173) in your browser.

## Usage

1. Type a todo (minimum 4 characters) and click **Save**
2. Click the **checkbox** to mark a todo as finished
3. Click the **edit icon** to modify a todo
4. Click the **delete icon** to remove a todo
5. Toggle **Show Finished** to hide or show completed todos

## Project Structure

```
TodoList/
├── public/
├── src/
│   ├── components/
│   │   └── Navbar.jsx
│   ├── App.jsx
│   └── main.jsx
├── index.html
├── package.json
└── README.md
```

