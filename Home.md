# Welcome to the EurekaServer wiki!

Eureka Server is service discovery for your microservices, where all client applications can register by themselves and other microservices look up the Eureka Server to get independent microservices to get the job complete.

Eureka Server is also known as Discovery Server and it contains all the information about client microservices running on which IP address and port.

# Yaml details:
1. eureka.client.fetch-registry doesn't register itself in eureka server.
2. eureka.client.register-with-eureka is determines if service register itself as a client in eureka server.

# Port:
http://localhost:8761/