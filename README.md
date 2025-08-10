# Django Authentication App

This project is a simple Django-based authentication system that includes user registration, login, logout, and a protected dashboard.

## Features
- User Registration
- User Login and Logout
- Login-protected Dashboard Page

## Installation

1. Make sure you have Python 3.8+ installed.
2. Create and activate a virtual environment:
    ```bash
    python -m venv .venv
    # On Linux/Mac
    source .venv/bin/activate
    # On Windows PowerShell
    .venv\Scripts\activate
    ```
3. Install the required packages:
    ```bash
    pip install -r requirements.txt
    ```
4. Run database migrations:
    ```bash
    python manage.py migrate
    ```
5. Start the development server:
    ```bash
    python manage.py runserver
    ```

## Usage

- Registration page: `/auth/register/`
- Login page: `/auth/login/`
- Dashboard page: `/auth/dashboard/` (requires login)

## Contributing

If you want to contribute, please fork the repository and create a pull request.

## License

This project is licensed under the MIT License © 2025

## Contact

Email: sharatachaarjee6@gmail.com  
GitHub: [https://github.com/yourusername](https://github.com/sharatpsd)
