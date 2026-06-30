# Use a lightweight base Python image
FROM python:3.9-slim

# Set working directory
WORKDIR /app

# Copy the application file into the container
ADD app.py app.py

# Install required dependency
RUN pip install flask

# Expose the Flask default port
EXPOSE 5000

# Start the application
CMD ["python", "app.py"]