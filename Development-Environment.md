Work in Progress

# Make Commands
- ``test``
- ``run-broker``
- ``shell``
- ``dist``

# Docker
Building the container:
```bash
docker build -t rabbitmq-autocluster .
```

## Testing Consul behaviors
Here's the base pattern for how I test against Consul when developing:

```bash
make dist
docker build -t gavinmroy/autocluster .
docker run --rm -t -i --name=consul -p 8500:8500 gavinmroy/alpine-consul:0.5.2-0
docker run --rm -t -i --link=consul --name=node0 -e AUTOCLUSTER_TYPE=consul -e CONSUL_HOST=consul -e CONSUL_PORT=8500 -e CONSUL_SERVICE_TTL=60 -e CONSUL_AUTO_ADDRESS=true -e AUTOCLUSTER_CLEANUP=true -e CLEANUP_WARN_ONLY=false -p 15672:15672 gavinmroy/autocluster
docker run --rm -t -i --link=consul --link=node0 --name=node1 -e RABBITMQ_NODE_TYPE=ram -e CONSUL_HOST=consul -e CONSUL_PORT=8500 -e AUTOCLUSTER_TYPE=consul -e CONSUL_AUTO_ADDRESS=true -e AUTOCLUSTER_CLEANUP=true gavinmroy/autocluster
docker run --rm -t -i --link=consul --link=node0 --link=node1 --name=node2 -e RABBITMQ_NODE_TYPE=ram -e CONSUL_HOST=consul -e CONSUL_PORT=8500 -e AUTOCLUSTER_TYPE=consul -e CONSUL_AUTO_ADDRESS=true -e AUTOCLUSTER_CLEANUP=true gavinmroy/autocluster
```