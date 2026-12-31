FROM node:22-slim
RUN apt-get update && apt-get install -y python3 && rm -rf /var/lib/apt/lists/*
WORKDIR /app
COPY . .
RUN cd together/nim && npm install && (node node_modules/node-nim/script/download-sdk.js || true)
CMD ["python3", "server.py"]
