# Advanced Weather Dashboard

This is a feature-rich weather dashboard built with vanilla JavaScript, HTML, and CSS. It provides users with current and future weather conditions for cities worldwide by fetching real-time data from the OpenWeatherMap API. This project showcases the ability to handle multiple asynchronous API calls, manage more complex data sets, and persist user data using `localStorage`.

## Screenshot

![Weather Dashboard Screenshot](Screenshot1_wd.png)

## Features

- **Current Weather Display:** Shows the selected city's current temperature, humidity, wind speed, and UV index with a color-coded indicator for severity.
- **5-Day Forecast:** Displays a 5-day forecast with daily weather icons, temperature highs and lows, and humidity levels.
- **Search History:** The application saves recent city searches to `localStorage`. This history is displayed as a list of buttons for quick and easy access to previously searched locations.
- **Dynamic UI:** All weather data is rendered dynamically to the page based on the API response. The dashboard is cleared and rebuilt for each new search.
- **Error Handling:** Gracefully handles invalid city searches and provides clear feedback to the user.

## Tech Stack

- **JavaScript (Vanilla):**
  - Uses the **Fetch API** to make multiple asynchronous requests to different API endpoints (one for current weather, one for the forecast).
  - Handles complex JSON data parsing and manipulation.
  - Manages all DOM creation and updates to dynamically build the dashboard.
  - Utilizes **`localStorage`** to persist and retrieve the user's search history.
- **HTML5:** Provides the semantic structure for the dashboard layout.
- **CSS3:** Handles all custom styling, including a responsive layout using Flexbox or Grid to ensure a great experience on all devices.

## API & Setup

This project requires a personal API key from [OpenWeatherMap](https://openweathermap.org/api) to function.

1.  Clone the repository.
2.  Sign up for a free API key from OpenWeatherMap.
3.  In the `script.js` file, locate the `apiKey` variable:
    ```javascript
    const apiKey = "YOUR_API_KEY_HERE";
    ```
4.  Replace `"YOUR_API_KEY_HERE"` with your actual key.
5.  Open `index.html` in your browser.

## Contributing

Contributions are what make the open-source community such an amazing place to learn, inspire, and create. Any contributions you make are **greatly appreciated**.

If you have a suggestion that would make this better, please fork the repo and create a pull request. You can also simply open an issue with the tag "enhancement". Don't forget to give the project a star! Thanks again!

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request
