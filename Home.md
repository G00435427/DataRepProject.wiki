Data Rep project User Guide
## 1. Introduction

GameVault is a personal gaming library where you can manage your backlog of games, The main purposes of this website is to log your games, organise them and track your progress.

The application was developed using the MERN stack as part of my Data Representation and Querying coursework.

## 2. Table of Contents

- [Main Features](#3-main-features)
- [Installation and Setup](#4-installation-and-setup)
- [Dashboard](#5-dashboard)
- [Managing Your Game Library](#6-managing-your-game-library)
- [Gaming Statistics](#7-gaming-statistics)
- [What to Play](#8-what-to-play)
- [Responsive Design](#9-responsive-design)
- [Troubleshooting](#10-troubleshooting)
- [Technologies Used](#11-technologies-used)

## 3. Main Features

- Add, view, edit and delete games
- Personal gaming library
- Search, filtering and sorting
- Personal ratings and notes
- Playtime and completion tracking
-  Gaming statistics
- Game recommendations
- Responsive interface
- Persistent cloud database storage

## 4. Installation and Setup

### System Requirements

- Node.js
- npm
- Git
- Visual Studio Code or another code editor
- MongoDB Atlas account

### Downloading the Project

Clone the GameVault GitHub repository or download it as a ZIP file

Open the project folder in a code editor

### Backend Setup

Open a terminal in the main project folder and enter the following commands:

cd server
npm install


Create a MongoDB Atlas cluster and configure a database user and network access.

Create a file named `.env` inside the server folder containing:

env
MONGO_URI=your_mongodb_atlas_connection_string
PORT=4000

Replace the placeholder with your own MongoDB Atlas connection string, including the gamevault database name.

Start the server by entering the following commands into the terminal:

npm run dev

The backend runs at http://localhost:4000.

### Frontend Setup

Open a second terminal in the main project folder and run:

bash
cd client
npm install
npm run dev

Open the URL displayed in the terminal.

Keep both of these running in the terminal

## 5. Dashboard

The dashboard is the main home page for the website. On the homepage an overview of the users game collection is displayed.

The dashboard displays:

- Total games
- Currently playing games
- Completed games
- Backlog games
- Favourite games
- Total hours played
- Average rating

The Currently Playing section displays games that the users have added that they are actively playing not ones in the completed or backlog sections.

Navigation buttons allow the user to move across the pages.

![Home](https://github.com/user-attachments/assets/19bfbf01-2975-448a-8623-5b0ed83c0df2)

## 6. Your Game Library

Select My Library from the navigation menu to view all games stored in your collection.
Each game card displays information on the game such as: its cover, title, genre, and platform. It also displayed the users entered rating, playtime and completion status.

![Description of screenshot](https://github.com/user-attachments/assets/8cec95b8-38ea-4b72-aaa7-61b0135d14b2)

### Adding a Game

1. Select Add Game from the nav menu.
2. Enter the games information.
3. Provide an optional game cover image URL.
4. Select the current play status.
5. Enter a personal rating, hours played and estimated completion time.
6. Enter the completion percentage.
7. Mark the game as a favourite if desired.
8. Add any personal notes.
9. Click Add Game to save the game.

The game is then stored in the database and displayed in your library.

![ADD](https://github.com/user-attachments/assets/21e43368-8bd4-4188-9265-5ad72d8b2659)

### Editing a Game

1. Locate the game you wish to edit in the library.
2. Click the Edit button.
3. Update the desired information.
4. Click Save Changes.

The new information is saved to the database.
This feature allows users to update information such as playtime, ratings or other game details.

This feature allows users to update their playtime, completion progress, rating and other game details.

![Edit](https://github.com/user-attachments/assets/38a9d346-c2d2-4525-97e6-c4952692d11e)

### Deleting a Game

1. Locate the game you wish to delete from your library.
2. Click Delete.
3. Confirm the deletion.

The game is permanently removed from the database.

### Searching for Games

Use the search field to find games by their title.

The library updates automatically as the user enters their game to filter the games shown.

### Filtering Games

Games can be filtered by:

- Genre
- Platform
- Play status
- Favourite status

Multiple filters can be used together to narrow down the displayed collection.

### Sorting Games

Games can be sorted using the following options:

- Title A-Z
- Title Z-A
- Highest rated
- Newest release
- Oldest release
- Hours played
- Completion progress

Selecting reset filters will bring back the default view.

![Filters](https://github.com/user-attachments/assets/4e96464a-a128-4011-84ad-68f8d5ec14d3)

### Favourite Games

Clicking the star button on a game in your library will add/remove it from your favourites.

Favourite games can be displayed separately using the favourites filter.

### Tracking Game Progress

Each game can be assigned one of four play statuses:

Backlog - Game hasnt been played yet
Playing - Game is currently being played
Completed - The user is finished the game
Dropped - The user stopped playing the game

## 7. Gaming Statistics

Select Statistics from the navigation menu to access gaming analytics based on the games you have added.

This page breaks down the users gaming habits from their collection.

Available statistics include:

- Game status distribution
- Games by genre
- Games by platform
- Most played games
- Highest rated games
- Estimated remaining backlog hours
- Library completion rate
- Total gaming time

Charts are generated using Recharts and are based on the information stored in the user's game library.

Statistics updated when the page is loaded to add new information

![Stats](https://github.com/user-attachments/assets/642305d7-cd8c-4296-b4a9-7b693c6a2146)

## 8. What to Play

The what to play page suggests unfished games from the users "playing" and "Backlog" games for them to play next.

### Finding a Recommendation

1. Select What to Play from the navigation menu.
2. Choose a preferred genre or any.
3. Choose a preferred platform or any.
4. You can enter the number of hours you have to play the game or leave it blank.
5. Select a recommendation priority.
6. Click Find My Next Game.

![Suggestions](https://github.com/user-attachments/assets/4a9356bb-0008-49e4-9662-7095c671bf2d)

### Surprise Me

The Surprise Me feature randomly selects an unfinished game that matches the user's selected preferences or a completely random one if left blank.

![Suprise](https://github.com/user-attachments/assets/9b4b1ee3-7461-41db-a06f-ea2bca28ccf7)

## 9. Technologies Used

| Technology | Purpose |
| --- | --- |
| MongoDB Atlas | Cloud database storage |
| Express | Backend REST API |
| React | Frontend user interface |
| Node.js | Backend runtime environment |
| Vite | Frontend development and build tool |
| Mongoose | Database modelling and validation |
| Axios | HTTP communication |
| React Router | Client-side navigation |
| React Bootstrap | Responsive interface components |
| Recharts | Interactive charts and statistics |
| React Icons | Interface icons |