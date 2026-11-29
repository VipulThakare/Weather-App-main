# Weather-App-main
A Python Django-based Weather Forecast Application that uses the OpenWeatherMap API to display real-time city weather information, including temperature, weather conditions, and icons, with a responsive HTML and CSS interface.
# Weather Forecast Web Application

## Project Description

The Weather Forecast Web Application is a web-based project developed using Python and the Django framework. The main objective of this application is to provide users with real-time weather information for different cities through a simple, interactive, and user-friendly interface.

The application allows users to enter a city name in the search field and retrieve its current weather details. It integrates the OpenWeatherMap API to fetch weather information, including temperature in Celsius, weather conditions, and corresponding weather icons. The application processes the API response using Python and dynamically displays the retrieved information on the web page using Django templates.

One of the interesting features of this project is its dynamic background functionality. It uses the Google Custom Search API to retrieve city-related images and display them as background images, making the user interface more attractive and visually engaging.

The frontend is designed using HTML5 and CSS3, with a responsive layout, modern styling, transparent elements, and a glassmorphism-inspired interface. Django handles the backend processing, HTTP requests, API integration, URL routing, and rendering of dynamic content.

The application also includes basic error handling for invalid or unavailable city information. When the requested city data cannot be retrieved successfully, the application displays an error message to inform users that the weather information is unavailable.

This project helped develop practical knowledge of Python programming, Django web development, REST API integration, JSON response handling, frontend development, and dynamic web applications.

## Key Features

- Search weather information using city names.
- Retrieve real-time weather data through the OpenWeatherMap API.
- Display temperature in Celsius.
- Show weather conditions and weather icons.
- Display dynamic city-related background images.
- Provide a clean and interactive user interface.
- Handle unavailable city information with error messages.

## Technologies Used

- **Programming Language:** Python
- **Backend Framework:** Django
- **Frontend:** HTML5, CSS3
- **APIs:** OpenWeatherMap API, Google Custom Search API
- **Database:** SQLite
- **Libraries:** Requests, Datetime

## Learning Outcomes

Gained hands-on experience in Django development, API integration, HTTP requests, JSON data processing, dynamic templates, exception handling, and building interactive Python-based web applications.
# 🌦️ Weather Forecast Web Application

A dynamic and user-friendly Weather Forecast Web Application built using **Python and Django**. This application allows users to search for different cities and view real-time weather information, including temperature, weather conditions, weather icons, and city-related background images.

## 🚀 Project Overview

The Weather App provides real-time weather updates by integrating the OpenWeatherMap API. Users can enter a city name and retrieve its current weather details through a simple search interface.

The application uses Django for backend processing, HTML and CSS for frontend design, and external APIs to retrieve weather information and city images. It also includes basic error handling for unavailable city information.

## ✨ Features

- 🔍 Search weather information by city name.
- 🌡️ Display real-time temperature in Celsius.
- ☁️ Show current weather conditions.
- 🌤️ Display weather icons based on conditions.
- 🏙️ Retrieve city-related background images.
- 📅 Display the current date.
- 🎨 Modern and responsive user interface.
- ⚠️ Handle unavailable city information.
- 🔗 Integration with external APIs.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Backend programming |
| Django | Web application framework |
| HTML5 | Frontend structure |
| CSS3 | Styling and responsive design |
| OpenWeatherMap API | Weather information |
| Google Custom Search API | City background images |
| SQLite | Database |

## 📂 Project Structure

```text
Weather-App/
│
├── manage.py
├── db.sqlite3
│
├── weatherapp/
│   ├── migrations/
│   ├── templates/
│   │   └── weatherapp/
│   │       └── index.html
│   ├── admin.py
│   ├── models.py
│   ├── urls.py
│   ├── views.py
│   └── tests.py
│
├── weatherproject/
│   ├── settings.py
│   ├── urls.py
│   ├── asgi.py
│   └── wsgi.py
│
└── static/
    └── style.css
```

## ⚙️ Installation and Setup

**Step 1: Clone the repository**

```bash
git clone https://github.com/your-username/Weather-App.git
```

**Step 2: Navigate to the project directory**

```bash
cd Weather-App
```

**Step 3: Install dependencies**

```bash
pip install django requests
```

**Step 4: Configure API credentials**

Open `weatherapp/views.py` and add your API credentials:

- OpenWeatherMap API Key
- Google Custom Search API Key
- Google Search Engine ID

**Step 5: Run database migrations**

```bash
python manage.py migrate
```

**Step 6: Start the development server**

```bash
python manage.py runserver
```

**Step 7: Open the application**

Visit the following URL in your browser:

```text
http://127.0.0.1:8000/
```

## 🔑 API Integration

This project uses two external APIs:

1. **OpenWeatherMap API:** Retrieves current weather information, including temperature, weather descriptions, and weather icons.
2. **Google Custom Search API:** Retrieves city-related images for the application's background.

Note: Valid API credentials are required for these external API features.

## 🎯 Learning Outcomes

- Practical experience with Python and Django.
- Understanding API integration and HTTP requests.
- Working with JSON responses.
- Developing dynamic web pages using Django templates.
- Implementing frontend styling using HTML and CSS.
- Understanding backend request handling and exception handling.

## 👨‍💻 Author

**Vipul Thakare**

GitHub: [Your GitHub Profile](https://github.com/your-username)

LinkedIn: [Vipul Thakare](https://www.linkedin.com/in/vipul-thakare-087988258/)

---

⭐ If you find this project useful, consider giving it a star!

**Thank you for visiting my Weather Forecast Web Application repository!**
