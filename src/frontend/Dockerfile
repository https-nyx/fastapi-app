# Set the base node image
FROM node@sha256:9d346b36433145de8bde85fb11f37820ae7b3fcf0b0771d0fbcfa01c79607909

# Set the environment variables
ENV APP_USER=client
ENV APP_GROUP=frontend
ENV PORT=5173

# Create a non-root user for security
RUN groupadd -r ${APP_GROUP} && useradd -r -g ${APP_GROUP} ${APP_USER}

# Set the container directory
WORKDIR /app

# Copy the node package.json for cache efficiency
COPY package*.json ./

# Install the node dependencies
RUN npm install

# Copy the rest of the files
COPY . .

# Set ownership to non-root user
RUN chown -R ${APP_USER}:${APP_GROUP} .

# Set user to the non-root user
USER client

# Expose the server port (METADATA / DOCS purposes)
EXPOSE 5173

# Run the app development server
ENTRYPOINT ["npm"]
CMD ["run", "dev"]
