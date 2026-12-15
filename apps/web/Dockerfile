FROM nginx/nginx-unprivileged:alpine
USER root
RUN apk upgrade --no-cache
USER 101
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY version.txt /usr/share/nginx/html/version.txt
COPY index.html /usr/share/nginx/html/index.html
EXPOSE 8080
