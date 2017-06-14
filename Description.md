* Description
  Jilli is a web app that collects different communication channels into a project structure. Main idea is 1) group all data under one structure. 2) Summarize the data when user needs it. We are thinking this application as one page, mobile first webapp.

* Backend
  Backend is implemented as REST API using django-rest-framework.

** Authentication.
   If user is not authenticated, fronend should send a request to session endpoint to get a session token. After that, frontend should add that token as a header to every api call.
** Project endpoint.
   Project endpoint will be used to create, update and archive projects.
** Email endpoint.
   Email endpoint will be list user's emails or assign an email into a project. It will be possible to filter emails by project.
** Event endpoint. (calendar events)
   Event endpoint will be used to list user's events or assign the events into a project. It will be possible to filter events by project.
** Task endpoint.
   List tasks, update tasks (including mark as complete.) assign tasks into projects. Task detail endpoint should also return comments on that task.
** Comment endpoint.
   Return comment on a task.
** Note endpoint.
   Returns user's notes. Notes will have multiple endpoints.each entity notes attach to will have its own endpoint. Note can be attached to an email, project or event. Note might not attach to anything.
** User endpoint.
   User endpoint will be used to change user's settings. (email name etc.)
** IntegrationURLs endpoint.
   In order to do external services integrations, frontend will redirect page to urls given by this endpoint. Server will do the integration and redirect page back to front end.
** Integration enpoint.
   Returns list of integrations user has.

* Frontend
** Login page
   If user is not logged in, we should direct user to login page. Frontend should use session endpoint to login.
** Project list page (Stream page)
   This page should request list of projects from project endpoint and show them on the page.
** Task list page:
   Shows all the tasks that is assign to current user (or created by current user). Tasks might be created by other users and assign to current user. There should be an easy way to mark a task complete from that page.
** Note list page:
   List of notes current user is created. We probably also show if that note is assign to any entitiy.
** Email list page:
   Not sure where this page is going to be located but there should be a page to see user's emails.
** Calendar page:
   Shows user's events on a calendar. Events can be requested from events list api.
** Project detail page.
   When user click on the project, frontend should open project detail page. this page should show summary of the project in the first section. There should be other sections for notes, tasks, events, emails assigned to that specific project. There should be functionality to archive the project so it would not show up on main screen. On project detail page frontend should request information from project, email, task, event endpoints. When we click on a task, event, email or note frontend should go to detail page for that specific object.
** Email detail page:
   When we click on an email, we should open email detail page. this page should show email title , from, to and body of the email. List of notes on that email should be listed. There should be a way to assign or change the project of the email from that page. Email data should be requested from email detail api.
** Event detail page:
   Shows time, attandee, description etc information about calendar event. We might change this view little bit to show project data. Should also show notes for the event. Event data can be retreived from event detail api. there might be special event note api to create and query notes on that event.
** Task detail page:
   Shows specific details about the task and its comments. It will be possible to update task information. start date, deadline, assignee etc.
** Settings page:
   There should be a page for user's settings to change user's information and integration settings. This page should use user detail and integration api endpoints to get and update the data.
** Signup page:
   Page that user's sign up to the service.

* Current infrastructure
** Applications and models
*** Accounts
    Account applicatin has User model
*** Core
    Core application has project model and utilities.
*** Backends
    Backend application has event (calendar event) model and google authentication related utilities. This application also has celery tasks to download events from google calendar.
*** Tasks
    Task application has Task and Comment model.
*** Notes
    Notes application has Note model.
*** Emails
    Emails application has Message model (represents email) and task that downloads emails from s3.

** General structure info
    - Currently root model of model tree is user. User has list of projects. Under projects we have tasks emails and calendar events. This 2 level tree structure is basic representation of whole project.
    - As an implementation detail, we have another model called UserSocialAuth (implemented in social-django app) That model represents social integraitons and has one to many relationship with user. So a user can have multiple integrations. For our case we can have multiple integrations.
    - Email, Task and Event has a foreignkey to user object that will be used to group those entities under a project.
    - Note has a generic foreignkey and can be attached to different models like emails, projects, Events, tasks etc.
    - There are 2 asyncronous tasks that is configured to run every 10 minutes. Configuration is in settings file.

** Email flow
   Jilli uses amazon SES service to get emails. Emails are received with following way:
   - User send a email to their email address.
   - Amazon SES gets the email and writes it to S3. (To achive this, two things needs to happen. First a domain needs to register SES as its email backend. Second, SES needs to have a rule configuration for that domain. For instance I used a ruleset that listens for .talkybee.com and talkybee.com as recipient (First one has an extra dot at the begining.) At this point we should have Emails on S3.
   - A celery worker needs to run jilli.emails.tasks.fetch_emails function. That function downloads the email parses it and saves the email to Message data model.

** Calendar flow
   - In order to get user's emails, user needs to create an integration which can be done from link in the profile.
   - After integration is complete, a celery worker needs to run jilli.backends.tasks.update_sources function. This function will download all calendar event for next month.

