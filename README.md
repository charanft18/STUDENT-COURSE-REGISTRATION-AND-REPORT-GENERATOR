# Student Course Registration and Report Generator

A web application project exploring student course registration and administrative course management, with a reporting workflow.

## Overview

The repository contains a React-based interface and an Express/Mongoose backend. The application code includes routes and screens for account creation, login, dashboards, course management, registration, and reports.

## Tech stack

- React
- JavaScript
- Node.js
- Express
- MongoDB
- Mongoose

## Main workflows in the source

- User login and account creation screens
- Student dashboard
- Course listing and registration screens
- Admin and course-management screens
- Report screen
- Express API endpoints for adding and retrieving courses

## Getting started

This repository is a student project and may need dependency and folder-structure cleanup before a fresh setup works end-to-end.

1. Install a current Node.js LTS release.
2. Install the frontend and backend dependencies after checking the project structure.
3. Start MongoDB locally and configure the connection string outside source code.
4. Start the backend and frontend using their respective development commands.

## Configuration and security

- Keep database credentials in environment variables.
- Do not commit `.env` files, access tokens, or passwords.
- Configure CORS for the intended frontend origin before deployment.
- Add request validation and authorization checks before using this project with real student data.

## Engineering improvements

- Add complete setup scripts and dependency manifests.
- Align the source folders with the import paths used by the React application.
- Add authentication and role-based authorization tests.
- Add API validation, error handling, and integration tests.
- Include screenshots and a verified end-to-end demo.

## Author

**Anju Charan** · [@charanft18](https://github.com/charanft18)