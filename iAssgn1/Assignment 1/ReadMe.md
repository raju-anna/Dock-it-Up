# Assignment

### 1) Create a folder with index.html and a Dockerfile

### 2) Add these to the Dockerfile :

```Dockerfile
FROM nginx:alpine

COPY index.html /usr/share/nginx/html/index.html
```

- Dockerfiles are used to configure docker images. 
The first line uses a prebuilt Nginx image that is based on Alpine Linux, so the image already contains a Linux OS and the Nginx web server
- The second line copies the index.html present locally and places it inside the container, such that Nginx's default website directory has this file
Essentially, it replaces the default Nginx welcome page with our custom HTML file
 
### 3) Run "docker build -t rajsimhamv-site ." 

(my name is rajsimhamv, any name is fine)

This builds us a docker image, with the name rajsimhamv-site

### 4) Run "docker images"

Lists all the locally available docker images, and rajsimhamv-site should be one of them

### 5) Run "docker run -d --name rajsimhamv-container -p 7070:80 rajsimhamv-site"

with --name, we give the container a name
with -p, we map a port on the computer (7070 in this case) to a port in the container (80 here)

Essentially, from this command, docker takes the image rajsimhamv-site, creates a new container from it and assigns the name rajsimhamv-container

### 6) Test by going to localhost:7070, or run "curl http://localhost:7070"

if you do go to localhost:7070 in your web browser, you should see the index.html file. If you run the command, you should see the html

### 7) Run "docker stop rajsimhamv-container" and "docker rm rajsimhamv-container"

The first command stops the container and the second deletes the container