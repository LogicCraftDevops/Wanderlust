# Wanderlust – Full-Stack Travel Listing Platform

Wanderlust is a full-stack web application inspired by travel accommodation platforms. It allows users to explore travel destinations, browse accommodation listings, and manage their own property listings through an interactive web interface.

## Features

- **Explore Listings:** Browse available travel and accommodation listings.
- **Create Listings:** Add new property listings with relevant details.
- **Manage Listings:** Edit and delete existing listings.
- **User Authentication:** Register and log in securely.
- **Authorization:** Restrict certain actions to authorized users.
- **Category Navigation:** Browse listings based on categories.
- **Search Functionality:** Find relevant listings.
- **Image Uploads:** Upload and manage listing images using Cloudinary.
- **Location Integration:** Display listing locations using Mapbox.
- **Reviews and Ratings:** Allow users to share feedback on listings.

## Tech Stack

- **Frontend : HTML, CSS, JavaScript, EJS, Bootstrap**
- **Backend : Node.js, Express.js**
- **Database : MongoDB, Mongoose**
- **Authentication : Passport.js, Express Session**
- **Image Storage : Cloudinary**
- **Maps & Location : Mapbox**
- **Version Control : Git, GitHub**

## Project Structure

```text
Wanderlust/
│
├── controllers/
├── init/
├── models/
├── public/
├── routes/
├── utils/
├── views/
│
├── .gitignore
├── app.js
├── cloudConfig.js
├── middleware.js
├── package.json
├── package-lock.json
└── schema.js
```

## Installation and Setup

**1. Clone the repository**

```bash
git clone https://github.com/LogicCraftDevops/Wanderlust.git
```

**2. Navigate to the project directory**

```bash
cd Wanderlust
```

**3. Install dependencies**

```bash
npm install
```

**4. Configure environment variables**

Create a `.env` file in the root directory and configure the required credentials and connection strings.

Required configuration may include:
- MongoDB connection URL
- Mapbox access token
- Cloudinary credentials
- Session secret

Never commit your `.env` file or expose private credentials.

**5. Start the application**

```bash
node app.js
```

Open the local URL displayed by your application in your browser.

## Learning Outcomes

Through this project, I gained practical experience in:

- Building full-stack web applications.
- Developing backend functionality using Node.js and Express.js.
- Performing CRUD operations with MongoDB.
- Implementing authentication and authorization.
- Working with EJS templates and dynamic rendering.
- Integrating third-party services such as Cloudinary and Mapbox.
- Organizing and managing a project using Git and GitHub.
