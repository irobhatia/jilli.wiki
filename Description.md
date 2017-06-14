# Description

Jilli is a web app that collects different communication channels into a project structure. Main idea is 1) group all data under one structure. 2) Summarize the data when user needs it. We are thinking this application as one page, mobile first webapp.

## Backend

Backend is implemented as REST API using django-rest-framework.

### Authentication.

If user is not authenticated, fronend should send a request to session endpoint to get a session token. After that, frontend should add that token as a header to every api call.

### Project endpoint.

Project endpoint will be used to create, update and archive projects.

### Email endpoint.

Email endpoint will be list user’s emails or assign an email into a project. It will be possible to filter emails by project.

### Event endpoint. (calendar events)

Event endpoint will be used to list user’s events or assign the events into a project. It will be possible to filter events by project.

### Task endpoint.

List tasks, update tasks (including mark as complete.) assign tasks into projects. Task detail endpoint should also return comments on that task.

### Comment endpoint.

Return comment on a task.

### Note endpoint.

Returns user’s notes. Notes will have multiple endpoints.each entity notes attach to will have its own endpoint. Note can be attached to an email, project or event. Note might not attach to anything.

### User endpoint.

User endpoint will be used to change user’s settings. (email name etc.)

### IntegrationURLs endpoint.

In order to do external services integrations, frontend will redirect page to urls given by this endpoint. Server will do the integration and redirect page back to front end.

### Integration enpoint.

Returns list of integrations user has.


