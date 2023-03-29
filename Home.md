# Welcome to the EurekaServer wiki!

Eureka Server is implementation of service discovery pattern, where all client applications can register by themselves and other microservices look up the Eureka Server to get independent microservices to get the job complete.

Eureka Server is also known as Discovery Server and it contains all the information about client microservices running on which IP address and port.

The @EnableEurekaServer annotation is used to make your Spring Boot application acts as a Eureka Server.

# Architecture:

![image](https://user-images.githubusercontent.com/47060597/228420891-3b679ede-7338-4e9a-ac6b-21ef83f765bb.png)


# Pros:
1. Another important aspect that differentiates proxy-based load balancing from load balancing using Eureka is that your application can be resilient to the outages of the load balancers, since the information regarding the available servers is cached on the client. This does require a small amount of memory, but buys better resiliency.
2. There is also a small decrease in latency since contacting the server directly avoids two network hops through a proxy.

# Cons:
1. Requires us to deploy and manage a high availability service registry cluster and requires more resources.Another "moving part" to manage.
2. Service discovery is something you get out-of-the-box with Kubernetes. So having another external service in your platform will be another application to maintain, deploy and can be a point of failure. So stick with the the service discovery provided by Kubernetes.

# Setup Multiple Eureka Servers (Cluster):
But what if it goes down? Microservices will not be able to communicate with each other and hence, our server becomes a single point of failure. To avoid that, in production, there's generally a cluster of Eureka servers with 2 or more servers

# Yaml details:
1. eureka.client.fetch-registry doesn't register itself in eureka server.
2. eureka.client.register-with-eureka is determines if service register itself as a client in eureka server.

# Port:
http://localhost:8761/