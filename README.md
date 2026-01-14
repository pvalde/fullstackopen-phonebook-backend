# Phonebook Backend

Backend for the Phonebook application built as part of the
[Full Stack Open](https://fullstackopen.com/) course by the University of
Helsinki.

This backend provides a RESTful API for managing contacts.

## Live application

- **Frontend:** [Phonebook App](https://www.pvalde.dev/phonebook)

- **Backend API:**[Phonebook API](https://www.pvalde.dev/phonebook/api)

## API endpoints
The following endpoints are available:

- GET /api/persons
- GET /api/persons/:id
- POST /api/persons
- PUT /api/persons/:id
- DELETE /api/persons/:id
<!-- - GET /api/info -->

## Tech stack

- Node.js
- Express
- MongoDB
- Mongoose
- dotenv
- Morgan

## Deployment
- PM2 for Node.js process management
- Nginx as a reverse proxy
- Hosted on a virtual private server
- GitHub Actions for deployment automation.

## Environment variables
```
MONGODB_URI=<YOUR_MONGODB_URI>
PORT=<PORT_NUMBER>
```

## Running the project locally
```
npm install
npm start
```

## Frontend

The frontend is built using React and compiled into production build.

<!-- Frontend repository: -->
<!-- 👉 https://github.com/
<YOUR_GITHUB_USERNAME>/<FRONTEND_REPO_NAME> -->

## License

MIT
