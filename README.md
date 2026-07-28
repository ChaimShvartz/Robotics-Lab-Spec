# Robotics-Lab-Spec

## About The Project
The project creates a server that manages information systems for a robotics lab, including student and lab session management.\
The application is written in JavaScript and utilizes an Express server along with databases for data storage.\
- Session data is stored in Supabase, as the sessions follow a fixed schema.\
- Student data is stored in MongoDB, as the records are dynamic and need to include all associated session IDs.\

## File Structure

## Endpoints List
| Method | Path | Description | Functions In Use | Status |
| --- | --- | --- | --- | --- |
| POST | '/users' | create user | | In the planning stage
| GET | '/users/:userId' | get user by ID | | In the planning stage
| POST | '/sessions/:sessionId/register' | Registers a student for a session | | In the planning stage
| GET | '/sessions/:sessionId' | get session by ID | | In the planning stage

## Run Instructions

## tests
