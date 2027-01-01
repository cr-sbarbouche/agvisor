# Pinned by digest; Dependabot (docker ecosystem) bumps the tag and digest together.
FROM node:26-alpine@sha256:5f34ae846dc28d3666d2929d94301a3cf79ca946c36f467525ee869dfb171e33
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --ignore-scripts --omit=dev
COPY gateway.js ./
USER node
CMD ["node", "gateway.js"]
