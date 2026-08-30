# FitTrack — Final Year Project

A responsive fitness tracking web application with:
- Landing page
- Register / Login
- Dashboard
- Workout tracking
- Nutrition tracking
- Progress charts
- User profile
- PHP API with SQLite
- MySQL schema for a production-style database
- LocalStorage fallback so the frontend also works as a static demo

## Run locally

### Option A — easiest demo
Open `index.html` in a browser. Registration/login and tracker data use LocalStorage.

### Option B — PHP backend
Install PHP 8+ and run from the project folder:

```bash
php -S localhost:8000
```

Open:
`http://localhost:8000`

The PHP API creates `backend/fittrack.sqlite` automatically. SQLite must be enabled in PHP.

## MySQL
`database/fittrack.sql` contains the MySQL database schema. To migrate fully to MySQL, replace the SQLite PDO connection in `backend/api.php` with a MySQL PDO connection and add CRUD endpoints for workouts, meals and progress.

## Project modules
1. Authentication
2. Dashboard analytics
3. Workout management
4. Nutrition management
5. Progress visualization
6. Profile management
7. Database layer

## Academic project ideas
Add admin panel, BMI/BMR calculator, exercise video library, notifications, password reset, REST API, and deployment.
