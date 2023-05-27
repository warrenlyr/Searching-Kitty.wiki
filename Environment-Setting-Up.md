The application consists of a frontend, backend, and database, all of them should be running at the same time so the application can be executed correctly. The different parts can be set up manually.

## Requirements

<img src="https://img.shields.io/badge/python-3.10+-blue.svg">  ![Flask](https://img.shields.io/badge/flask-2.3.2-orange)  ![Node.js](https://img.shields.io/badge/node.js-18.16.0-brightgreen.svg)  ![MongoDB](https://img.shields.io/badge/MongoDB-Cloud-green)

## Frontend

The frontend is built using `Node.js`, currently actively tested with `version 18.16`. The simple manual setup requires the following steps.

### 1. Download and Install Node.js

Download link: https://nodejs.org/en, use the "Recommended For Most Users" version.

![NodeJS Installer](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/d0015374-62f0-44e3-84a5-91e2bc91bd28)

To validate the installation, open a terminal and type `node -v`, you'll see the version number if Node.js is installed correctly.

![NodeJS Version Check](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/be934b73-974a-4f72-be54-ad2e463d9a39)

### 2. Install Required Dependencies

Same commands for Windows, MacOS, and Linux.

First, navigate to the project folder in the terminal. e.g. `<Your Local Path>/CSS566-Final-Project/`.

```bash
# Install the required dependencies and build the client environment

# Change to the source -> Node.js client folder
cd src/client

# Install dependencies
npm install
```

### 3. Start the NodeJS Client

Once all dependencies are installed without error, start the frontend Node.js client with either of the commands:

```bash
# Start the development environment
npm run start:dev

# Start the production environment
npm run start:prod
```

Wait for the client to be started. Once all services are started, a new page will be opened in the default browser as shown below.

![Client](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/0f5ce6f3-a658-423f-b874-4edb8c4d5268)

## Backend

The backend is built using pure `Python` and its popular microframework `Flask`, currently actively tested with `Python 3.11` and `Python 3.10`, and `Flask 2.3.2`. The simple manual setup requires the following steps.

### 1. Download and Install Python

Download Link: https://www.python.org/downloads/, please select the newest version of either 3.11 or 3.10, then select a installer based on your OS (e.g. Windows installer (64-bit) for Windows, and macOS 64-bit universal2 installer for MacOS).

To validate the installation, open a terminal and type:

Windows

```bash
# If you have only one version of Python installed
py --version

# If you have multiple versions of Python 3 installed e.g. Python 3.6-3.11
py -3.11 --version
```

MacOS/Linux

```bash
# If you have only one version of Python installed
python --version

# If you have multiple versions of Python installed e.g. Python2, Python3, 
# but only one version of Python 3 installed e.g. only Python 3.11
python3 --version

# If you have multiple versions of Python 3 installed e.g. Python 3.6-3.11
python3 -3.11 --version
```

You'll see the version number if Python is installed correctly.

![Python Version](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/6f5f66a6-3a71-443e-91c3-864a4493f2f3)

### 2. Install Virtual Environment (Recommended But Not Required)

First, navigate to the project folder in the terminal. e.g. `<Your Local Path>/CSS566-Final-Project/`.

```bash
# Change to the source folder
cd src
```

Windows

```bash
# Create venv in Python
py -3.11 -m venv venv # change 3.11 to 3.10 if your are using Python 3.10

# Activate venv
./venv/Scripts/activate.bat # or ./venv/Scripts/activate.bat, try both if one is not working
```

MacOS/Linux

```bash
# Create venv in Python
python3 -3.11 -m venv venv # change 3.11 to 3.10 if your are using Python 3.10

# Activate venv
source ./venv/bin/activate
```

For more information, see https://docs.python.org/3/tutorial/venv.html.

### 3. Install Required Packages

First, please make sure you have the `requirements.txt` in the src folder.

![Python Required Packages](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/c79c1480-9451-4967-aa1a-0cd45ea374cc)

Then make sure your terminal is now in the src folder, you should be fine if you have gone through step 2. Type the following command to install all required packages:

Windows/MacOS/Linux

```bash
pip install -r requirements.txt
```

### 4. Start the Flask Server

Once all packages are installed and you are still in the src folder, type the following command to start the Flask application:

Windows

```bash
py app.py
```

MacOS/Linux

```bash
python3 app.py
```

You should see something as shown in the image below indicating that the Flask application is running:

![Flask Server Running](https://github.com/warrenlyr/CSS566-Final-Project/assets/29391926/759b2a1a-dbec-4fcc-8c7b-da09908d0253)

Now navigate to http://127.0.0.1:5000/ in your browser, you'll see a webpage without error if the Flask application is running correctly.

## Database

Our project utilizes MongoDB as the primary database solution.

Specifically, we leverage MongoDB Atlas, an online database service provided and managed by MongoDB. This means we don't need to install the database locally, which simplifies our setup and maintenance processes.

We interface with our Atlas database through the MongoDB Python connector within our Python code. In addition, we use MongoDB Compass, a powerful GUI application, for direct interactions with the database.

For instructions on how to connect to a MongoDB database, please refer to this link: https://www.mongodb.com/try/download/compass.

While we utilize the cloud-based MongoDB Atlas, you may also choose to install MongoDB on your local system if it better suits your needs. The official documentation for this process can be found here: https://www.mongodb.com/try/download/community-kubernetes-operator.

## Environment Variables

To successfully compile this project, certain environment variables are required. You have the option to create a `.env` file, which should be placed within the `/src` directory. This file should contain all the necessary variables, and will be automatically loaded by the Flask application upon startup. Alternatively, if you prefer, you can pre-load these variables into your environment using any method you find convenient prior to launching the Flask application.
```bash
FLASK_SECRET_KEY="your flask secret key"
FLASK_ENV="development when testing locally, production when deploy"
JWT_SECRET_KEY="secret key for JWT"
MONGODB_USERNAME = "your MongoDB username"
MONGODB_PASSWORD = "your MongoDB password"
MONGODB_HOST = "your MongoDB host URI"
MONGODB_DB_NAME_TEST = "your MongoDB database name"
```