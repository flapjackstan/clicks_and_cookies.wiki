## Backend
1. Downlad [Python Here](https://www.python.org/downloads/)
2. Download [Poetry Here](https://python-poetry.org/docs/)
3. `cd` into the [cloneDir]\backend
4. Run `poetry install` to download dependencies and create the virtual environment
5. Run `poetry shell` to activate the environment
6. Add .env file in [cloneDir]\backend\clicks_and_cookies\taza - Contact Admin for this
7. To run the server, navigate to `clicks_and_clicks/taza/` and run `python manage.py runserver` then open the browser to `http://127.0.0.1:8000/api` or the associated ip and port specified.

## Frontend
1. `cd` into the [cloneDir]\frontend
2. use the below command to install reactstrap and bootstrap in the project:
`npm install reactstrap bootstrap`
3. To make requests to the API endpoints on the backend server of Django, we will need to install Axios
`npm install axios`
4. Another package we need for routing:
`npm install react-router-dom` 
5. `npm start` in frontend dir

## Potential Errors
> If you see error `The SECRET_KEY setting must not be empty` in the backend console; ensure step 6 was complete. 

> If you want to restart the count for a app name in the Django Database:
`cd` into the [cloneDir]\backend\clicks_and_cookies\taza , and run 
`python manage.py migrate app_name zero` for example `python manage.py migrate clicks zero`
then 
`python manage.py migrate`
then
`python manage.py runserver`