Student Activity Management System
User Story Backlog
Subject: CS-351-VSC-P – Agile Process
Assignment: Assignment 2 – User Stories and Acceptance Criteria
Set: A
1. Stakeholders
- Student: Registers on the system, views events, and registers for activities.
- Admin: Creates and manages events and approves participation requests.
- Faculty Coordinator: Monitors student participation and reviews reports.
- System Tester: Tests system features and verifies acceptance criteria.
- Management: Reviews participation information and event reports.
2. User Story Backlog
US-1: Student Registration
User story: As a student, I want to register on the system so that I can participate in activities.
Priority: High

Acceptance criteria (Given–When–Then):
- Given the student is on the registration page, when valid required details are entered and submitted, then the system creates a student account and displays confirmation.
- Given the student enters incomplete or invalid details, when the form is submitted, then the system displays validation messages and does not create the account.
US-2: Student Login
User story: As a student, I want to log in securely so that my account and personal data remain protected.
Priority: High

Acceptance criteria (Given–When–Then):
- Given the student has a registered account, when correct login credentials are entered, then the system logs the student in and opens the dashboard.
- Given incorrect credentials are entered, when the student attempts to log in, then the system displays an error message and does not grant access.
US-3: View Upcoming Events
User story: As a student, I want to view upcoming cultural and sports events so that I can choose events of interest.
Priority: High

Acceptance criteria (Given–When–Then):
- Given the student is logged in, when the events page is opened, then the system displays available upcoming events with their basic details.
- Given no upcoming events are available, when the student opens the events page, then the system displays a message that no upcoming events are available.
US-4: Register for an Event
User story: As a student, I want to register for an event so that my participation is recorded.
Priority: High

Acceptance criteria (Given–When–Then):
- Given the student is logged in and registration is open, when the student selects an event and submits the registration, then the system records the request and displays confirmation.
- Given the student has already registered for the same event, when the student tries to register again, then the system prevents duplicate registration and displays an appropriate message.
US-5: Add a New Event
User story: As an admin, I want to add new cultural and sports events so that students can view and participate in them.
Priority: High

Acceptance criteria (Given–When–Then):
- Given the admin is logged in, when valid event details are submitted, then the system saves the event and makes it available in the event list.
- Given required event details are missing or invalid, when the admin submits the form, then the system displays validation messages and does not save the event.
US-6: Approve Student Participation
User story: As an admin, I want to approve or reject student participation requests so that event registrations can be properly managed.
Priority: Medium

Acceptance criteria (Given–When–Then):
- Given a student has submitted an event registration request, when the admin approves it, then the system updates the request status to Approved.
- Given a student has submitted an event registration request, when the admin rejects it, then the system updates the request status to Rejected.
US-7: View Participation Reports
User story: As a faculty coordinator, I want to view student participation reports so that I can monitor involvement in college activities.
Priority: Medium
