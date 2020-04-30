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
## Why I use these technologies
First they are all state of the art technologies in their area :).
* Angular: A nice framework to modular frontend development. By using TypeScript it is typesafe (at designtime) which helps a lot at development time. Also it implements (and enforces) good practice patterns like: Dependency Injection, Observerpattern via RxJS ... . Also much code can be generated via scaffolding :)
* express: easy routing framework. Works out of the box and is easy customizable
* nodejs: communication to the frontend is easy via json :) & I like nodejs
* mongodb & monoose: I use json models for my data, therefore, storing them as mongodb documents feels quite natural. For easier usage I add monoose as an ORM. We are all most familiar working with objects aren't we?
* passport: a nice middleware enabling multiple authentification strategies. Therefore we can plugin google, facebook ... auth relatively easy :).
* traefic: I don't want to have trouble with CORS :). So everything works beneath one domain. But to address the separation of concerns principle every (major) module runs in its own docker container
* docker & docker-compose: I want my (major) modules bundled for easy build and deploy. Docker is the de facto standart for that in practice. docker-compose helps to deploy on click such that i don't have to configure the containers on any start
* vagrant: Easy way to specify a reproducible development environment that also works on windows 10 Home :). It mainly creates a Virtual box vm with docker and docker-compose support and build and deploy the project there. Additionally it configures the vm to forward local port 80 to vm port 80.
* JSON Web Token (JWT): An easy way to authentificate api requests. It's easy implementable in passport (server) and Angular (frontend)