# Container

## Why does the app run in a container at all?

Without a container, the app requires the correct Python version and dependencies to be installed on each computer. A container packages our application, Python and its dependencies into one image. This allows everyone with a compatible Docker environment to run the application consistently. It also isolates the application from the host system and allows us to introduce a separate database container later.

## Which base image, and why that one?

We use python:3.12-slim because our application requires Python. The slim variant excludes unnecessary tools, making the image smaller and faster to download. Specifying Python 3.12 instead of latest reduces the risk of unexpected Python version changes.

## What does each step in the Dockerfile achieve?

FROM selects the Python base image.

WORKDIR sets /code as the working directory inside the image.

COPY requirements.txt copies the dependency list into the working directory.

RUN installs the required Python packages without retaining the pip download cache.

COPY app ./app copies our application code into the image. Installing dependencies before copying the application allows Docker to reuse cached dependency layers when only the application code changes.

EXPOSE documents that the application uses port 8000 inside the container.

CMD starts the application using Uvicorn on port 8000. Binding to 0.0.0.0 allows the application to receive connections from outside the container when the port is published.
