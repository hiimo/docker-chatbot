# docker chat bot

lihtne chat bot docker containersi mis demonstreerib pohiteadmisi

#autor

Hiimo

## kirjeldus

flask pohine chatbot mis vastab lihtsatele kysimustele demonstreerib:

 - dockerfile kirjutamist
 - multi container setup
 - nginx reverse proxy
 - image publitseerimist dockeri hubi


# kaivitamine

#lokaalselt

```bash
docker run -d -p 5000:5000 hiimo/chatbot-app:latest

ava brauseris http://localhost:5000
docker compose up -d
http://localhost

API endpoints
GET /
HTML interface
POST /api/chat
chat API
GET /api/stats
Container statistika

Tehnoloogiad
python 3.11
flask 3.0
docker
nginx (reverse proxy)
image: https://hub.docker.com/r/hiimo/chatbot-app

8.1 docker compose seadistamine oli koige raskem ja failide teekonnad kuna tegin ise natukene valesti siis jamasin sellega
8.2 et failide teekonnad kohe oieti panna, et parast ei pea otsima ja motlema miks ei toota
8.3 pythoni projektide jaoks kuna on mugav kaivitada
8.4 docker on rakendus mis lubab teisi rakendusi ara pakkida konteineri koikide vajalikude asjadega
8.5 nginx reverse proxyiga mangimine 

```dockerfile
HEALTHCHECK --interval=30s --timeout=3s \
	CMD curl -f http://localhost:5000/api/stats || exit 1
