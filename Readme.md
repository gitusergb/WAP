
# Weather Application

## Overview

This project is a clean and responsive Weather Web Application built using HTML, CSS, and JavaScript. It allows users to search for any city and view its current weather conditions along with a 5-day weather forecast. The app uses the OpenWeatherMap API and includes additional features like dark/light mode toggle and localStorage support to remember the last searched city.

## Features

- **User-Friendly Simple Interface:** Designed to be aesthetically pleasing and intuitive.
- **Weather Information:** Displays current location, temperature, date, weather condition, humidity, wind speed,and time.
- **5-Day Forecast:** Shows temperature, humidity, wind, and condition for the next 5 days.
- **Search Functionality:** Allows users to enter a city name or zip code to fetch weather data.
- **Dark Mode/Light Mode Toggle:** Users can switch between dark and light themes.
- **Responsive Design:** Works well on desktop, tablet, and mobile devices.

## Project Requirements

### User Interface

- Aesthetically pleasing and intuitive design.
- Displays current location, temperature, date, and time.
- Input field for entering a valid location (city name or zip code).
- Button or search functionality to fetch and display weather information for the entered location.

### API Integration

- Uses the Open Weather API to fetch weather data.
- Handles API responses and errors gracefully.
- Provides user feedback in case of invalid input or connection issues.

### Minimum Requirements

- Built using HTML, CSS, and JavaScript.
- Fetches and displays current weather information based on user input.
- Implements a search option for users to fetch weather data for other cities.
- Responsive design.

### Bonus Features

- Dark Mode: Toggle functionality between dark mode and light mode.
- Additional Weather Information: Includes humidity, wind speed, or weather description.
- Code Quality: Clean, readable, and maintainable code with comments and documentation.
- LocalStorage to persist the last searched city.

## Technologies Used

- **Frontend Framework:** HTML, CSS, JavaScript
- **API Integration:** OpenWeatherMap API
- **Version Control:** Git and GitHub

## Getting Started

### Prerequisites

- An API key from OpenWeatherMap API.

### Installation

1. Clone the repository:

```bash
git clone <https://github.com/gitusergb/WAP-.git>
```

### Running the Application

1. You can Create a config.js file in the root directory and add your Open Weather API key:

```// config.js
const API_KEY = 'your_api_key_here';

```

2. Open the index.html file in your preferred web browser to view the application.


### Approach and Design

- **HTML for Structure:** HTML was used to create the structure of the application.
- **CSS for Styling:** CSS was used to style the application, ensuring a responsive and visually appealing design.
- **JavaScript for Functionality:** JavaScript was used to handle API integration, DOM manipulation, and state management.
- **Open Weather API:** The application integrates with the [Open Weather API](https://openweathermap.org/api) to fetch real-time weather data.
- **Dark/Light Mode:** Implemented using JavaScript to manage the theme state and CSS to apply the styles.


## Known Issues and Limitations

- **API Rate Limiting:** Excessive API requests may lead to rate limiting.
- **Geolocation:** May not work accurately in some regions.
- **Cross-Browser Compatibility:** Tested primarily on modern browsers; older browsers may have issues.

## Screenshots / Screen Recordings / Live Demo

- **Screenshots and Screen Recordings:** 
![Weather App Light Mode](https://i.ibb.co/jjj26D3/WAP1.png)

![Weather App Dark Mode](https://i.ibb.co/YFFVxZD2/WAP2.png)

---


- **Live Demo:** Deployed on [Netlify](https://wap1.netlify.app/)


- **Code Repository Link:** [GitHub Repository](https://github.com/gitusergb/WAP-.git)


---

## Contact

Feel free to reach out for any questions.
 <a href="mailto:g4ur131@gmail.com">
    <img align="left" alt="GauriB | Gmail" width="26px" src="https://www.vectorlogo.zone/logos/gmail/gmail-icon.svg" />
  </a>


Thank you !