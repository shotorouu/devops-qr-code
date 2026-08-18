FROM node:20-alpine AS builder
WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .
RUN npm run build --if-present

FROM node:20-alpine AS runner
WORKDIR /app
ENV NODE_ENV=production

RUN addgroup -g 10111 appgroup && \
    adduser -u 10111 -G appgroup -s /bin/sh -D appuser

COPY --chown=10111:10111 package*.json ./
COPY --chown=10111:10111 --from=builder /app/.next ./.next
COPY --chown=10111:10111 --from=builder /app/public ./public
COPY --chown=10111:10111 --from=builder /app/node_modules ./node_modules

EXPOSE 3000
CMD ["npm", "run", "start"]
