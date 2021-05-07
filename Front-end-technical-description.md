The front end of this tool is built in React using Create React App, and the code is stored under resume-org/src/client. The readme there details instructions on getting it running locally for development. The tool is fairly standard React using the MERN stack, and communicates with the back-end via JSON objects. The front end is hosted in AWS Amplify.


The names of components under /src/components directly correspond with their pages on the front end. Admin is /admin, the administration page, Database is /database for searches, etc. Styles, theming, and reused front end objects can be found in the /styles and /shared folders within /components. 

When a user logs in, the app stores their UserID in their cookies, and updates their permissions. Application views are controlled by these permissions, and the three different tiers of access will see different pages as documented in the Access Levels wiki page