# Designr

**Designr** is a modern, intuitive design tool inspired by Canva. It allows users to create, edit, and share beautiful graphics directly in the browser. Built on top of the canvaspro-ai repository, Designr leverages Next.js, TypeScript, Tailwind CSS, and Fabric.js to deliver a seamless and engaging design experience.

## Overview

Designr is a web-based application that provides a powerful design editor with drag-and-drop functionality, enabling users to easily add, modify, and style design elements like shapes, text, and images. Whether you're a professional designer or a hobbyist, Designr offers a streamlined interface to bring your creative visions to life.

## Features

- **Interactive Canvas Editor**: Utilize Fabric.js for a responsive canvas that supports dynamic editing.
- **Modern & Attractive UI**: Enjoy a clean, user-friendly interface built with Tailwind CSS.
- **Flexible Design Tools**: Add, edit, and style text, shapes, images, and more.
- **Export & Save**: Easily export your designs or save them for future editing.
- **Modular Codebase**: A well-organized project structure for scalability and maintainability.
- **Authentication (Optional)**: Leverage built-in authentication modules to secure user sessions and design data.

## Project Structure

```plaintext
designr/
├── .vscode/                 # VSCode configuration files
├── drizzle/                 # Database configurations/migrations (using Drizzle ORM)
├── public/                  # Static assets like images, fonts, etc.
├── src/
│   ├── app/                 # Application pages and routes (Next.js App Router)
│   ├── components/          # Reusable UI components (e.g., DesignCanvas)
│   ├── db/                 # Database connection and models
│   ├── features/            # Domain-specific modules and business logic
│   ├── hooks/               # Custom React hooks
│   ├── lib/                 # Utility functions and libraries
│   ├── auth.config.ts       # Authentication configuration settings
│   ├── auth.ts              # Authentication logic and helper functions
│   └── middleware.ts        # Application middleware (e.g., request interception)
├── .env.example             # Example environment variables file
├── package.json             # Project dependencies and scripts
└── README.md                # Project documentation