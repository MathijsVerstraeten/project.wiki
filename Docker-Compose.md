Docker Compose is een hulpmiddel voor het definiëren en beheren van multi-container Docker-toepassingen. Met Docker Compose kun je een YAML-bestand (docker-compose.yml) gebruiken om de services van je toepassing te configureren. Vervolgens kun je met een enkele opdracht (docker-compose up) al deze services starten. Dit maakt het eenvoudig om complexe omgevingen op te zetten en te beheren.

Met Docker Compose kun je:

* Meerdere containers in één keer opstarten, beheren en stoppen.
* Netwerken tussen containers automatisch configureren.
* Omgevingsvariabelen beheren en doorgeven aan containers.
* Volumes delen tussen containers.

`version: '3.8'

services:

  web:

    image: nginx:latest

    ports:

      - "8080:80"

    volumes:
      - ./html:/usr/share/nginx/html
    depends_on:

      - db

  db:

    image: mysql:5.7

    environment:

      MYSQL_ROOT_PASSWORD: example

      MYSQL_DATABASE: testdb

      MYSQL_USER: user

      MYSQL_PASSWORD: password

    volumes:

      - db_data:/var/lib/mysql

volumes:

  db_data:
`