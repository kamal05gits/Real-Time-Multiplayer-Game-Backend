# Real-Time Multiplayer Gaming Platform

A modern multiplayer gaming platform built with React, Vite, AWS Amplify, and Amazon Cognito authentication. Players can create game rooms, join multiplayer matches, and compete in various games including Tic-Tac-Toe, Chess, and Battle Arena.

## Features

### Authentication

* Secure user registration and login
* Amazon Cognito integration
* Protected routes
* Session management

### Multiplayer Gaming

* Create private game rooms
* Join existing rooms
* Real-time game updates
* Multiplayer match management

### Games Available

* Tic-Tac-Toe
* Chess
* Battle Arena

### User Experience

* Responsive UI
* Modern React architecture
* Fast Vite-powered frontend
* Real-time game interactions

## Technology Stack

### Frontend

* React 19
* Vite
* React Router
* Tailwind CSS

### Cloud Services

* AWS Amplify
* Amazon Cognito
* AWS API Gateway

### Development Tools

* ESLint
* npm

## Project Structure

```text
src/
├── auth/
│   ├── AuthContext.jsx
│   └── ProtectedRoute.jsx
├── components/
├── games/
│   ├── TicTacToe/
│   ├── Chess/
│   └── BattleArena/
├── pages/
├── services/
├── App.jsx
└── main.jsx
```

## Installation

### Clone Repository

```bash
git clone https://github.com/kamal05gits/Real-Time-Multiplayer-Game-Backend.git
cd Real-Time-Multiplayer-Game-Backend
```

### Install Dependencies

```bash
npm install
```

### Configure Environment Variables

Create a `.env` file:

```env
VITE_API_URL=your_api_gateway_url
VITE_COGNITO_USER_POOL_ID=your_user_pool_id
VITE_COGNITO_CLIENT_ID=your_client_id
```

### Run Development Server

```bash
npm run dev
```

Application will be available at:

```text
http://localhost:5173
```

## Build for Production

```bash
npm run build
```

Preview build:

```bash
npm run preview
```

## Future Enhancements

* Global Leaderboards
* Matchmaking Queue
* Friend System
* Spectator Mode
* In-Game Chat
* Tournament Support
* Player Statistics Dashboard
* Game Replay System

## Author

Kamalesh P

## License

This project is intended for educational and portfolio purposes.
