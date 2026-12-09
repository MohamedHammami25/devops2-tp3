
# ---- 1. Dependencies ----
FROM node:22-alpine AS deps

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci


# ---- 2. Unit, component and integration tests ----
FROM deps AS test

WORKDIR /app

ENV NEXT_TELEMETRY_DISABLED=1

COPY . .

CMD ["npm", "run", "test:unit"]


# ---- 3. End-to-end tests with Playwright ----
FROM mcr.microsoft.com/playwright:v1.64.1-noble AS e2e

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

CMD ["npm", "run", "test:e2e"]


# ---- 4. Production build ----
FROM node:22-alpine AS builder

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_OPTIONS="--max-old-space-size=4096"

COPY --from=deps /app/node_modules ./node_modules

COPY . .

RUN npm run build


# ---- 5. Production runtime (Next.js standalone) ----
FROM node:22-alpine AS runner

WORKDIR /app

ENV NODE_ENV=production
ENV NEXT_TELEMETRY_DISABLED=1
ENV NODE_OPTIONS="--max-old-space-size=2048"
ENV PORT=3000
ENV HOSTNAME=0.0.0.0

COPY --from=builder --chown=node:node /app/public ./public

COPY --from=builder --chown=node:node /app/.next/standalone ./

COPY --from=builder --chown=node:node /app/.next/static ./.next/static

USER node

EXPOSE 3000

CMD ["node", "server.js"]
