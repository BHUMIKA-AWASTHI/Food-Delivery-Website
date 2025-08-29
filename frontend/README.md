# Food Delivery App

A modern, responsive food delivery web application built with React and Vite. This app allows users to browse various food categories, add items to their cart, and place orders seamlessly. It features a clean UI with components for navigation, food display, cart management, and user login.

## Features

- Browse food items by categories such as Salad, Rolls, Deserts, Sandwich, Cake, Pasta, Noodles, and more.
- Add and remove items from the shopping cart with real-time cart total calculation.
- Place orders through a dedicated order page.
- User login popup for authentication (UI only).
- Responsive design with intuitive navigation and footer.
- State management using React Context API.

## Technology Stack

- React 19
- Vite (build tool and development server)
- React Router DOM for client-side routing
- ESLint for code linting and quality
- CSS Modules and standard CSS for styling

## Installation

1. Clone the repository:
   ```bash
   git clone <repository-url>
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

## Usage

Start the development server:

```bash
npm run dev
```

Open your browser and navigate to `http://localhost:5173` (or the URL shown in the terminal) to view the app.

## Project Structure

- `src/components/` - Reusable UI components such as Navbar, Footer, FoodItem, FoodDisplay, LoginPopup, AppDownload, etc.
- `src/pages/` - Page components including Home, Cart, and PlaceOrder.
- `src/context/` - React Context for global state management (StoreContext).
- `src/assets/` - Images, icons, and static assets used throughout the app.
- `src/App.jsx` - Main app component with routing setup.
- `src/main.jsx` - Entry point for React rendering.
- `public/` - Static files served directly.

## Available Scripts

- `npm run dev` - Start the development server with hot module replacement.
- `npm run build` - Build the app for production.
- `npm run preview` - Preview the production build locally.
- `npm run lint` - Run ESLint to check code quality.

## Assets

The app uses a variety of food images, icons, and logos located in the `src/assets` folder to enhance the UI experience.

## Contributing

Contributions are welcome! Please fork the repository and submit a pull request for any improvements or bug fixes.

## License

This project is open source and available under the MIT License.
