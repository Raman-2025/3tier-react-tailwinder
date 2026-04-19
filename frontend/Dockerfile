#-----------stage 1 = build -----------
FROM nginx:18-slim AS builder

WORKDIR /app

COPY . .

RUN npm install


#----------stage 2 = serve the app -----------
FROM nginx:latest-slim

COPY --from=builder /app /app

EXPOSE 80

RUN ["html","index"]
