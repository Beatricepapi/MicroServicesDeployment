# MicroServicesDeployment – Lab 8

## Introduction

In this lab, I used GitHub Actions to build and publish Docker images for my Catalog Service and Order Service to GitHub Container Registry (GHCR).

I created a separate deployment repository and used Docker Compose to run both services without their Java source code.

## 1. Catalog Service Workflow

The GitHub Actions workflow successfully built and published the Catalog Service Docker image.

![Catalog Workflow](images/catalog-workflow.png)

## 2. Order Service Workflow

I configured OpenFeign to use a configurable Catalog Service URL. The GitHub Actions workflow successfully built and published the Order Service Docker image.

![Order Workflow](images/order-workflow.png)

## 3. GitHub Container Registry

Both Docker images were published successfully to GHCR.

![GHCR Packages](images/Screenshot_Packages.png)

## 4. Docker Compose Deployment

I used the compose-deploy.yaml file to deploy both services.

- Catalog Service: port 8081
- Order Service: port 8082

Both containers started successfully.

![Running Containers](images/running-containers.png)

## 5. Catalog Service Testing

I created a product called Laptop with a price of 500 and the Electronics category.

The request returned HTTP 200.

![Product Swagger](images/product-swagger.png)

## 6. Order Service Testing

I created an order using product ID 1 and a quantity of 2.

The request returned HTTP 200, demonstrating successful communication between Order and Catalog.

![Order Swagger](images/order-swagger.png)

## 7. Data Persistence

I stopped and recreated both containers using Docker Compose.

After restarting the containers, the Laptop product was still available in the Catalog database. This demonstrates that the named Docker volume preserves the data.

![Data Persistence](images/persistence.png)

## 8. Questions

### Why does the workflow run Maven before building the Docker image?

Maven compiles and tests the application and creates the executable JAR file. The Dockerfile then copies this JAR into the Docker image.

### Why can the deployment repository run the application without source code?

The Docker images already contain the packaged applications and the Java runtime. Docker Compose pulls these images from GHCR and runs them without needing the original Java source code.

### Why does Order use catalog rather than localhost?

Inside a Docker container, localhost refers to that container itself. Order uses catalog because Docker Compose allows containers on the same network to communicate using their service names.

## Conclusion

I successfully published both Docker images using GitHub Actions, deployed both microservices using Docker Compose, tested their communication through Swagger and verified that Catalog data persists after recreating the containers.