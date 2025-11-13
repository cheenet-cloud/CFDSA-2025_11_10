# Build stage
FROM node:18-alpine AS builder

WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install --production

# Runtime stage
FROM node:18-alpine

WORKDIR /app

# Copy dependencies from builder
COPY --from=builder /app/node_modules ./node_modules

# Copy application code
COPY main.js .
COPY package*.json ./
COPY public ./public
COPY views ./views

# Copy certificates
COPY ./certs/* /etc/ssl/certs/

# Expose the application port
EXPOSE 3000

# Set environment variables (optional defaults)
ENV PORT=3000
ENV INSTANCE_NAME="clear"
ENV INSTANCE_HASH="CHEENET"

# Run the application
CMD ["node", "main.js"]
