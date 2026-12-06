# Seller 3.0 — Car Price Prediction

A web application that helps users estimate a car's price from vehicle details.

## Features

- Enter vehicle details such as make, model, year, mileage, engine volume, fuel type, and transmission.
- Request a price estimate from the backend API.
- View prediction history and dashboard statistics.
- Download prediction or dashboard data where the backend supports it.
- Sign in and manage a user profile.

## Tech Stack

- Frontend: HTML, CSS, and JavaScript
- Backend: API expected at `http://127.0.0.1:8000` (the backend is not included in this repository)

## Run the Frontend

Serve the repository root with a local static web server, then open the served page in your browser. The prediction, login, profile, history, and export features require the backend API to be running at the address configured in the JavaScript files.

> Do not use a production deployment with the local API address. Configure the frontend to use your deployed backend URL first.

## Repository Structure

- `index.html`, `style.css`, `script.js` — car details form and prediction dashboard
- `login/` — login page
- `signup/` — registration page
- `settings/` — profile, data, and plan settings
- `img/` — image assets

## Notes

The backend API and its setup instructions are not included here. Some settings actions may be displayed in the interface but are not connected to backend functionality yet.

## License

No license is currently specified. All rights reserved unless the repository owner adds a license.
