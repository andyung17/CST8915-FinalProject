# CST8915 Final Project: A Cloud-Native Store for Best Buy

**Student Name**: Andy Ung <br/>
**Student ID**: 041299387 <br/>
**Course**: CST8915 Full-stack Cloud-native Development <br/>
**Semester**: Fall 2026 <br/>

---

## Demo Video

🎥 [Watch Demo Video]()

---

## Link to Components

| Component | Source Code | Docker Hub Image | GitHub Actions Run |
| :--- | :--- | :--- | :--- |
| **Store-Front** | [andyung17/Store-Front](https://github.com/andyung17/Store-Front) | [`andyung123456789/store-front:latest`](https://hub.docker.com/r/andyung123456789/store-front) | [Passing Workflow Run](https://github.com/andyung17/Store-Front/actions) |
| **Employee-Service** | [andyung17/Employee-Service](https://github.com/andyung17/Employee-Service) | [`andyung123456789/employee-service:latest`](https://hub.docker.com/r/andyung123456789/employee-service) | [Passing Workflow Run](https://github.com/andyung17/Employee-Service/actions) |
| **Order-Service** | [andyung17/Order-Service](https://github.com/andyung17/Order-Service) | [`andyung123456789/order-service:latest`](https://hub.docker.com/r/andyung123456789/order-service) | [Passing Workflow Run](https://github.com/andyung17/Order-Service/actions) |
| **Product-Service** | [andyung17/Product-Service](https://github.com/andyung17/Product-Service) | [`andyung123456789/product-service:latest`](https://hub.docker.com/r/andyung123456789/product-service) | [Passing Workflow Run](https://github.com/andyung17/Product-Service/actions) |
| **Makeline-Service** | [andyung17/Makeline-Service](https://github.com/andyung17/Makeline-Service) | [`andyung123456789/makeline-service:latest`](https://hub.docker.com/r/andyung123456789/makeline-service) | [Passing Workflow Run](https://github.com/andyung17/Makeline-Service/actions) |

---

## Architectural Diagram

![architectural diagram](./Assets/productiondiagram.png)

---

## Design Considerations / Rationale

- **Azure SQL Database**: For the manager view of the system, to answer certain questions about the store or care about, I wanted to use `Power BI`, but it was deprecated and soon would lose support in 2027. So moved towards using a SQL Database instead to store query results in tables to answer questions that are important. Although an extra service compared to strictly writing to Blob Storage, easier to query results to answer questionss
- **AKS**: Hosts and orchestrates the containers and can adjust to workload/traffic. It gives higher configuration overhead compared to other Azure services such as `Azure Container Apps`, it does provide greater control over the orchestration, and scaling of the pods when we want to handle greater workloads in the future.
- **Azure CosmosDB**: Stores processed orders as JSON documents. It does lack table joings and has higher request unit cost to `Azure SQL Database`, order records are self-contained, does not depend on other tables, and the schema is flexible, that allows horizontal scaling as order volumes accumulate.  
- **Azure Service Bus**: It decouples `Order-Service` and `Makeline-Service` by queueing orders asynchronously. It does have lower throughput compared to a replacement like `Azure Event Hubs`, it provides FIFO which is important for customer order fulfillments.
- **Azure Stream Analytics**: It consumes the events from `Azure Event Hubs` and transforms them in real time before outputting it to `Azure Stream Analytics`. `Azure Stream Analytics` fits better here due to the SQL-like query syntax that makes filtering and obtaining findings much easier for the manager. 
- **Azure Eventhubs**: It ingest events published from `Makeline-Service` that enable downstream analytics. It does lack durability and deliery compared to `Azure Service Bus`, but does provide handle higher volumes of data that is important to analyze the customer orders for the manager.

---

## Cost

**Scenario**: Supporting a system that processes 10,000 orders per month (Approx. ~13.70 [13.44, 13.89] orders per hour)

---

## Deployment Setup

---

## Question(s)

Which products sell the most?

What time is the most frequent/busy shopping time?

---


## Sources
- Class Notes
- https://medium.com/@emer.kurbegovic/understanding-when-to-use-azure-event-hub-vs-service-bus-and-why-534a20317ec3

---

## Acknowledgements
- AI helped create the `YAML` files

---