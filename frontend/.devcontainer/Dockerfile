FROM node:26@sha256:f8e5d4bb28fa55c74f1345166a082a10b7c68f22304350c1ce0d18358ae94996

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
