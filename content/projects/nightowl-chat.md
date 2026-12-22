---
title: "NightOwl: Real-Time Chat Application"
date: 2023-08-08
weight: 6
kicker: "Full-Stack Web"
description: "A real-time chat app with group rooms, personal messages, online status and unread notifications."
tech: ["React", "Redux", "Node.js", "Express", "Socket.IO", "MongoDB", "Mongoose", "Vite", "Docker"]
demo: "https://www.youtube.com/watch?v=gCsgniy8RxU"
repo : "https://github.com/nkshash/NightOwl-Chat-Webapp"
---

## Overview

NightOwl is a full-stack chat application. Users create an account, join topic rooms or message each other privately, and see new messages as they arrive without refreshing the page.

## Features

- Real-time messaging over WebSockets with Socket.IO
- Group chat rooms (general, tech, finance and crypto) and one-to-one personal chats
- Registration and login with a profile picture, and passwords stored as bcrypt hashes
- Online and offline status for every user
- Unread-message badges and notifications for rooms and people you are not currently viewing
- Messages grouped by date, with emoji support
- Docker Compose setup for running the front end, back end and database together

## How it's built

- **Front end:** React with Vite, Redux Toolkit for state (persisted with redux-persist), React Bootstrap for the layout and emoji-mart for the emoji picker.
- **Back end:** a Node.js and Express server that handles sign-up and login over REST and live messaging over Socket.IO.
- **Database:** MongoDB with Mongoose models for users and messages.

## What I learned

- Keeping a client and a server in sync when messages arrive at any time
- Managing application state across many components with Redux
- Handling basic authentication safely, including password hashing
