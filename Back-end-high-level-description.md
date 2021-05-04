# Backend Design
The backend of the tool is an Express server running on NodeJS. The server handles requests via Restful API endpoints, which intake data such as JSON or a resume, and return the data requested, such as skill lists or resume output.  When parsing resumes, the server calls a Python 3.9 script, which is hosted in AWS. The script returns a JSON object of all of the skills parsed from the resume. 

The server code is stored at /src/server/server.js

A list of API endpoints and their expected input/output can be found on the Back End technical description page.