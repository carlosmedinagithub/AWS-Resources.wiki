# Step 1: Create a Dockerfile
1. Navigate to Your program Directory
2. Create a Dockerfile

    * Open a text editor and create a new file named Dockerfile (with no extension) in this directory.

    * Your Dockerfile should look something like this:

```python
FROM python:3.8-slim                                   # Use an official Python runtime as a base image

WORKDIR /usr/src/app                                   # Set the working directory in the container

COPY . .                                               # Copy the current directory contents into the container at /usr/src/app

RUN pip install --no-cache-dir -r requirements.txt     # Install any needed packages specified in requirements.txt

EXPOSE 80                                              # Make port 80 available to the world outside this container

CMD ["python", "parent.py"]                            # Run parent.py when the container launches
```

2.1 Create a Dockerfile continued...
    * Modify the RUN pip install line to include all your Python dependencies. 
    * If you don’t have a requirements.txt file, you need to create one listing all your Python packages.
