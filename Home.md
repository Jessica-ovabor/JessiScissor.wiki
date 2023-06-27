Welcome to the JessiScissor wiki!

# JessiScissor Full Stack Project Documentation

This documentation provides an overview and step-by-step guide for the Scissors project, a full-stack web application developed using Python, HTML, CSS, JavaScript, and Bootstrap. Scissors is a web-based tool for managing and organizing your scissor collection.

## Table of Contents
1. [Introduction](#introduction)
2. [Features](#features)
3. [Technologies Used](#technologies-used)
4. [Installation and Setup](#installation-and-setup)
5. [Usage](#usage)
6. [Project Structure](#project-structure)
7. [Contributing](#contributing)
8. [License](#license)

## Introduction
The Scissors project is a web application designed to help users manage their scissor collection. It provides features for adding, editing, and organizing scissors, as well as searching for specific scissors based on various criteria.

## Features
The Scissors project includes the following key features:
- User registration and authentication
- Scissor creation, editing, and deletion
- Categorization and tagging of scissors
- Search functionality based on different attributes
- User-friendly interface with responsive design using Bootstrap

## Technologies Used
The Scissors project is built using the following technologies and frameworks:
- Python: Backend development and server-side logic
- HTML: Markup language for structuring web pages
- CSS: Styling and presentation of web pages
- JavaScript: Client-side scripting for interactivity
- Bootstrap: Front-end framework for responsive design and styling

## Installation and Setup
To install and set up the Scissors project on your local development environment, follow these steps:

1. Clone the repository:
   ```
   git clone https://github.com/your-username/scissors.git
   ```

2. Navigate to the project directory:
   ```
   cd scissors
   ```

3. Create and activate a virtual environment (optional but recommended):
   ```
   python3 -m venv venv
   source venv/bin/activate
   ```

4. Install the required dependencies:
   ```
   pip install -r requirements.txt
   ```

5. Set up the database:
   ```
   python manage.py db init
   python manage.py db migrate
   python manage.py db upgrade
   ```

6. Start the development server:
   ```
   python manage.py runserver
   ```

7. Open a web browser and visit `http://localhost:5000` to access the Scissors application.

## Usage
Once the Scissors application is set up and running, you can perform the following actions:

- Register a new user account or log in with an existing account.
- Add new scissors to your collection by providing the necessary details.
- Edit or delete existing scissors from your collection.
- Categorize and tag scissors to organize them effectively.
- Use the search functionality to find scissors based on different attributes.
- Navigate through the user-friendly interface to manage your scissor collection efficiently.

## Project Structure
The Scissors project follows a common project structure for a Python-based web application. The main components and directories include:

- `app`: Contains the application logic and routes.
- `static`: Holds static files such as CSS, JavaScript, and images.
- `templates`: Contains HTML templates for rendering web pages.
- `migrations`: Manages database migrations using Flask-Migrate.
- `config.py`: Configuration file for the application.
- `requirements.txt`: Lists the required Python dependencies.

## Contributing
Contributions to the Scissors project are welcome. If you would like to contribute, please follow these steps:

1. Fork the repository.
2. Create a new branch for your feature or bug fix.
3. Make your changes and ensure they adhere to the

 project's coding style and guidelines.
4. Commit your changes and push them to your forked repository.
5. Submit a pull request to the main repository, explaining your changes and the rationale behind them.

## License
The Scissors project is licensed under the [MIT License](https://opensource.org/licenses/MIT). Feel free to modify and distribute the project as per the terms of the license.
