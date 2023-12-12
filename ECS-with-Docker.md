# Create a Dockerfile

1. Navigate to Your program Directory
2. Create a Dockerfile

    * Open a text editor and create a new file named Dockerfile (with no extension) in this directory.

    * Your Dockerfile should look something like this:

```python
# Use an official Python runtime as a base image
FROM python:3.8-slim

# Set the working directory in the container
WORKDIR /usr/src/app

# Copy the current directory contents into the container at /usr/src/app
COPY . .

# Install any needed packages specified in requirements.txt
RUN pip install --no-cache-dir -r requirements.txt

# Make port 80 available to the world outside this container
EXPOSE 80

# Run parent.py when the container launches
CMD ["python", "parent.py"]
```

2. Create a Dockerfile continued...
    * Create a virtual environment and pip install all the dependencies that your project needs.
    * activate the virtual environment and after that run the following in command prompt to create a requirements.txt file.

```bash
pip freeze > requirements.txt
```

3. Build and test the Docker file
    * Build the Docker Image
    Navigate to the directory containing the Dockerfile and run:

```bash
docker build -t your-app-name .
```

    * Run the Docker Container Locally (for testing):

```bash
docker run your-app-name
```

    This step is to ensure everything works as expected in the Docker environment.

4. Prepare for aws