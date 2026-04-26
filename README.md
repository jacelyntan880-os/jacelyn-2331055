# Weather Lab App

Weather Lab App is a Flutter-based mobile application that displays weather information using a public API.

## Features
- Search weather by city
- Offline caching using shared_preferences
- Error handling
- Loading indicator
- Filter feature

## Architecture
This app uses modular architecture:
- models: data structure
- services: API calls
- providers: state management (Provider)
- views: UI screens
- widgets: reusable components

## State Management
Provider is used because it is simple, lightweight, and efficient for small-medium applications.

## Offline Mode
Data is stored locally and will be displayed when there is no internet connection.
