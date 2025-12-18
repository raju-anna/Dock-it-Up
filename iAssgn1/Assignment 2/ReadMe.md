# Assignment

### 1) Run all steps given in Assignment 1

### 2) Run "docker network create webnet"

This creates a docker network. You can check if you have created it with "docker network ls". Containers on the same network can talk to each other

### 3) Run "docker run -d --name api --network webnet hashicorp/http-echo -text="Hello from API""

This creates a simple API container using a prebuilt image hashicorp/http-echo, and attaches the container to our custom network webnet, and gives a response text

### 4) Add the following to index.html

```HTML

<button onclick="fetchApi()">Call API</button>
  <p id="result"></p>

  <script>
    function fetchApi() {
      fetch("http://api:5678")
        .then(res => res.text())
        .then(data => {
          document.getElementById("result").innerText = data;
        });
    }
  </script>

```

This enables us to call the api from the api container

### 5) Run : "docker build -t rajsimhamv-site ." and then : "docker run -d --name web --network webnet -p 7070:80 rajsimha-site" 

First command rebuilds the web image after we update the HTML. 
Second line creates a container from the image of rajsimhamv-site, names it web, connects it to the webnet DOcker network, and exposes its web server on port 7070 of localhost

### 6) Run "docker exec -it web curl http://api:5678"

This tests connectivity from inside the web container.

### 7) Run "docker stop web api" and "docker rm web api"

Stops both containers and deletes both containers