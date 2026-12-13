# frontend/Dockerfile
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci
COPY . .
# Vite bakar in adressen vid bygget, inte när containern startar
ARG VITE_API_URL
ENV VITE_API_URL=$VITE_API_URL
RUN npm run build

# nginx som INTE kör som root, lyssnar på 8080
FROM nginxinc/nginx-unprivileged:1.30-alpine AS final
COPY --from=build /app/dist /usr/share/nginx/html
EXPOSE 8080
