Technical Overview
This document provides a technical overview of the mCORE application, including its file structure and the role of each technology.

File Structure
The project is organized into a clear and logical structure:

index.html: The single-page entry point for the application.

css/style.css: Contains all the custom styles, including responsive design and theming.

js/app.js: The core of the application. This file handles routing, dynamic content generation, event handling, and all other client-side logic.

data/: This directory holds all the application's data in JSON format, making it easy to update and maintain.

events.json: Contains data for holidays, seasons, and other calendar events.

acronyms.json: The list of USPS acronyms.

resources.json: The list of external resource links.

user-control.json: The default settings for the calendar event filters.

service-worker.js: Implements the caching strategy for offline functionality.

manifest.json: The web app manifest that enables PWA features.

Core Technologies
HTML5, CSS3, JavaScript (ES6+): The application is built with modern web standards, without relying on any external frameworks or libraries.

JSON: Used as a simple and lightweight format for storing all application data.

Service Worker: The service worker uses a cache-first strategy to ensure the application is always available offline and loads quickly.