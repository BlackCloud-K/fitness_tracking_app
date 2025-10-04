![Test-ML](https://github.com/software-students-fall2024/5-final-code_crafters/actions/workflows/ml-client.yml/badge.svg)
![Test-Web](https://github.com/software-students-fall2024/5-final-code_crafters/actions/workflows/web-app.yml/badge.svg)
![Test-DB](https://github.com/software-students-fall2024/5-final-code_crafters/actions/workflows/db-service.yml/badge.svg)

# 🏋️‍♂️ Fitness Tracker

This app is a comprehensive fitness tracker that empowers users at all fitness levels to track user workout progress, create personalized workout plans, log exercise details. The user can speak with the app, which can recognize the user's speech and then search for eiexercises or edit exercises logs based on the spoken input. Meanwhile, the user can refer to the large language model to generate weekly workout plan based on user profile.

## Main Features

### 🔐 User Registration & Login
Users can create an account and securely log in to access personalized features and save their progress.

### 📊 Profile Information & Tracking
Upon logging in, users can **enter and update** their personal data, including name, sex, height, weight, body fat rate, and fitness goals.
This information not only helps you monitor changes in their body composition over time but also enables the our AI agent to generate more personalized and effective fitness plans.

![Alt text](./pictures/user_profile.png)

### 🧠 Smart Workout Plan Generation
If you're a beginner and have no idea where to start — don't worry. Our app **automatically generates a personalized weekly workout plan** based on the information you provide (e.g., weight, height, goal fat rate, etc.). This plan is then directly populated into your Workout Calendar.

### 📅 Visual Workout Calendar
The Workout Calendar helps you track your weekly performance at a glance. Each day is color-coded based on your workout intensity — just like GitHub’s contribution heatmap.

🟩 Darker squares indicate heavier workout days

🟨 Lighter or empty squares indicate rest or light activity days

This visual feedback allows users to easily spot their most and least active days, building awareness and consistency over time.

![Alt text](./pictures/user_page.png)

### 📆 Weekly & Monthly Plan Overview
On the Plan Page, users can switch between weekly and monthly views of their workout plan to stay organized and motivated.

- In **Week View**, you’ll see a breakdown of daily exercises. You can click on any day’s entry to **customize or update that day’s workout plan** to better suit your evolving goals or schedule.

- In **Month View**, the app automatically highlights your top 3 most frequently performed exercises during the week — helping you reflect on your workout habits and overall balance.

This feature provides both flexibility and insight, empowering users to take control of their fitness journey while tracking their consistency over time.

![Alt text](./pictures/week_plan.png)
![Alt text](./pictures/month_plan.png)

### 📋 Daily To-Do Exercise List
The To-Do Page gives you a clear and motivating overview of today’s workout plan.

- The current date is displayed at the top, along with a warm motivational message to keep you focused and consistent.

- Each exercise is listed with a **checkbox** — simply tick the box as you complete each activity.

- You can also **add or delete** exercises from today’s list, offering full flexibility.

- Want to dig deeper into any workout? Click on the exercise name (e.g., Push Up, Squat) to view or edit its detailed information, such as reps, time, or weight.

This feature keeps your daily routine organized, interactive, and fully under your control.

![Alt text](./pictures/todo.png)

### 🗣️ Exercise Detail & Logging
Each exercise comes with its **own dedicated detail page**, where users can:

- **View step-by-step visual instructions** for correct form and movement

- **Record specific workout data**, including:

    - Workout time (minutes)

    - Number of reps per group

    - Weight used

### 🎙️ Hands-Free Logging with Voice Recognition
If you're in the middle of a workout and can’t type, simply tap the **Start Recording** button and speak naturally.
For example:

> *"Set 15 minutes, 4 groups, and weight of 25 kilograms."*
> Our intelligent speech recognition system will **automatically fill in the fields for you**.

This feature ensures seamless tracking, even during intense sessions — making your workout smarter, not harder.

![Alt text](./pictures/detail.png)

## Prerequisites
Make sure you have the following software installed on your machine:

- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)

### Installing Docker
1. Go to the [Docker official website](https://www.docker.com/products/docker-desktop) and download Docker Desktop for your operating system.
2. Follow the installation instructions and ensure Docker Desktop is running.

Here's a refined version of your `.env` file creation instructions for clarity and completeness:

---

## Creating `.env` Files for Your Project

### 1. Web Application - `.env` File for Database Connection
Create an `.env` file in the `web-app` directory to configure the database connection. Add the following content:

```
MONGO_URI="mongodb+srv://<your_username>:<your_password>@cluster0.0yolx.mongodb.net/fitness_db?retryWrites=true&w=majority"
```

- Replace `<your_username>` and `<your_password>` with your actual MongoDB username and password.
- This connection string connects to a MongoDB Atlas cluster. Ensure you have the correct credentials and permissions.

### 2. Machine Learning Client - `.env` File for Google Cloud Service
Create an `.env` file in the `machine-learning-client` directory to configure Google Cloud authentication. Add the following content:

```
GOOGLE_CLOUD_SERVICE_ACCOUNT_JSON='{
  "type": "<your_type>",
  "project_id": "<your_project>",
  "private_key_id": "<your_key_id>",
  "private_key": "<your_key>",
  "client_email": "<your_email>",
  "client_id": "<your_id>",
  "auth_uri": "<your_auth_uri>",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "<your_uri>",
  "universe_domain": "googleapis.com"
}'
```

```
GEMINI_API_KEY = "<your_api_key>"
```

- Replace each `<placeholder>` (e.g., `<your_type>`, `<your_project>`) with the corresponding values from your Google Cloud service account.
- To obtain these values, you need to register a Google Cloud service account and download the JSON key file containing the credentials. Also, you would need to Log in to your Gemini account, navigate to the account settings page, vind the API key management section, create a new API key and ensure it has the appropriate permissions.

## Running the Project with Docker Compose
To build and start the containers, run the following command:

   ```bash
   docker-compose up --build
   ```

   - The `--build` flag ensures images are rebuilt before starting the containers.
   - To run the services in the background (detached mode), you can add the `-d` option:

     ```bash
     docker-compose up -d
     ```

3. Access the application (refer to the port mapping specified in `docker-compose.yml`). For example, you might access it at `http://localhost:5001`. or `http://165.227.79.243:5001`

## Stopping the Services
To stop and remove the containers, networks, and other resources created by `docker-compose up`, use:

```bash
docker-compose down
```

## DockerHub Images

- Web-App: [DockerHub Link](https://hub.docker.com/repository/docker/blackcloudkn/web-app/general)

- Pull the image:
```
docker pull blackcloudkn/web-app:latest
```

- Machine Learning Client: [DockerHub Link](https://hub.docker.com/repository/docker/blackcloudkn/machine-learning-client/general)

- Pull the image:
```
docker pull blackcloudkn/machine-learning-client:latest
```

- MongoDB Database: [DockerHub Link](https://hub.docker.com/repository/docker/blackcloudkn/db-service/general)

- Pull the image:
```
docker pull blackcloudkn/db-service:latest
```

## Setup Virtual Environment Instructions

### 1. Clone the Repository

```
git clone https://github.com/software-students-fall2024/5-final-code_crafters.git
cd 5-final-code_crafters
```

### 2. Go to the directory that you want to set virtual environment for

```
cd web-app
```

or

```
cd machine-learning-client
```

or

```
cd db-service
```

### 3. Install pipenv

```
pip install pipenv
```

### 4. Install dependencies

```
pipenv install
```

### 5. Activate the shell

```
pipenv shell
```

## Project Link

Fitness Tracker: And you can access our Fitness Tracker [Here](http://165.227.79.243:5001)! .

## Team members

* [Alex](https://github.com/alexyujiuqiao)
* [Haoyi](https://github.com/hw2782)
* [Keven](https://github.com/BlackCloud-K)
* [Nicole](https://github.com/niki531)
