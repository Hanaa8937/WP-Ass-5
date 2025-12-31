# React Product Dashboard – Assignment 5

## Overview

This project is a simple **Product Dashboard** built using **React** and **Vite**.  
It demonstrates key React concepts covered in the course, including:

- Component-based development
- Passing data using props
- State management
- Event handling
- Dynamic list rendering
- Component composition using `children`
- Writing clean and predictable React code

The application allows users to:

- Show or hide a list of products
- Enter their name in an input field
- See a live greeting message in the format: **Hello, {name}**

All product data used in this project is static and hard-coded.

---

## Project Structure

WP Ass 5
│
├── README.md
├── index.html
├── package.json
├── vite.config.js
└── src
├── App.jsx
├── main.jsx
└── components
├── Card.jsx
├── Product.jsx
└── ProductList.jsx


---

## Components

### 1. App.jsx

- Root component of the application
- Manages the following state:
  - `showProducts` (boolean): controls product list visibility
  - `name` (string): stores user input
- Renders:
  - Page title
  - Toggle button for products
  - Name input field
  - Dynamic greeting
  - `ProductList` component (conditionally)

---

### 2. ProductList.jsx

- Contains a static list of products:
```js
[
  { id: 1, title: "Laptop", price: 1200 },
  { id: 2, title: "Phone", price: 800 },
  { id: 3, title: "Tablet", price: 600 }
]
3. Product.jsx

Reusable component

Receives title and price via props

Wrapped inside the Card component

Stateless component (props only)

4. Card.jsx

Layout wrapper component

Accepts the children prop

Provides simple styling (padding, margin, border)

How to Run the Project

Open a terminal in the project folder:
cd C:\Users\ahmet\Downloads\WP Ass 5

Install dependencies:
npm install

Start the development server:
npm run dev

Open the URL shown in the terminal (for example):
http://localhost:5174/


Learning Outcomes & Challenges

Learned that Vite projects must be run using the development server

Improved understanding of React project structure

Practiced passing data through props

Implemented a controlled input component for user input




