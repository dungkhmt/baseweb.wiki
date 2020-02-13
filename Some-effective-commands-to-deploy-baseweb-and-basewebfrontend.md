After access server and pulled code backend and frontend, these are some command help you build a new version.
1. `docker build -t basewebfrontend .` This command will build a bundle and put it in a docker image named basewebfrontend (From nginx) . 
2.  `mvn -Dmaven.test.skip=true package` will make .jar file. `docker build -t basewebfrontend .` make a docker image of backend. 
3.  Go to deploy/baseweb folder. Make sure you can see docker-compose.yml file in this folder. Run `docker-compose up -d`. This command will run all of the services, which were described in the docker-compose.yml file.
4. Check running container by `docker ps`

