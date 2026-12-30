# Stage 1: Build
FROM node:20-alpine AS builder

WORKDIR /app

# Next.js 要求 NEXT_PUBLIC_* 在 build 阶段内联；
# Render 的运行时环境变量对 Docker 构建阶段不可见，故此处显式指定 API 地址
ENV NEXT_PUBLIC_API_URL=https://opentutor-api-47of.onrender.com/api
ENV NEXT_TELEMETRY_DISABLED=1

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
RUN npm run build

# Stage 2: Runtime
FROM node:20-alpine

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1

# Create non-root user
RUN addgroup -g 1001 -S opentutor && adduser -S opentutor -u 1001 -G opentutor

# Copy only what's needed for runtime
COPY --from=builder /app/package.json ./
COPY --from=builder /app/node_modules ./node_modules
COPY --from=builder /app/.next ./.next
COPY --from=builder /app/public ./public

RUN chown -R opentutor:opentutor /app

USER opentutor

EXPOSE 3001

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD wget -qO- http://localhost:3001 || exit 1

CMD ["npm", "run", "start", "--", "--hostname", "0.0.0.0", "--port", "3001"]
