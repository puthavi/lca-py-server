# Create a virtual environment
`python -m venv venv`

# Activate virtual environment on MacOS:
`source venv/bin/activate`

# Install dependencies
`pip install -r requirements.txt`

# Testing the server locally
`poetry run python app.py`

# Deploying the server
`fly deploy`