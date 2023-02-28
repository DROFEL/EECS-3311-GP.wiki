One of the main advantages of using docker is that it drastically simplifies live on all stages of development. It makes development more consistent, saves a lot of time in deployment (when you start hosting you server) and almost removes any configuring for user.

I propose we use custom mysql image that im gonna make it develop application. It will include some premade db. 

This guide will go through working with official mysql image and thorough installing custom image


### Install docker
Install docker with this link https://docs.docker.com/get-docker/
This is a nice guide if you dont want to read this. There are different pages on the left https://arctype.com/mysql/install/docker-linux-mysql

## Just mysql
**IF any commands dont work try put sudo (runs command in admin mode) before docker like**

    sudo docker pull mysql

### Get mysql image and create container
Use to get the image of mysql server.

    docker pull mysql 
 When you finished downloading you can use to create and run docker container with mysql image
 

    docker run --name (name) -p 3306:3306 -e MYSQL_ROOT_PASSWORD=(password) -d mysql

example create container with name my-mysql that runs on port 3306 with mysql password mypassword (you will use this later to access db)

    docker run --name my-mysql -p 3306:3306 -e MYSQL_ROOT_PASSWORD=mypassword -d mysql

You can see list of running containers and status by using

    docker ps
To list all existing containers use

    docker ps -a

### Access db

From here you can use MySQL workbench or terminal
##### MySQL workbench
Here is manual, shouldn't be complicated https://dev.mysql.com/doc/workbench/en/wb-table-editor.html#:~:text=To%20access%20the%20MySQL%20Table,the%20main%20SQL%20Editor%20window.

And you can also use terminal.
##### Terminal
To access mysql terminal app use

    docker exec -it (container name) mysql -u(login) -p(password)
   or
 
    docker exec -it (container name) bash
  second one will give you access to container bash from which you will have to login to mysql.

From here you can run mysql queries.

## Custom image for this project
coming soon