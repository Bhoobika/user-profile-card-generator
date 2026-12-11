# User Profile Card Generator

A simple and responsive web application that allows users to create personalised profile cards by entering their name, short bio, skills and optional social links. Each generated profile gets its own shareable URL.

**Live Application:** https://user-profile-card-generator-qtrb.onrender.com

**GitHub Repository:** https://github.com/Bhoobika/user-profile-card-generator

**Built for:** Workora Full Stack Development – Task 2 (User Profile Card Generator)

## Application Screenshots

### Main Application
![Profile Card Generator Application](screenshots/application.png)

### Generated Profile Card
![Generated Profile Card](screenshots/generated-card.png)

## Features

- Live profile preview while entering details.
- Name, bio and skills validation.
- Automatic initials and card colour.
- Removes duplicate skills.
- Optional GitHub, LinkedIn and website links.
- Generates a unique shareable profile page.
- Displays recently created profiles.
- Safely handles user-entered HTML.
- Responsive layout for mobile and desktop screens.

## Technologies Used

- HTML
- CSS
- JavaScript
- Node.js
- Express.js
- JSON file storage

## Run Locally

1. Install Node.js 22 or newer.
2. Clone this repository.
3. Open the project folder in the terminal.
4. Install dependencies:

   `npm install`

5. Start the development server:

   `npm run dev`

6. Open `http://localhost:3000` in your browser.

## API Routes

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/profiles` | Get recent profiles |
| POST | `/api/profiles` | Create a new profile |
| GET | `/p/:slug` | View a generated profile card |

## Testing

- Automated API checks: **15/15 passed**.
- Manual browser tests: **10/10 passed**.
- Tested form validation, duplicate skill removal, profile generation, HTML escaping, copied profile links, invalid profile URLs and mobile responsiveness.

## What I Learned

Through this project, I learned how to connect a frontend form with backend API routes using JavaScript, Node.js and Express. I also gained practical experience in form validation, handling JSON data, creating shareable profile pages, basic web security, GitHub and deployment using Render. This project helped me understand how different parts of a full-stack web application work together.