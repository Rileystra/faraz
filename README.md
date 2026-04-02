# Smart Travel Planner

![JavaScript](https://img.shields.io/badge/JavaScript-Frontend-yellow)
![Vite](https://img.shields.io/badge/Vite-Build_Tool-purple)
![Status](https://img.shields.io/badge/Status-Completed-success)
![Project Type](https://img.shields.io/badge/Project-Travel%20Planner-green)

A smart travel planning web application that helps users search attractions, explore destinations on a map, generate suggested itineraries, and compare flights and hotels from one dashboard.

---

## Overview

This project was built to improve the travel planning experience by combining multiple trip-planning features into a single, clean interface. Instead of switching between different websites, users can search places of interest, view them on a map, build an itinerary, and explore transport and accommodation options in one application.

The system demonstrates practical frontend development, user interface design, API-driven travel workflows, and interactive dashboard design.

---

## Key Features

- Search for cities or countries
- Explore attractions by category such as museums, parks, beaches, and landmarks
- Interactive map for location preview
- Suggested itinerary generation
- Flight search by airport code
- Hotel search by destination, dates, guests, and rooms
- Travel dashboard with summary cards
- Clean and modern responsive interface

---

## Tech Stack

### Frontend
- HTML
- CSS
- JavaScript
- Vite

### Features / Integrations
- Map integration
- Travel search workflow
- Attraction filtering
- Itinerary generation logic

### Tools
- Git
- GitHub
- VS Code

---

## How It Works

1. The user enters a city or country.
2. The system searches for attractions and allows category-based filtering.
3. Locations can be previewed on the map.
4. The user can generate a suggested itinerary based on selected attractions.
5. The user can search flights using origin and destination airport codes.
6. The user can search hotels by destination, check-in/check-out dates, number of guests, and rooms.
7. The dashboard keeps the planning process organised in one place.

---

## Screenshots

### Landing Dashboard
The main dashboard introduces the travel planner and shows summary cards for attractions, flights, and hotels.<img width="1881" height="931" alt="Screenshot 2026-04-02 163354" src="https://github.com/user-attachments/assets/5d6cf535-664e-45ad-aa18-be8338dd960c" />



### Attractions and Map View
Users can search destinations, browse categories, and preview locations on an interactive map.
<img width="1670" height="957" alt="Screenshot 2026-04-02 163416" src="https://github.com/user-attachments/assets/725b77aa-e019-49e8-8159-9b74b47eee92" />



### Flights, Hotels, and Itinerary Section
The planner includes itinerary generation as well as forms for searching flights and hotels.

<img width="1670" height="957" alt="Screenshot 2026-04-02 163416" src="https://github.com/user-attachments/assets/b0fc7cc5-1457-4f1e-926b-20b10b0152c6" />

---

## Architecture Overview

```text
User
  ↓
Travel Planner Frontend
  ↓
Destination Search
  ↓
Attractions Data + Map Display
  ↓
Suggested Itinerary Generator
  ↓
Flight Search Module
  ↓
Hotel Search Module
  ↓
Unified Travel Dashboard
