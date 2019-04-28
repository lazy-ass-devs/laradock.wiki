Use docker-compose and multiple **Dockerfile** in separate directories

This is how directories should look like
```
docker-compose.yml
├── web
│   └── Dockerfile
└── db
    └── Dockerfile
```

**docker-compose.yml** example
```
version: '3'
services:
  web:
    # will build ./web/Dockerfile
    build: ./web
    ports:
     - "5000:5000"
    volumes:
     - .:/code
  db:
    # will build ./db/Dockerfile
    build: ./db
    ports:
      - "3306:3306"
  redis:
    # will use docker hub's redis prebuilt image from here:
    # https://hub.docker.com/_/redis/
    image: "redis:alpine"
```

**docker-compose** command line usage example:
```
# The following command will create and start all containers in the background
# using docker-compose.yml from current directory
docker-compose up -d
```

References:
https://stackoverflow.com/questions/27409761/multiple-dockerfiles-in-project
