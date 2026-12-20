FROM node:24-alpine
WORKDIR /app
RUN apk add git

ENV IN_DOCKER=1
ENV PORT=8080
COPY . .
RUN ["npm", "i", "--omit=dev"]
CMD ["node", "index.js"]

EXPOSE 8080