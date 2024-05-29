docker run: Dit commando wordt gebruikt om een container te maken en uit te voeren op basis van een bepaalde Docker-image. Als de opgegeven image niet lokaal beschikbaar is, wordt deze automatisch gedownload van Docker Hub. Bijvoorbeeld:


arduino

Copy code

docker run <image_name>

docker build: Hiermee wordt een Docker-image gebouwd vanuit een Dockerfile in de huidige directory. 
De Dockerfile bevat instructies voor het samenstellen van de image. 
Bijvoorbeeld:


php

Copy code

docker build -t <image_name> .

docker ps: Dit commando toont een lijst van actieve containers op het systeem. Door de optie -a toe te voegen, kun je ook gestopte containers zien. Bijvoorbeeld:


Copy code

docker ps

docker images: Geeft een lijst weer van alle Docker-images die lokaal op het systeem zijn opgeslagen. Bijvoorbeeld:


Copy code

docker images

docker pull: Dit commando wordt gebruikt om een Docker-image van Docker Hub te downloaden zonder het direct te gebruiken om een container te maken. 

Bijvoorbeeld:


php

Copy code

docker pull <image_name>

docker stop: Hiermee stop je een actieve container. 
Je moet de container-ID of de naam van de container opgeven. 
Bijvoorbeeld:


arduino

Copy code

docker stop <container_id>

docker rm: Verwijdert een container. 

Net als bij docker stop moet je de container-ID of de naam van de container opgeven. Bijvoorbeeld:


bash

Copy code

docker rm <container_id>

docker rmi: Verwijdert een Docker-image van het systeem. 
Je moet de image-ID of de naam van de image opgeven. 
Bijvoorbeeld:


php

Copy code

docker rmi <image_id>