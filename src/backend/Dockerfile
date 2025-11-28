# Use python as base image (uses Debian as its foundation) FROM python@sha256:d13fa0424035d290decef3d575cea23d1b7d5952cdf429df8f5542c71e961576
FROM python@sha256:d13fa0424035d290decef3d575cea23d1b7d5952cdf429df8f5542c71e961576

# Set environment variables to be used
ENV PYTHONUNBUFFERED=1
ENV APP_USER=client
ENV APP_GROUP=backend

# Add a system user for non-root access
RUN groupadd -r ${APP_GROUP} && useradd -r -g ${APP_GROUP} ${APP_USER}

# Set the directory where the following commands will be executed
WORKDIR /app

# Copy the requirements to check for any changes
COPY requirements.txt ./

# Install python dependencies
RUN pip3 install --no-cache-dir -r requirements.txt

# Copy local files to the container
COPY . .

# Setup ownership to avoid inaccessible file issues
RUN chown -R ${APP_USER}:${APP_GROUP} .
USER ${APP_USER}

# Run the app
ENTRYPOINT ["python3"]
CMD ["main.py"]
