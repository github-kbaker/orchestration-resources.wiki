Welcome to the orchestration-resources wiki!

Retrospective Tool
About
A simple web-based Team Retrospective co-ordination tool.

This app is built as a Node/Express server, with socket.io providing real-time communication between the server and connected clients.

Homepage
https://alphaeadevelopment.github.io/retro-tool/

User Guide
https://alphaeadevelopment.github.io/retro-tool/UserGuide.html

Hosted service
https://retro-tool.herokuapp.com

IMPORTANT: No assurances are made in respect of either the resilience or the security of data submitted to the hosted service. Although the hosted service does persist session data in a mongo database, it will periodically sweep and purge any sessions that have no connected users. This is to ensure that the size of the datastore remains within free usage limits.

Running locally
Prerequisites
You will need to have nodejs installed.

git clone https://github.com/alphaeadevelopment/retro-tool.git
cd retro-tool
npm install
npm start
Note about persistence
Session data can be held in-memory or in mongodb.

To use mongo db, start the server as follows:

DAO=mongo MONGODB_URL=<mongodb_url> DATABASE_NAME=<database_name> npm start
