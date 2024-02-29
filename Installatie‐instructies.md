Windows:
Ga naar de officiële Docker-website en download Docker Desktop voor Windows.
Dubbelklik op het gedownloade installatiebestand om het installatieproces te starten.
Volg de instructies op het scherm om Docker Desktop te installeren. Tijdens de installatie wordt mogelijk gevraagd om Hyper-V in te schakelen.
Zodra de installatie is voltooid, start Docker Desktop automatisch. Je ziet het Docker-pictogram in het systeemvak wanneer het gereed is voor gebruik.

macOS:
Ga naar de officiële Docker-website en download Docker Desktop voor macOS.
Open het gedownloade dmg-bestand en sleep het Docker-pictogram naar de map "Toepassingen" om Docker Desktop te installeren.
Dubbelklik op het Docker-pictogram in de map "Toepassingen" om Docker Desktop te starten.
Tijdens het eerste opstarten wordt mogelijk gevraagd om je inloggegevens om Docker te installeren. Volg de instructies op het scherm om de installatie te voltooien.

Linux:
De installatiestappen variëren enigszins afhankelijk van de Linux-distributie die je gebruikt. Hier zijn algemene stappen voor het installeren van Docker op Ubuntu:

Open een terminalvenster.
Voer de volgende opdrachten uit om Docker te installeren:

sudo apt update
sudo apt install docker.io
Nadat de installatie is voltooid, start je de Docker-service met het volgende commando:

sudo systemctl start docker
Om Docker automatisch te laten starten bij het opstarten, voer je het volgende commando uit:

sudo systemctl enable docker
Om te controleren of Docker correct is geïnstalleerd, voer je het volgende commando uit om de Docker-versie te controleren:

docker --version