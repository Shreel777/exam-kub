FROM httpd:2.4-alpine

LABEL app="httpd-application"

COPY html/ /usr/local/apache2/htdocs/

EXPOSE 80

CMD ["httpd-foreground"]
