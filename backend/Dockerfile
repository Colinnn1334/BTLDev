FROM node:20-alpine
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY . .
ENV PORT=4000 DATA_DIR=/app/data
EXPOSE 4000
CMD ["node", "src/app.js"]