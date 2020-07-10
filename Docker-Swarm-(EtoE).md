Most of us know Kubernetes, k3s, OpenShift and other tools pretty well.
When I started a small project all these solutions seemed to be a bit too massive to run on the two small (3cpu, 4GB ram) virtuell Servers I am having. So I was looking for other solutions and found the "native" Docker Swarm.

This sort of blogpost is about the project 
* What I wanted to do
* How I have done it

## The ask
I am setting this up because I want to have my services running on two virtue servers. The services/containers are
* NGINX as a remote proxy to balance my incoming traffic
* CouchDB as a database
* MSIP (Malware indicator sharing platform)
* some analytic tools and pulsar pipeline

## Docker overlay network
`docker network create --opt encrypted --driver overlay --subnet=10.11.12.0/24 --attachable intranet1`

I have created an overlay network to be used as an internal network for all of my machines. 
* attachable, makes the network attachable to additional machines. For example I use an alpine image to debug the network. With this option you can just add the network to any other container
* encrypted, of course we want the network traffic to be encrypted

## Docker Registry
Second, when dealing with more then one servers you want/need to setup a registry, so build are available on both machines.

`docker service create --name registry --publish published=5000,target=5000 registry:2`

As you can see we are already using docker swarm for this