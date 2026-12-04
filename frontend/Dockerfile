FROM node AS build
WORKDIR /app

RUN git clone -b develop https://github.com/mmenapace/SomeBankingApp.git .

WORKDIR /app/frontend

RUN npm i
RUN ./node_modules/.bin/ng build

FROM nginx
COPY --from=build /app/frontend/dist/SomeBankingFrontend/browser /usr/share/nginx/html