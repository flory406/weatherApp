#  Weather App (Glassmorphism UI)

**Live Demo:** weather-6f87mtcal-flory1.vercel.app

A sleek, fully responsive weather application built with Vanilla JavaScript using the classic **MVC (Model-View-Controller)** architectural pattern. The app fetches real-time meteorological data from the OpenWeatherMap API and displays it in a stunning glassmorphism interface.

##  Features
- **Real-Time Weather:** Get current temperature, "feels like" metrics, weather conditions, and dynamic weather icons.
- **Detailed Sun Tracking:** Automatically calculates and displays sunrise, sunset, and total daylight duration.
- **Interactive Forecasts:** Switch smoothly between a 6-hour daily forecast and a 5-day weather outlook using custom tab navigation.
- **Nearby Places Widget:** Pre-loaded real-time weather data for major cities (Lviv, Kyiv, Odesa, Kryvyi Rih).
- **Error Handling:** Graceful error alerts if a city is not found or API connection fails.
- **Modern Glassmorphism UI:** Semi-transparent glass panels with blurred backgrounds, custom scrollbars, and fully responsive grid layouts.

##  Architecture (MVC Pattern)
The project is strictly separated into logical modules without relying on frontend frameworks:
- **`Model.js`**: Handles all business logic and data fetching (`fetch` API requests to OpenWeatherMap endpoints).
- **`View.js`**: Manages the DOM, handles HTML rendering (`innerHTML`, DOM manipulation), and sets up event listeners.
- **`Controller.js`**: Acts as the orchestrator, binding the Model's data to the View's UI and handling user interactions (searching cities, toggling tabs).

##  Technologies
- **Frontend:** Vanilla JavaScript (ES6 Modules), HTML5, CSS3
- **Styling:** Bootstrap 5 (CDN), Custom CSS (Glassmorphism)
- **API:** OpenWeatherMap API

##  Running Locally
Since this project uses native ES6 modules (`import`/`export`), it needs to be served via a local web server (opening the HTML file directly in the browser via `file://` protocol will cause CORS/module errors).

1. Clone the repository.
2. Open the project folder in VS Code.
3. Use the **Live Server** extension to launch `index.html`.

---

#  Weather App (Українська версія)

**Live Demo:** weather-6f87mtcal-flory1.vercel.app

Стильний та повністю адаптивний погодний вебзастосунок, написаний на чистому JavaScript (Vanilla JS) з використанням архітектурного патерну **MVC (Model-View-Controller)**. Додаток отримує метеорологічні дані в реальному часі через OpenWeatherMap API та відображає їх у сучасному інтерфейсі стилю Glassmorphism.

##  Можливості
- **Погода в реальному часі:** Поточна температура, відчувається як, погодні умови та динамічні іконки.
- **Відстеження сонця:** Автоматичний розрахунок і відображення часу сходу, заходу сонця та загальної тривалості світлового дня.
- **Інтерактивні прогнози:** Плавне перемикання між погодинним прогнозом (на 6 годин) та прогнозом на 5 днів за допомогою кастомних вкладок.
- **Віджет сусідніх міст:** Погода в реальному часі для заданих міст (Львів, Київ, Одеса, Кривий Ріг).
- **Обробка помилок:** Сповіщення (alert) при введенні неіснуючого міста або проблемах зі з'єднанням.
- **UI у стилі Glassmorphism:** Напівпрозорі скляні панелі з розмиттям фону, кастомний скроллбар та адаптивна сітка.

##  Архітектура (MVC Патерн)
Проєкт чітко розділений на логічні модулі без використання фреймворків:
- **`Model.js`**: Відповідає за бізнес-логіку та отримання даних (запити `fetch` до OpenWeatherMap API).
- **`View.js`**: Керує DOM-елементами, генерує HTML-розмітку та встановлює слухачі подій (event listeners).
- **`Controller.js`**: Виступає зв'язковою ланкою, яка передає дані з Model до View та обробляє дії користувача (пошук міста, перемикання вкладок).

##  Технології
- **Frontend:** Vanilla JavaScript (ES6 Modules), HTML5, CSS3
- **Styling:** Bootstrap 5 (CDN), Custom CSS (Glassmorphism)
- **API:** OpenWeatherMap API

##  Запуск локально
Оскільки проєкт використовує нативні ES6 модулі (`import`/`export`), його потрібно запускати через локальний вебсервер (звичайне відкриття HTML-файлу в браузері через `file://` викличе помилку модулів).

1. Склонуй репозиторій.
2. Відкрий папку проєкту у VS Code.
3. Використай розширення **Live Server** для запуску `index.html`.
