# CST8915 Final Project: A Cloud-Native Store for Best Buy

**Student Name**: Andy Ung <br/>
**Student ID**: 041299387 <br/>
**Course**: CST8915 Full-stack Cloud-native Development <br/>
**Semester**: Fall 2026 <br/>

---

## Demo Video

🎥 [Watch Demo Video](https://youtu.be/EZyWg6ebx6A)

---

## Starting Point
[Algonquin Pet Store (On Steroids)](https://github.com/ramymohamed10/26F_CST8915_Lab8)
- Used each service
- Tweaked `Store-front` and `product-service` to include electronics instead
- Changed `Store-admin` to `Employee-service` and changed logos
- Changed `Makeline-service` to handle EventHubs
- Added Github Actions to each repositories with the respective `yaml` file

## Deployments

- [ConfigMap](./Deployment%20Files/configmap.yaml)
- [Secret example](./Deployment%20Files/secret.example.yaml)
- [store-front](./Deployment%20Files/store-front.yaml)
- [order-service](./Deployment%20Files/order-service.yaml)
- [makeline-service](./Deployment%20Files/makeline-service.yaml)
- [product-service](./Deployment%20Files/product-service.yaml)
- [employee-service](./Deployment%20Files/employee-service.yaml)
- [best-buy.yaml (combined, convenience/demo only)](./best-buy.yaml)

## Repository Structure

```text
CST8915-FinalProject/
├── README.md
├── Deployment Files/
│   ├── configmap.yaml
│   ├── secret.example.yaml (placeholder values)
│   ├── store-front.yaml        
│   ├── order-service.yaml
│   ├── makeline-service.yaml
│   ├── product-service.yaml
│   └── employee-service.yaml
└── best-buy.yaml    # combined manifes (convenience/demo only)

Component repos (each independently built and deployed)
├── store-front/
│   ├── Dockerfile
│   ├── src/ ...
│   ├── k8s/store-front.yaml
│   └── .github/workflows/store-front.yml
├── order-service/                   (same layout)
├── makeline-service/                (same layout)
├── product-service/                 (same layout)
└── employee-service/                (same layout)
```

- Important to note there are separate `.yaml` files for each service in addition to `best-buy.yaml` because each GitHub Actions pipeline deploys only its own service. This keeps the five components independently deployable. The `best-buy.yaml` is the combined version for installing the whole app with one command (convenience/demo only and not applicable to a real use case for this setup).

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

- **Azure SQL Database**: For the manager view of the system, to answer certain questions about the store or care about, I wanted to use `Power BI`, but it was deprecated and soon would lose support in 2027. So moved towards using a SQL Database instead to store query results in tables to answer questions that are important. Although an extra service compared to strictly writing to Blob Storage, easier to query results to answer questions
- **AKS**: Hosts and orchestrates the containers and can adjust to workload/traffic. It gives higher configuration overhead compared to other Azure services such as `Azure Container Apps`, it does provide greater control over the orchestration, and scaling of the pods when we want to handle greater workloads in the future.
- **Azure CosmosDB**: Stores processed orders as JSON documents. It does lack table joings and has higher request unit cost to `Azure SQL Database`, order records are self-contained, does not depend on other tables, and the schema is flexible, that allows horizontal scaling as order volumes accumulate.  
- **Azure Service Bus**: It decouples `Order-Service` and `Makeline-Service` by queueing orders asynchronously. It does have lower throughput compared to a replacement like `Azure Event Hubs`, it provides FIFO which is important for customer order fulfillments.
- **Azure Stream Analytics**: It consumes the events from `Azure Event Hubs` and transforms them in real time before outputting it to `Azure Stream Analytics`. `Azure Stream Analytics` fits better here due to the SQL-like query syntax that makes filtering and obtaining findings much easier for the manager. 
- **Azure Eventhubs**: It ingest events published from `Makeline-Service` that enable downstream analytics. It does lack durability and deliery compared to `Azure Service Bus`, but does provide handle higher volumes of data that is important to analyze the customer orders for the manager. This lets the manager view order analytics without affecting the live order flow of the application.

- **Scalability**: Cloud services can scale on their own (up or down)
- **Decoupling**: Queue allows no orders are lost if the services' are restarted
- **Right Tools**: Stream Analytics reads Event Hub, and gives the manager a table via Azure SQL Database
- **Configuration**: No keys or secrets are stored in the repos and are in ConfigMap or Kubernetes Secrets
- **Self-healing**: Kubernetes restarts a pod if it not working correctly
- **Deployments**: Each service has its own container and uses its own GitHub Actions so each service can be changed and deployed

---

## Tradeoffs Considered
- **AKS**: Two nodes cost more than one but wanted to keep the store running and having an extra node in place in case one restarts
- **Cosmos DB M10**: Cost more than serverless, but gives a managed `MongoDB` compatible database
- **Region**: Belgium Central for AKS because of the subscription restriction.
- **Analytics**: Event Hubs + Stream Analytics add cost and complexity, but they keep analytics off the live order path. Event Hubs outages do not stop orders from being processed.

## Cost

**Scenario**: Supporting a system that processes 10,000 orders per month (Approx. ~13.70 [13.44, 13.89] orders per hour). Using ~730 hours for month calculation

| Service | Region | Tier / size | Usage assumption | Unit price (CAD) | Monthly cost (CAD) |
| --- | --- | --- | --- | --- | --- |
| AKS worker nodes | Belgium Central | 2 x `Standard_D2as_v4` | 730 h each | `$0.2152` per hour | `$157.1672` per month |
| Public IPs and load balancer | Belgium Central | Standard LB, 3 public IPs (2 front-end Services + 1 outbound) | 730 h | `$0.00573/hour` + `$0.036/hour` | `$4.1829` + `$26.28` = `$30.4630` per month |
| Azure DocumentDB (Cosmos DB for MongoDB vCore) | Canada Central | M10 (1 vCore, 2 GiB RAM), 128 GiB storage, no HA | 730 h | `$0.028/hour` per hour + `$0.0288/hour` for storage | `$41.032` per month |
| Azure Service Bus | Canada Central | Basic, 1 queue (`orders`) | about 2 million operations | `$0.072` per million | `$0.144` per month |
| Azure Event Hubs | Canada Central | Standard, 1/3 throughput unit | 730 h, 20,000 events (0.02 million) | `$0.043` per TU-hour + `$0.041` per million events | `$31.39` per month |
| Azure Stream Analytics | Canada Central | Standard, 1/3 streaming unit | 730 h (job always running) | `$0.540` per SU-hour (730 h × 1/3 SU = 243.3 SU-hours) | `$131.40` per month |
| Azure SQL Database | Canada Central | DTU model, Basic (5 DTU, 2 GB) | 730 h | `$0.0097 per hour` | `$7.10` per month |
| **Total** | | | | | **`398.70`** per month |

**Tiering and Specifications**

- AKS (Standard_D2as_v4): Chose `Belgium_Central` due to region restriction instead of `Canada_Central`. Two worker nodes is small enough to run five services with an extra node if one restarts.
- CosmosDB (M10, 128GiB): Enough sizing for 10,000 orders per month to get started, and storage can be increased as more orders accumulate
- Service Bus (Basic): One queue with a basic tier is sufficient for this scenario
- Event Hubs (Standard, 1 Throughput Unit): Standard is the lowest tier and supports the amount of orders per month
- Stream Analytics ( 1/3 Streaming Unit): Smallest size that is needed to join the placed and completed events of the 10,000 orders per month
- Azure SQL Database (Basic): Cheapest tier that is enough to store the small amount of hourly summary in the query

**Cost Saving Strategies**
- Reserving storage
- Yearly or 3-year fixed plans

---

## Deployment Setup

**Login and Setup**
```bash
az login

# Naming for each Azure Service/Resource
RG=bestbuy-rg
LOC=canadacentral
SB=bestbuy-servicebus
COSMOS=bestbuy-cosmos
EH=bestbuy-eventhub
SQLSRV=bestbuy-sql
AKS=bestbuy-aks
```

**Resource Group Creation**

```bash
az group create --name $RG --location $LOC
```

**Service Bus**

```bash
az servicebus namespace create --name $SB --resource-group $RG --location $LOC --sku Basic
az servicebus queue create --name orders --namespace-name $SB --resource-group $RG
az servicebus namespace authorization-rule create --name sender   --namespace-name $SB --resource-group $RG --rights Send
az servicebus namespace authorization-rule create --name listener --namespace-name $SB --resource-group $RG --rights Listen
```

**Cosmos DB**

```bash
# Read cli for password for DB
read -s -p "Cosmos admin password: " COSMOS_PW; echo

# Check availability
az documentdb mongocluster check-name-availability --name $COSMOS --location $LOC

az documentdb mongocluster create \
  --name $COSMOS \
  --resource-group $RG \
  --location $LOC \
  --admin-user cosmosadmin \
  --admin-password "$COSMOS_PW" \
  --server-version 8.0 \
  --tier M10 \
  --storage-size 128 \
  --shard-count 1 \
  --high-availability Disabled

# Give permission to host machine (replace public ip with desired ip address)
az documentdb mongocluster firewall-rule create \
  --name MyIP --cluster-name $COSMOS --resource-group $RG \
  --start-ip-address <your-public-ip> --end-ip-address <your-public-ip> 

az documentdb mongocluster firewall-rule create \
  --name AllowAzure --cluster-name $COSMOS --resource-group $RG \
  --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0

# Get connection string (cluster connection)
az documentdb mongocluster list-connection-strings --cluster-name $COSMOS --resource-group $RG   
```

The connection string contains `<user>` and `<password>` placeholders. Replace them with cosmosadmin and the password entered above before using it in the Secret.

**AKS**
```bash
# Standard command
az aks create --resource-group $RG --name $AKS --node-count 2 --node-vm-size Standard_B2s --generate-ssh-keys --no-wait

# (Alternative since machine availability was limited during creation)
az aks create --resource-group $RG --name $AKS --location belgiumcentral --node-count 2 --node-vm-size Standard_D2as_v4 --generate-ssh-keys --no-wait

# In case more nodes need to be added (OPTIONAL)
az aks nodepool add

az aks get-credentials --resource-group $RG --name $AKS
```

**Event Hub**
```bash
az provider register --namespace Microsoft.EventHub
az provider register --namespace Microsoft.StreamAnalytics
az provider register --namespace Microsoft.Sql
az provider show -n Microsoft.EventHub --query registrationState -o tsv

az eventhubs namespace create -g $RG -n bestbuy-eventhub -l $LOC --sku Standard --capacity 1
az eventhubs eventhub create -g $RG --namespace-name bestbuy-eventhub -n order-events --partition-count 2
az eventhubs eventhub authorization-rule create -g $RG --namespace-name bestbuy-eventhub \
  --eventhub-name order-events -n sender --rights Send
```

**Azure SQL Server**
```bash
# Provide password to create
read -rs SQL_PW; echo; echo ${#SQL_PW}
az sql server create -g $RG -n bestbuy-sql -l $LOC -u sqladmin -p "$SQL_PW"
az sql db create -g $RG -s bestbuy-sql -n orderanalytics --edition Basic

az sql server firewall-rule create -g $RG -s bestbuy-sql -n AllowAzure \
  --start-ip-address 0.0.0.0 --end-ip-address 0.0.0.0

# Add IP address to access
az sql server firewall-rule create -g $RG -s $SQLSRV -n MyIP \
  --start-ip-address <your-public-ip> --end-ip-address <your-public-ip>
```

**Create Table in Azure SQL Database**

Run in the portal
```sql
CREATE TABLE dbo.OrderFulfillment (
    OrderId          NVARCHAR(50)   NOT NULL,
    CustomerId       NVARCHAR(50)   NULL,
    PlacedAt         DATETIME2      NOT NULL,
    CompletedAt      DATETIME2      NOT NULL,
    FulfillmentSecs  INT            NOT NULL,
    OrderTotal       DECIMAL(10,2)  NULL,
    ItemCount        INT            NULL
);
CREATE CLUSTERED INDEX IX_OrderFulfillment_CompletedAt ON dbo.OrderFulfillment (CompletedAt);

-- See table 
SELECT * FROM dbo.OrderFulfillment;
```

**Apply Config, Secrets & Service YAMLs**
```bash
# Wait until this prints Succeeded
az aks show --resource-group $RG --name $AKS --query provisioningState -o tsv

az aks get-credentials --resource-group $RG --name $AKS

kubectl apply -f "Deployment Files/configmap.yaml"

SB_SENDER_KEY=$(az servicebus namespace authorization-rule keys list --name sender --namespace-name $SB --resource-group $RG --query primaryKey -o tsv)
SB_LISTENER_KEY=$(az servicebus namespace authorization-rule keys list --name listener --namespace-name $SB --resource-group $RG --query primaryKey -o tsv)
EH_SENDER_KEY=$(az eventhubs eventhub authorization-rule keys list -g $RG \
  --namespace-name $EH --eventhub-name order-events \
  --authorization-rule-name sender --query primaryKey -o tsv)
echo ${#EH_SENDER_KEY}        # should be ~44

# Replace placeholder with the value (full connection string with the real user and password)
COSMOS_CONN_STRING=<Placeholder>

kubectl create secret generic azure-secrets \
  --from-literal=SB_SENDER_KEY="$SB_SENDER_KEY" \
  --from-literal=SB_LISTENER_KEY="$SB_LISTENER_KEY" \
  --from-literal=COSMOS_CONN_STRING="$COSMOS_CONN_STRING" \
  --from-literal=EH_SENDER_KEY="$EH_SENDER_KEY"

# Check Values to see if populated (EH_SENDER_KEY should be ~44 bytes)
kubectl describe secret azure-secrets

for f in store-front order-service makeline-service product-service employee-service; do
  kubectl apply -f "Deployment Files/$f.yaml"
done
```

**Verify the Deployment**

```bash
kubectl get pods                
kubectl get svc                  
```
Open the store front's EXTERNAL-IP in a browser to place an order and the employee portal to fullfill it


**Create Stream Analytics Job**

Setup the analytics job
![setup](./Assets/setup.png)


Add an input (Event Hubs, hub order-events, consumer group $Default, JSON / UTF-8, shared access policy asa-listener, alias eh-input) input

![input](./Assets/input.png)

Add an output (Azure SQL Database orderanalytics, SQL authentication as sqladmin, table dbo.OrderFulfillment, alias sql-output) output

![output](./Assets/output.png)

Query to match orders completed within 60 minutes of being placed
```
WITH placed AS (
    SELECT orderid, customerid, total, itemCount, eventTime
    FROM [eh-input] TIMESTAMP BY eventTime
    WHERE eventType = 'placed'
),
completed AS (
    SELECT orderid, eventTime
    FROM [eh-input] TIMESTAMP BY eventTime
    WHERE eventType = 'completed'
)
SELECT
    placed.orderid                                         AS OrderId,
    placed.customerid                                      AS CustomerId,
    placed.eventTime                                       AS PlacedAt,
    completed.eventTime                                    AS CompletedAt,
    DATEDIFF(second, placed.eventTime, completed.eventTime) AS FulfillmentSecs,
    placed.total                                           AS OrderTotal,
    placed.itemCount                                       AS ItemCount
INTO [sql-output]
FROM placed
JOIN completed
  ON placed.orderid = completed.orderid
 AND DATEDIFF(minute, placed, completed) BETWEEN 0 AND 60
```

**Test the Analytics End to End**
```bash
docker run -it --rm mongo:7 mongosh "$COSMOS_CONN_STRING"

use orderdb
db.orders.find().pretty()
```

Check the Azure SQL Server for the results
```
SELECT OrderId, CustomerId, PlacedAt, CompletedAt, FulfillmentSecs, OrderTotal, ItemCount
FROM dbo.OrderFulfillment
ORDER BY CompletedAt;

-- Orders fulfilled per hour (UTC)
SELECT
    DATEPART(hour, CompletedAt) AS HourOfDay,
    COUNT(*)                    AS OrdersFulfilled,
    AVG(FulfillmentSecs)        AS AvgFulfillmentSecs,
    MAX(FulfillmentSecs)        AS SlowestSecs,
    SUM(OrderTotal)             AS Revenue
FROM dbo.OrderFulfillment
GROUP BY DATEPART(hour, CompletedAt)
ORDER BY HourOfDay;
```

**CI/CD (GitHub Actions)**

Each service has its own repository and workflow that builds the image, pushes it to Docker Hub and deploys only that service, using the manifest in that repo's `k8s/` folder. The same manifests are kept in [`Deployment Files/`](./Deployment%20Files/) in this repo for the initial deployment above. Each repo, adding the necessary secrets for it to push to docker hub and AKS. 


| Secret | Value |
| --- | --- |
| `DOCKERHUB_USERNAME` | Docker Hub username |
| `DOCKERHUB_TOKEN` | Docker Hub access token |
| `KUBE_CONFIG` | Output of `kubectl config view --raw --minify` for the AKS cluster |

---

## Question(s)

"How long does it take our employees to fulfill an order, and how does that change through the day?"

```sql
SELECT
    DATEPART(hour, CompletedAt) AS HourOfDay,
    COUNT(*)                    AS OrdersFulfilled,
    AVG(FulfillmentSecs)        AS AvgFulfillmentSecs,
    MAX(FulfillmentSecs)        AS SlowestSecs,
    SUM(OrderTotal)             AS Revenue
FROM dbo.OrderFulfillment
GROUP BY DATEPART(hour, CompletedAt)
ORDER BY HourOfDay;
```

Using Azure SQL Database allows the manager view the fullfillment (average, slowest) to know how the customers are being processed and if more employees need to be added

![Azure SQL Database](./Assets/table.png)

---

## Troubleshooting
- Had some errors getting the query to work in ASA
  - Was able to get it to work with AI later

## Sources
- Class Notes
- https://medium.com/@emer.kurbegovic/understanding-when-to-use-azure-event-hub-vs-service-bus-and-why-534a20317ec3
- https://azure.microsoft.com/en-us/pricing/details/kubernetes-service/
- https://azure.microsoft.com/en-us/pricing/details/cosmos-db/autoscale-provisioned/
- https://azure.microsoft.com/en-us/pricing/details/service-bus/
- https://azure.microsoft.com/en-us/pricing/details/event-hubs/
- https://azure.microsoft.com/en-us/pricing/details/ip-addresses/
- https://azure.microsoft.com/en-us/pricing/details/load-balancer/

---

## Acknowledgements
- AI helped create the `YAML` files
- AI helped create the CLI commands to create Azure services
- AI helped create tables to formulate cost