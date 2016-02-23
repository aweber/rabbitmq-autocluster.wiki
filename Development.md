WIP Notes for dev environment

Requirements
------------
- erlang 17.5
- docker-machine
- docker-compose
- make

Setup
-----
Startup docker-machine:

```bash
docker-machine create --driver virtualbox default
eval $(docker-machine env)
```

Start client containers:

```bash
docker-compose up -d
```
