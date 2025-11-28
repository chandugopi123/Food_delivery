# -------- Stage 1: Build --------
FROM node:24 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

# -------- Stage 2: Serve with Nginx --------
FROM nginx:alpine
WORKDIR /usr/share/nginx/html

# Remove default nginx static assets
RUN rm -rf /usr/share/nginx/html/*

# Copy static assets from builder stage
# We use /app/build because your screenshot showed a 'build' folder
COPY --from=builder /app/build /usr/share/nginx/html

# Nginx listens on Port 80 by default. 
# We expose 80 here to match the internal Nginx configuration.
EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]