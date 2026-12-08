FROM node:22-slim

RUN apt-get update && apt-get install -y git \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app

RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git /tmp/banking

RUN cp -r /tmp/banking/frontend/. /app/

RUN npm ci

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]