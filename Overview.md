# Store Service

> [!IMPORTANT] 
> This solution is part of the Inventory Management System and should be run together with the rest of the services. The whole system is composed of the following components:
> - [API Gateway](https://github.com/claurymr/store-api) <--- Complete setup instructions can be found here.
> - [Inventory Auth Service](https://github.com/claurymr/inventory-auth-service)
> - [Product Service](https://github.com/claurymr/product-service) 
> - [Inventory Service](https://github.com/claurymr/inventory-service) 

The service will be available at `http://localhost:8000` or `https://localhost:8001`.

## Overview
The Store API is an API Gateway designed to handle routing to other apis, and services/microservices. It provides common endpoints for all requests and re-routes them to their respective api or service.

This solution uses Docker for containerization, making it easy to run on macOS, Linux, and Windows.

## Architectural and Flow Diagram

![Sistema de Inventario](https://github.com/user-attachments/assets/b0438147-2c50-470f-85c6-9eebead4e5ce)

