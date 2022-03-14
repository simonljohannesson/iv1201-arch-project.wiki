# Spring framework

The back end part of the project is based around Spring framework, it was set up with Spring boot which helps with most of the configuration. 

## Dependencies
This is a section where important information about dependencies can be stored.

There are several dependencies in the project that add functionality. In general the only place where the dependencies are listed is within the project so that there is an absolute minimum of duplicated information which risk becoming dated. To understand a dependency one should first and foremost consult it's official documentation and not fill this section with information.

### Spring Dev Tools
Dev tools is the dependency that lets developers receive a detailed stacktrace in an HTTP response during development. When the project is built the dependency will not be enabled and therefore will not affect the deployed version of the back end. This information is available in the official documentation but is also put here for peace of mind.

## Running the application
The project has been set up so that both the server and the database run in Docker containers. Once they are up and running, see how in the docker section, it should be easy to start the server for development purposes. If you are using VS Code to connect to the container and have the suggested (by VS Code) extensions installed it is easy to simply press the `Run and Debug` button under the 'Run and Debug' section. An other way to start the server for development is to run the command `mvn spring-boot:run` manually in a terminal that is in the container environment. 

Hot reloading is enabled in the project during development, so any changes made to the files in the project will cause the project to be reloaded automatically. Sometimes changes will not take proper effect without performing a full restart of the application, it is not too common but is good to be aware of.

### Database primary key issues
If the server is throwing errors caused by JPA trying to create primary keys that are already in use this is likely caused by restarting and/or rebuilding the container that is running the database. To solve this issue it has proved to be enough to restart the server application which will then recognize that the primary keys are already in use.


# Database
The database is running PostgreSQL. It is during development run in a Docker container that can easily be started without any configuration except for installing Docker. The database needs a build script when starting up the first time, and an example database that can be used for development can be received from one of the developers working on the project. The name and location of the startup script can be found in the `docker-compose` file in the project.

# Development Containerization
The application was chosen to be developed inside containers. The container software chosen was docker since it is the most commonly used and has good support and documentation. Containers are often used for deployment but can also be very useful during development. Since every developer might have different versions of software installed, the dependency complexity increases and might introduce unknown bugs that are difficult to trace and debug. Developers might also be working using different operating systems which in turn also increases complexity. Ideally all developers would be working using the exact same operating system and versions. Containerizing the development helps manage these problems by making every developer using the same operating system and software version when developing.

## Visual Studio Code integration
VS Code has great integration for developing inside containers and was a motivation for doing that in this project. The editor "attaches" to the container so it works as if you had installed it in the container. The terminology used for this is "devcontainer". The backend root has a `.devcontainer` folder that contains a config file for how vs code shall interact with the container and so VS Code knows to duplicate the development container for another developer, as well as a `docker-compose.dev` file that overrides the docker-compose file used for the actual container not used for development. Using the VS Code support also allows for having default extensions that are installed in every copy of the development container. 

### Opening the backend in the development container in VS Code
1. Have the Extension "Remote - Containers" installed.
2. Click the remote window button in the lower left corner and choose "reopen in container"
A new window should open that has the editor attached to the container.

## Database containerization
The database is also instantiated inside a container. The database image is simply downloaded from the internet and when running is interacted with as if it was installed locally. One could for example connect PGAdmin to administrate the database using a GUI. The database is reached from the server container using an app local docker network which uses the container name as hostname. So the backend reaches the database by the hostname `recruitmentDB`. This also provides a layer of security since the container could be set up to not be reachable from outside the docker network. 