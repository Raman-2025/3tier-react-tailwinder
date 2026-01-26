# ---Stage-1---Build----
FROM node:18 AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .

#---Stage-2-production----
FROM node:18-slim
RUN adduser --disabled-password --gecos "" appuser
WORKDIR /app
COPY --from=builder /app /app
COPY --from=builder /app/node_modules ./node_modules
RUN chown -R appuser /app
USER appuser
EXPOSE 5000
CMD ["node", "server.js"]
