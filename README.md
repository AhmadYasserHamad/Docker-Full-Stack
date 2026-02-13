![Docker](./Docker.png)

- [Desciption](#desciption)
- [Docker](#docker)
  - [Containers](#containers)
  - [Images](#images)
  - [Dockerfiles](#dockerfiles)
- [Lab Requirements](#lab-requirements)
  - [Database](#database)
  - [Backend](#backend)
  - [Frontend](#frontend)
- [Docker Compose:](#docker-compose)
- [Networking](#networking)


# Desciption

The project found in this repository is a docker lab, aimed at explaining how does docker work. It also aims to explore various concepts such as containerization, networking, mounting, etc...

# Docker

Docker is an application aimed at helping package applications into single executable containers. Docker helps minimize depnedency issues. 

## Containers

A container is a lightweight version of the packages needed to run an application. Although similar to a Virtual Machine (VM), it does not require a separate standalone copy of the operating system as it shares the host machine's kernel.

## Images

Could be thought of as a blueprint used to create containers. It contains all instructions needed for the application to execute. 

## Dockerfiles

A Dockerfile is a simple file containing all instructions needed to automatically build the image. 

All these concepts leave Docker as a faster and portable alternative that leads many to use it. 


# Lab Requirements

In this lab, a fullstack application was required to be delivered. The backend was to be done using Node.js, while the frontend was to be react application. The database used was MySQL.

The source code of the backend, frontend, and database was provided. 

## Database

The Dockerfile contained the following:

```dockerfile
FROM mysql:8.0

COPY init.sql /docker-entrypoint-initdb.d/
```

This was a simple Dockerfile as it simply required using the official mysql:8.0 image that already exists in Dockerhub, a website done by Docker containing millions of images of various existing applications and/or dependencies. 

The additional line starting with COPY was only neccessary to build the table structure of the database. 

To build this image, the following command is to be written in an instance of the terminal of the folder in which the database folder is:

```bash
docker build -t db ./db
```

It must then be followed with the following command, which runs an instance of the image, i.e. container:

```bash
docker run -d --name db --network network -e MYSQL_ROOT_PASSWORD=root -e MYSQL_DATABASE=user_db -v mysql_data:/var/lib/mysql db
```


## Backend

The Dockerfile contained the following:

```dockerfile
FROM node:20-alpine

WORKDIR /app/

COPY package*.json .

RUN npm install

COPY . .

EXPOSE 3000

CMD ["node","server.js"]
```
This Dockerfile required the presence of the node dependency. Additionally, the WORKDIR corresponds to the image's working directory. This changes the present directory to /app. The second / is present to ensure that docker creates the folder if it does not exist. 

The port used was 3000:3000, following the lab's requirement.

To build this image, the following command is to be written in an instance of the terminal of the folder in which the database folder is:

```bash
docker build -t backend ./backend
```

It must then be followed with the following command, which runs an instance of the image, i.e. container:

```bash
docker run -d --name backend --network network -p 3000:3000 -e DB_HOST=db -e DB_USER=root -e DB_PASSWORD=root -e DB_NAME=user_db -v "$(pwd)/exports:/app/data" backend
```


## Frontend

The Dockerfile contained the following:

```dockerfile
FROM node:20-alpine

WORKDIR /app/

COPY package*.json .

RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev"]
```
 
This Dockerfile required the presence of the node dependency. Additionally, the WORKDIR corresponds to the image's working directory. This changes the present directory to /app. The second / is present to ensure that docker creates the folder if it does not exist. 


The port used was 5173:5173, following the example provided in the lab.


To build this image, the following command is to be written in an instance of the terminal of the folder in which the database folder is:

```bash
docker build -t frontend ./frontend
```

It must then be followed with the following command, which runs an instance of the image, i.e. container:

```bash
docker run -d --name frontend --network network -p 5173:5173 frontend
```


# Docker Compose:

Given that the previously described task is a lengthy and tedious one, a docker compose file can be made. This file orchestrates the entire process seamlessly with just one simple bash command:

```bash
docker compose up
```


The docker compose file contains the following:


```yaml
services:

  db:
    image: mysql:8.0
    container_name: db
    ports:
      - "3306:3306"
    environment:
      - MYSQL_ROOT_PASSWORD=root
      - MYSQL_DATABASE=user_db
    volumes:
      - mysql_data:/var/lib/mysql
      - ./db/init.sql:/docker-entrypoint-initdb.d/init.sql

    networks:
      - network

  backend:
    build: 
      context: ./backend
      dockerfile: Dockerfile
    container_name: backend
    environment:
      - DB_HOST=db
      - DB_USER=root
      - DB_PASSWORD=root
      - DB_NAME=user_db

    ports:
      - "3000:3000"

    depends_on:
      - db
    volumes:
      - ./backend:/app
      - /app/node_modules
      - ./exports:/app/data

    networks:
      - network

  frontend:
    build: 
      context: ./frontend
      dockerfile: Dockerfile
    container_name: frontend
    ports:
      - "5173:5173"

    depends_on:
      - backend

    volumes:
      - ./frontend:/app
      - /app/node_modules
    
    networks:
      - network

volumes:
  mysql_data:

networks:
  network:
```

This significantly decreases the overhead of the such a process. 


# Networking

The concept of networking is important while developing such a project. To allow the three stages to communicate with each other (Database, Backend, and Frontend), a network is created. Without networks, each container is isolated on its own, not communicating with anything apart from the components in it. 

Without networks, there would be no communication between containers. Therefore, if two containers are to communicate, they would have to be provided the exact IP address of the container, which changes whenever a new instance of an image is created. Through networks, the conatiners inside a network are able to seamlessly communicate with each other simply through the conatiner names. At runtime, however, Docker changes those refrences to each container's respective IP address. 