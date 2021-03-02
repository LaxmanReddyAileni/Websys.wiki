* Docker allows you to package up an application or service with all of its dependencies into a standardized unit which is called a Docker image.
* The Docker image contains everything the application needs to run is included Eg. the code, runtime, system libraries, and anything else you would install on a server to make it run if you weren’t using Docker.
* Once the Docker is installed and running successfully in your machine, Create a docker file.
* A Dockerfile is a way to describe a docker image that contains all the commands that you would need to install the programs and libraries.
* Dockerfile starts with a basic image, in this case, we're using ruby:2.7.2-alpine and write the code to install all dependencies of the application to run successfully.

![Docker ruby files](https://photositeprojectlaxman.s3.amazonaws.com/Screenshot+(143).png)

## a). Build and Run a Docker image
After creating Dockerfile build a Docker image for photosite rail application using the commands <br>
-Creating and running, pushing image<br>
docker build -t laxmanreddy403/photositeproject:1.0 .<br>
docker run laxmanreddy403/photositeproject:1.0<br>
docker push laxmanreddy403/photositeproject:1.0<br>

-Build and run the image<br>
docker-compose build

![Docker build command](https://photositeprojectlaxman.s3.amazonaws.com/BuildDocker.PNG)<br>
docker-compose run web rails db:create db:migrate<br>
![Run command](https://photositeprojectlaxman.s3.amazonaws.com/Build+Run.PNG)<br>
docker-compose up<br><br>
![Docker Compose](https://photositeprojectlaxman.s3.amazonaws.com/composeDocker.PNG)
## b) Docker running in  Docker Desktop

By giving above commands new folder is created in Docker desktop and it will be running.<br>
![Docker Running](https://photositeprojectlaxman.s3.amazonaws.com/DockerRunnning.PNG)
## c)By this our project will be running in local machine using Docker as shown below.
![DockerOutput](https://photositeprojectlaxman.s3.amazonaws.com/DockerOutput.PNG)

