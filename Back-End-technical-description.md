This page documents the API endpoints within /src/server/server.js. 

All API endpoints are sub-items of the /api endpoint of the web application.

Line 50: POST endpoint
`/api/resume-upload`
This endpoint receives a resume when it is uploaded by an employee. It searches the database for the user, and parses their resume. If they had an old resume uploaded, that is deleted from the db. Finally, it updates the database entry for that user and returns JSON.
Input: Post request containing a resume file
Output: JSON object from "parseResume" function, and database updates

Line 137: POST endpoint
`/api/resume-search`
This endpoint receives a search request from the manager's search page and validates authorization. Next, it searches the database based on the query input. Finally, it returns a JSON object of all of the employees found that match the query.
Input: Post request containing a search string and the userID of user who searched.
Output: JSON object from resumeSearch function, 