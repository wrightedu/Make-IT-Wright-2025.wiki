# Starter Ideas for the 2025 Hackathon

All of these ideas were created by Logan Krouse and the WSU CECS Alumni Association, I just copied them here :p

* [Escape the Maze (Game)](Starter-Ideas#Game)
* [Collaborative Study Space (Web App)](Starter-Ideas#Web-App)
* [Focus Desk (Desktop App](Starter-Ideas#Desktop-App)
* [Event Compass (Mobile App)](Starter-Ideas#Mobile-App)
* [Life Logger (CLI tool)](Starter-Ideas#CLI-Tool)


You are welcome to bring your own challenge to this year's competition, so long as it is
similar in scope to thos below.  When in doubt, run it by a judge or alumni!

If your team does not have any ideas, try out a project recommended by the Alumni!  
Each project should meet similar criteria in that little or no work has been done on
your project prior to the start of the competition.

Each project should have at minimum the following parts:

* a github repository with all relevant work done on the prject ***including the following items***
  * a Docker file in the repository for your stack
  * some basic standard info about your project (README.md, CONTRIBUTING.md, .gitignore, SECURITY.md (if needed) etc.)
  * a youtube video demonstrating your project (~ 30 seconds)
  * a youtube video of your team presenting your project (2-3 minutes)

More details about the above will be announced throught the hacakthon so check back here often (ish)! 

---

## Game

Create a basic game engine that presents a simple game, such as a maze puzzle solver.  The
actual details of the game can vary but early on you should have a realistic list of features that you would like to add such as:

* Random maze generation for replayability
* Timer to track how well / fast you solve mazes
* Leaderboard
* Maze seed, shareable key to allow users to share mazes

An example stack for this might use Unity (C#) or a browser-based HTML5/JavaScript game
using Phaser.js

---

## Web App

Create a virtual study space for students to form study groups, share notes
and set collaborative goals.  Features might include:

* Topic-based rooms for group discussions
* Shared digital whiteboard for notes
* Basic accountability tracking for goals

An example stack might include React.js + Flask + PostgreSQL

---

## Desktop-App

Focus Desk. Create a minimalist desktop productivity app that lets users manage their
tasks and sessions in one place. It blocks distractions (like opening certain
websites/apps) during focus sessions.

Features might include:

* Task manager with deadlines and priorities.
* Focus timer (Pomodoro-style) with customizable intervals.
* Basic distraction blocker (e.g., restrict certain websites during focus
time).

An example stack might include Electron.js for cross-platform support + SQLite for local storage

---

## Mobile-App

Create an event compass mobile app that helps users find and organize small, local
events based on interests (e.g., book clubs, running groups, coding
meetups).  Some recommended features:

* Explore local events based on selected interests and geolocation.
* Simple RSVP system to join events
* User-generated event creation with basic details (title, date,
location).
* Chat feature
* User Profiles with badges for attendance or hosting
* Calendar integrations

For this challenge, React.js and Firebase would provide real-time database and authentication
in the same place.

---

## CLI-Tool

Create a lightweight CLI tool to log, track and reflect on daily
personal activities and thoughts. It’s like a digital journal but more dynamic
and goal-oriented

Features:

* Daily Log: Users can quickly log their key activities, feelings, or achievements for the day
* Summary View: Allows Users to view entries for the current week or
  month.
* Tags: Users can categorize entries with simple tags (e.g., #work,
  #health, #personal)
* Cyber: Enable an optional password protection feature for users to
  secure their logs. Use hashing (e.g., bcrypt) for password storage
  and AES encryption for log file content.
* Goal Tracker, Reflection Prompts, Search, Analytics,
  Export, API’s for future application integration?

Example Stack: Python, JSON file storage or SQLite

