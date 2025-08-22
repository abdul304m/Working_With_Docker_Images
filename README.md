# Working_With_Docker_Images 

# Introduction To Docker Image.
A Docker image is a lightweight, standalone, read-only package that contains everything needed to run a piece of software.

Think of it as a blueprint for creating Docker containers.

Key points:

1. Read-only template: Images don’t change when run; they are immutable.

2. Used to create containers: When you run an image, Docker creates a container (a running instance of that image).

3. Contains everything needed:

- Application code

- Dependencies & libraries

- Environment variables

- Configuration files

- OS-level files (minimal)

4. Built from a Dockerfile: A text file with instructions on how to assemble the image.

5. Stored in registries: Such as Docker Hub, AWS ECR, or GitHub Container Registry.

# Pulling Images from Docker Hub.
Docker Hub is a cloud-based registry service where you can store, share, and discover Docker images. You can pull images from docker hub to your local machine using the "docker pull" command .

To explore available images on docker hub, the docker command provide a search of subcommand . for instance to find the ubuntu image , you can execute :

1. docker search ubuntu: this command allows you to discover and explore various images hosted on docker hubby providing relevant search results .

![search-command](./New-Pic-26/1.search-command.png).

In the "OFFICIAL" column, the "OK" designation signifies that an image has been constructed and is officially supported by the organization responsible for the project. Once you have identified the desired image, you can retrieve it to your local machine using the "pull" subcommand.

To download the official Ubuntu image to your computer, use the following command:
" docker pull ubuntu"

Executing this command will fetch the official ubuntu image from docker hub and store it locally on your machine, making it ready for use in creating containers

![pull-command](./New-Pic-26/2.%20pull-command.png).

Once an image has been successfully downloaded, you can proceed to run a container using that downloaded image by employing the "run" subcommand. Similar to the hello-world example, if an image is not present locally when the docker run subcommand is invoked, Docker will automatically download the required image before initiating the container.

To view the list of images that have been downloaded and are available on your local machine, enter the following command:
"docker images" 
Exexcuting this command provide a comprehensive list of all images stored locally , allowing you to verify the presence of the downloaded images and gather information about its size , version , and other relevant details.

![View-list-of-image](./New-Pic-26/4.view-list-0f-image.png).


# Dockerfile 
A Dockerfile is a plain text file that contains a set of instructions telling Docker how to build an image.

# Creating a Dockerfile
In this dockerfile file, we will be using an nginx image. Nginx is an open source software for web serving, reverse proxying, caching, load balancing, media streaming, and more. It started out as a web server designed for maximum performance and stability. It is recommended you read more on Nginx here

To create a Dockerfile, use a text editor of your choice, such as vim or nano. Start by specifying a base image, defining the working directory, copying files, installing dependencies, and configuring the runtime environment.

Here's a simple example of a Dockerfile for a html file: Let's create an image with using a dockerfile. Paste the code snippet below in a file named dockerfile This example assumes you have a basic HTML file named index.html in the same directory as your Dockerfile.

1. create folder and name it mywebsite.

![folder](./New-Pic-26/5.Create-folder.png).

2. inside the folder create a index.html file and paste your HTML Code.

![index.html](./New-Pic-26/6.create-file-index.png).

3. create your Dockerfile and paste this code ;

![dockerfile](./New-Pic-26/7.create-dockerfile.png).

Explanation of the code snippet:
- FROM nginx:latest: Specifies the official NGINX base image from Docker Hub.

- WORKDIR /usr/share/nginx/html/: Specifies the working directory in the container

- COPY index.html /usr/share/nginx/html/: Copies the local index.html file to the NGINX default public directory, which is where NGINX serves static content from.

- EXPOSE 80: Informs Docker that the NGINX server will use port 80. This is a documentation feature and doesn't actually publish the port.

- CMD : NGINX images come with an default CMD start the server , so there is no need to specify it.

HTML file named ' index.html' in the same directory as your dockerfile . 

echo "welcome to Darey.io" >> index.html

![echo](./New-Pic-26/8.%20echo.png).

TO build an image from this Dockerfile, Navigate to the directory containing the file and run: 

" docker build -t dockerfile . "
![build-An-Image](./New-Pic-26/9.build-An-image.png).

![doc-image](./New-Pic-26/10.doc-file.png).


To run a container based on the custom NGINX Image we created with a dockerfile, run this command:

" docker run -p 8080:80 dockerfile"
![Run-Container](./New-Pic-26/11.%20RUN-CONTAINER.png).

Running the command above will create a container that listens on port 8080 using the nginx image you created earlier. So you need to create a new rule in security group of the EC2 instance.

Let’s recall the hands-on project we did in our advanced techops curriculum. Now let’s add new rules to the security group

1.  On our EC2 instance, click on the security tab
New chat

2.  Click on edit inbound rules to add new rules. This will allow incoming traffic to instance associated with the security group. Our aim is to allow incoming traffic on port 8080

3. click on add rule to add new rule.

Lets see the list of available containers
"docker ps -a"
![List-of-container](./New-Pic-26/12.List-of-docker-file.png).

The above image shows that our container is not running yet. we can start it with the command "docker start contaianer_ID"
![start-container](./New-Pic-26/13.START-CONTAINER.png).

Now that we have started our container , we can access the content on our web browserwith http://publicip_address:8080


# Pushing Docker Images To Docker Hub

Let’s recall our git project, where we push changes made on our local computer to a remote repository (github) so everyone can track the changes we made and also collaborate on it. Now that we have created a docker image on our own computer, we need to think about how to reuse this image in the future or how people in other regions can make use of this image and possibly collaborate on it. This is where Docker Hub comes in. Let’s go ahead and push our image to docker hub

1. Create an account on Docker Hub if you don't have one.

2. Create a repository on docker hub

3. Tag Your Docker Image Before pushing, ensure that your Docker image is appropriately tagged. You typically tag your image with your Docker Hub username and the repository name.

![create-repo](./New-Pic-26/14.create-repo.png).

![set-repo](./New-Pic-26/15.set-repo.png).

4. Log in to docker hub "docker login -u abdul304m"
![docker-login](./New-Pic-26/16.docker-login.png).

5. push imag to docker hub "docker push abdul304m/my-nginx-app"

![docker-push](./New-Pic-26/17.docker-push.png).

6. verify the image is in your docker hub repository
![verify-docker-hub](./New-Pic-26/18.verify-docker-hub.png).

