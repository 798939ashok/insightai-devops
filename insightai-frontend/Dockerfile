FROM node:alpine AS builder
WORKDIR /frontendapp
COPY package*.json ./
RUN npm install
COPY . .
RUN npm run build

FROM nginx:alpine 
COPY --from=builder /frontendapp/dist /usr/share/nginx/html

EXPOSE 80
CMD ["nginx","-g","daemon off;"]
