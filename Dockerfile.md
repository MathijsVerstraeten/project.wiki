Een Dockerfile is een tekstbestand met instructies waarmee Docker een image kan bouwen. Elke instructie in een Dockerfile voert een commando uit in de context van het bouwen van de image. Docker leest deze instructies van boven naar beneden en bouwt zo stap voor stap een image op. Dockerfiles worden vaak gebruikt om herhaalbare en consistente omgevingen te creëren, wat ideaal is voor softwareontwikkeling en -distributie.

**Voorbeeld Dockerfile**

Hier is een voorbeeld Dockerfile voor het bouwen van een eenvoudige webserver met Nginx:

![Schermafbeelding 2024-06-09 005501](https://github.com/MathijsVerstraeten/project/assets/119844372/616f9662-e61e-49df-a49b-983da9c5a649)

* FROM nginx

  * Deze instructie specificeert de basisimage die gebruikt zal worden. In dit geval is dat de nieuwste versie van Nginx.

* COPY . /usr/share/nginx/html

* * Deze instructie kopieert alle bestanden en directories uit de huidige directory op je host naar de Nginx webroot directory in de container (/usr/share/nginx/html).

* EXPOSE 80

* * Deze instructie informeert Docker dat de container de poort 80 zal gebruiken om TCP-verbindingen te maken.

* CMD ["nginx", "-g", "daemon off;"]

* * Deze instructie specificeert het commando dat moet worden uitgevoerd wanneer de container wordt gestart. In dit geval start het Nginx in de voorgrond (daemon off), zodat het proces in de container blijft draaien.
