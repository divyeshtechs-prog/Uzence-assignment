This project is a React + TypeScript component library that provides reusable, customizable, and tested UI components. Currently, it includes:

✅ DataTable – a responsive, sortable, filterable table

✅ InputField – a flexible text input with variants, error handling, and password toggle

It also has Storybook integration for interactive documentation and Jest + React Testing Library for testing.

🚀 Features
📊 DataTable

Customizable columns with sorting

Supports filtering & search

Fully typed with TypeScript

✏️ InputField

Variants: outlined, filled, ghost

Sizes: sm, md, lg

Error handling + helper text

Password toggle support

Fully accessible with labels & placeholders

🛠️ Tech Stack

React + TypeScript

TailwindCSS for styling

Storybook for component playground

Jest + React Testing Library for unit tests

Classnames for conditional styling

📂 Project Structure
src/
  components/
    DataTable/
      DataTable.tsx
      DataTable.types.ts
      DataTable.test.tsx
      DataTable.stories.tsx
    InputField/
      InputField.tsx
      InputField.types.ts
      InputField.test.tsx
      InputField.stories.tsx
  App.tsx
  main.tsx
.storybook/
README.md

⚡ Getting Started
1️⃣ Clone the repo
git clone https://github.com/your-username/component-library.git
cd component-library

2️⃣ Install dependencies
npm install

3️⃣ Run locally
npm run start


This will start the React dev server at http://localhost:3000
.

4️⃣ Run Storybook
npm run storybook


This opens the interactive Storybook UI at http://localhost:6006
.

5️⃣ Run tests
npm run test


✅ Testing

Unit tests are written with Jest + React Testing Library.

Example:

npm run test
