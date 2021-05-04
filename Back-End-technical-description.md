This page documents the API endpoints within /src/server/server.js. 
The endpoints documented are in the same order as they occur within the server file.

`/api/resume-upload` POST endpoint
Input: Post request containing a resume file a user ID for the requesting user.
Output: JSON object from "parseResume" function, and database updates
Info: This endpoint receives a resume when it is uploaded by an employee. It searches the database for the user, and parses their resume. If they had an old resume uploaded, that is deleted from the db. Finally, it updates the database entry for that user and returns JSON.


`/api/resume-search` POST endpoint
Input: Post request containing a search string and a user ID for the requesting user.
Output: JSON object from "resumeSearch" function
Info: This endpoint receives a search request from the manager's search page and validates authorization. Next, it searches the database based on the query input. Finally, it returns a JSON object of all of the employees found that match the query.


`/api/resume-report`:  POST endpoint
Input: Post request containing a search string and a user ID for the requesting user.
Output: JSON object from "generateReport" function
Info: This endpoint receives a request (same format as Search requests) from the reports page, and validates authorization. Next, it searches the database based on the query input. Finally, it returns a JSON object of statistics on the overall database, such as total number of employees that match the query. 


`/api/resume-download`:  GET request
Input: Get request containing a resume ID and a user ID for the requesting user.
Output: File download of resume file 
This endpoint receives a request from the "download resume" button. The database is queried, and the resume is returned to the front-end, and a download is offered to the user. 
