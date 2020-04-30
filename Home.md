# Online Freetime Manager Wiki
Welcome to the OFO-kai wiki!  
This project was implemented as a solution to this competition:  
https://www.it-talents.de/foerderung/code-competition/code-competition-04-2020?fbclid=IwAR3zM_f0VzKaVjZDMDajPiS5hXtZQazIIbwWGx8NpcCNq_QHqOMQHPKvHjk  
Using docker compose u can deploy it by executing this command:    
**docker-compose up -d**    
You may also use vagrant by calling:    
**vagrant up**    
(You will be prompted for plugins needed for the vagrant template)
## Configuration settings for using the prototype
* If you want to use the share functionality from annother device you have to edit the production environment settings located here:  
{project dir}\OFO-frontend\src\environments\environment.prod.ts  
You have to change the _sourceDomain_ attribute to the server ip or domain name
* For testing purpose on a mobile device we suggest ngrok (https://ngrok.com/). This tool can forward the http port to an ngrok address which can be then entered in the production environment settings as described above
## Major Technologies used
* Angular + Angular Material (frontend)
* express (backend routing [api service]) - nodejs
* mongodb (database to persist data like users, events ...)
* monoose (ORM Wrapper)
* passport (authentification manager for express)
* traefic (reverse proxy to bind multiple docker containers to the same domain [no cross origin problems])
* docker (bundling major components to ship easyly)
* docker-compose (fast deploy the complete stack)
* vagrant (a tool to generate Virtual machines from specification) [I use this because i can't use docker on Windows 10 Home directly]
* JSON Web Tokens
(Hope i did not forget something. Otherwise please notify me :))