Container automation and orchestration.
Converts multiple computer into a "Swarm".

* Cluster management using same docker CLI
* Decentralized design
* Declarative service model
* Scalability
* Desired state reconciliation - constantly tries reorganizes the cluster to match the desired state
* Multi-host networking
* Service discovery - unique DNS name for each service
* Load balance
* Secure by default - secure communication between each node
* Rolling updates - sets delays to roll an update


***

# Building a Swarm

@manager - creating a Swarm
```
docker swarm init --advertise-addr 172.31.23.86
```

@workers - joining the Swarm
```
docker swarm join --token <TOKEN> <IP>:<PORT>
```

@manager - listing all nodes in Swarm
```
docker node ls
```

# Using Swarm

We may still use docker-only service:
```
docker run -d httpd
docker ps
```

But if we want to run on the Swarm we need a service:

@manager
```
docker service create --replicas 2 -p 80:80 --name myweb nginx
# 2 replicas
# exposed port 80, mapped to service instance port 80
# nginx service named "myweb" running with 2 instances

docker service ls
docker service ps myweb
# shows all running replicas - they could be running on any nodes
```

By building a Swarm service, we may access it from any node we want (manager/worker).

If a node crashes and comes back up, Swarm will recreate the service instance on an available node.
