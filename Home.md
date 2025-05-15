Welcome to the voting-app wiki!

ABOUT:
A simple distributed application running across multiple Docker containers that demonstrates a microservices architecture.

Overview
This application showcases a basic voting system where users can vote for one of two options. The architecture demonstrates how multiple services can work together using different technologies.

components
A front-end web app in [Python](https://github.com/kovendhan5/voting-app/blob/main/vote) which lets you vote between two options
A [Redis](https://hub.docker.com/_/redis/) queue which collects new votes
A [.NET](https://github.com/kovendhan5/voting-app/blob/main/worker) worker which consumes votes and stores them in…
A [Postgres](https://hub.docker.com/_/postgres/) database backed by a Docker volume
A [Node.js](https://github.com/kovendhan5/voting-app/blob/main/result) web app which shows the results of the voting in real time