# Taski frontend

React interface for the Taski task-planning application. Includes task display, tabs, and a task-editing modal.

## Stack

React, Axios, Bootstrap, Reactstrap, Create React App.

## Run locally

Start the companion Django backend in the repository's backend directory on port 8000. The frontend's development proxy points to http://127.0.0.1:8000.

From frontend/:

    npm ci
    npm start

Open http://localhost:3000.

## Verification

    npm test -- --watchAll=false
    npm run build

The upstream project structure, application code, and existing workflow are unchanged. This documentation update does not assert a new successful application build or deployment.
