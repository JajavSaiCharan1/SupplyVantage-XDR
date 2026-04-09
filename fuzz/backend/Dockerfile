# Use an official Node.js runtime as a parent image
FROM node:18-bullseye

# Install Go (required for security tools)
RUN apt-get update && apt-get install -y \
    golang-go \
    ca-certificates \
    wget \
    git \
    && rm -rf /var/lib/apt/lists/*

# Set Go environment variables
ENV GOPATH=/go
ENV PATH=$GOPATH/bin:/usr/local/go/bin:$PATH

# Install security tools
RUN go install github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest && \
    go install github.com/projectdiscovery/katana/cmd/katana@latest && \
    go install github.com/OJ/gobuster/v3@latest

# Set working directory
WORKDIR /app

# Copy package files
COPY package*.json ./

# Install dependencies
RUN npm install

# Copy application source
COPY . .

# Expose the communication port
EXPOSE 5000

# Start server
CMD ["node", "server.js"]
