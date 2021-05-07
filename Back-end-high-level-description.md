# Backend Design
The backend of the tool is an Express server running on NodeJS. The server handles requests via Restful API endpoints, which intake data such as JSON or a resume file, and return the data requested, such as skill lists or resume output. This backend is hosted in an AWS EC2 instance, connecting to the AWS Amplify front-end via the API. 

When parsing resumes, the server spawns a process containing a Python 3.9 script. The script returns a JSON object of all of the skills parsed from the resume. 

The server code is stored at /src/server/server.js
The resume parser can be found under src/server/utils/parser

A list of API endpoints and their expected input/output can be found on the Back End technical description page.