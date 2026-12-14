FROM node:26@sha256:dbb2466ce9312874d6fb2e7424c0b85a11ba3da17d1c322d0760c78c47d031ff

EXPOSE 5174

RUN apt-get update && \
    apt-get install -y \
    curl \
    unzip \
    procps \
    libxext6 \
    libxrender1 \
    libxtst6 \
    libxi6 \
    libfreetype6

WORKDIR /workspace
RUN chown node:node /workspace && chmod 755 /workspace

COPY pnpm-lock.yaml ./
RUN npm install -g pnpm

USER node
COPY . .
RUN pnpm install

CMD ["pnpm", "run", "dev"]
