# Weather Checker

A visually appealing weather checking web app with dynamic 3D background effects powered by [Three.js](https://threejs.org/).  
Enter any place name to get current weather information, enhanced with interactive snow, sunlight, or star particle effects depending on the weather and time of day.

---

## 🌟 Features

- Search weather by city/place name
- Fetches location coordinates via OpenWeatherMap Geocoding API
- Displays current temperature, min/max temperatures, weather description, and country
- Dynamic background color changes based on weather and day/night
- 3D particle effects for snow, sunlight, or stars powered by Three.js
- Responsive and clean UI with smooth transitions

---

## 🛠️ Technologies Used

- HTML5, CSS3, JavaScript (ES6+)
- [Three.js](https://threejs.org/) for 3D particle effects
- OpenWeatherMap APIs:
  - Geocoding API for location lookup
  - Current Weather Data API
- CSS Flexbox for layout and styling

---

## 🚀 Quick Start

1. **Clone the repository** or download the ZIP file
2. **Navigate** to the `weather` folder
3. **Open** `index.html` in your web browser
4. **Enter a location** and click "Check Weather"
5. **Enjoy** the dynamic weather display with 3D effects!

> 💡 **Tip:** For detailed setup instructions including local server options, see the [Installation & Setup](#🛠️-installation--setup) section below.

---

## 🔗 API Keys

This project uses OpenWeatherMap API with a free API key embedded in the code for demo purposes:

```js
appid=ddc90a12f9bc190f49b92f613085490b
```

**Note:** For production use, you should:
1. Get your own API key from [OpenWeatherMap](https://openweathermap.org/api)
2. Replace the API key in the `index.html` file
3. Keep your API key secure and never commit it to public repositories

---

## 📸 Screenshots

### Application Interface
![Weather App Interface](https://github.com/user-attachments/assets/641134ee-bb05-4bc2-b93a-e8be98de6021)

The app features a clean, modern interface with:
- Centered search container with transparent background
- Dynamic particle effects based on weather conditions
- Responsive design that works on all screen sizes

---

## 📁 Project Structure

```
weather/
├── README.md          # Project documentation
└── weather/
    └── index.html     # Main application file (HTML, CSS, JavaScript)
```

The project is intentionally simple with a single HTML file containing all the necessary code for easy deployment and maintenance.

---

## 🛠️ Installation & Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Internet connection for API calls and Three.js library

### Steps
1. **Clone the repository:**
   ```bash
   git clone https://github.com/Rahul-18r/weather.git
   cd weather
   ```

2. **Open the application:**
   - Navigate to the `weather` folder
   - Open `index.html` in your web browser
   - Or serve it using a local server:
     ```bash
     # Using Python
     cd weather
     python -m http.server 8000
     # Then open http://localhost:8000
     
     # Using Node.js (if you have it installed)
     npx http-server weather
     ```

3. **Start using the app:**
   - Enter any city or place name in the search box
   - Click "Check Weather" to get current weather information
   - Enjoy the dynamic 3D background effects!

---

## 🎮 Usage

1. **Enter Location**: Type any city, town, or place name in the input field
2. **Get Weather**: Click the "Check Weather" button
3. **View Results**: Weather information will display below the search box
4. **Enjoy Effects**: Watch the dynamic background change based on:
   - **Snow particles**: For cold weather (< 10°C)
   - **Sunlight particles**: For warm weather during day
   - **Star particles**: For nighttime (6 PM - 6 AM)

---

## 🔧 Troubleshooting

### Common Issues

**"Location not found" error:**
- Check spelling of the location name
- Try using full city names instead of abbreviations
- Use major cities or landmarks

**"Failed to retrieve weather data" error:**
- Check your internet connection
- The API might be temporarily unavailable
- Try again after a few moments

**Particles not showing:**
- Ensure Three.js library is loading (check browser console)
- Try refreshing the page
- Some older browsers might not support WebGL

**API Key Issues:**
- The demo API key has usage limits
- For heavy usage, get your own free API key from OpenWeatherMap

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**: `git checkout -b feature/amazing-feature`
3. **Make your changes**: Improve functionality, fix bugs, or enhance UI
4. **Test thoroughly**: Ensure the app works correctly
5. **Commit your changes**: `git commit -m 'Add amazing feature'`
6. **Push to branch**: `git push origin feature/amazing-feature`
7. **Open a Pull Request**

### Ideas for contributions:
- Add more weather details (humidity, wind speed, pressure)
- Implement weather forecast (5-day forecast)
- Add geolocation support
- Improve mobile responsiveness
- Add more particle effects
- Implement weather alerts

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).

---

## 🙏 Acknowledgments

- [OpenWeatherMap](https://openweathermap.org/) for providing free weather API
- [Three.js](https://threejs.org/) for amazing 3D graphics capabilities
- [CDN.js](https://cdnjs.com/) for hosting the Three.js library

---

## 📞 Support

If you have any questions or need help, feel free to:
- Open an issue on GitHub
- Fork the project and experiment
- Check the troubleshooting section above

**Enjoy checking the weather with style! 🌤️✨**
