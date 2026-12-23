
FROM nginx:latest

LABEL app="nginx-application"

COPY html/ /usr/share/nginx/html/

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]

