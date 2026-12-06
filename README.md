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

![alt text](./Assets/productiondiagram.png)

---

## Design Considerations / Rationale

- **Azure SQL Database**: For the manager view of the system, to answer certain questions about the store or care about, I wanted to use `Power BI`, but it was deprecated and soon would lose support in 2027. So moved towards using a SQL Database instead to store querie results in tables to answer questions that are important.  
- **Scalability**:
- **Managed Services**:

---

## Cost

**Scenario**: Supporting a system that processes 10,000 orders per month (Approx. ~13.70 [13.44, 13.89] orders per hour)

---

## Deployment Setup

---

## Question(s)

Which products sell the most?



---


## Acknowledgements
- AI helped create the `YAML` files

---
