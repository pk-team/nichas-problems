# GEMINI.md

## Project Overview

This project is a web-based math practice game. It allows users to practice multiplication and addition problems. The application is self-contained in a single `index.html` file, which includes all the necessary HTML, CSS, and JavaScript.

The application has three main views:
*   **Setup View:** Where the user can select the operation (multiplication or addition), the specific category (e.g., "Times Tables: 2s", "Single Digit"), and the timer options.
*   **Game View:** Displays the math problems, tracks the score and time, and provides feedback on the user's answers.
*   **History View:** Shows a history of past games, including the date, category, time taken, and percentage of correct answers.

The application uses `sessionStorage` to save the current game state, allowing the user to refresh the page without losing their progress. Game history is saved to `localStorage`.

## Building and Running

This is a simple HTML/CSS/JS project with no build process.

To run the application, simply open the `index.html` file in a web browser.

## Development Conventions

*   The project is written in vanilla JavaScript, with no external frameworks or libraries.
*   The code is organized into "views" that are displayed or hidden based on the application state.
*   The application state is managed through a `gameState` object.

## Design System

A design system has been created to guide the visual style of the application. It can be found in the `design-system.md` file.
