# CST8913-Lab3 - Advanced Concept
### SANDRA ROCHELLE NYABENG MINEME
### 041268641

## Section 1: On-Premises Solution Design
### Scenario:
A mid-sized retail company currently runs a traditional on-premises solution consisting of:

- Web Application (Monolithic) hosted on physical servers.
- Backend database on an SQL server.
- File storage using a local file system.
- Basic networking handled by company-operated routers and firewalls.
- email services for client notification 

![ON-PREMISES ARCHITECTURE](on-premises-architectures.png)
*Figure 1 : on-premises architecture*

the company's on-premises architecture consists of monolithic web application hosted on physical servers, supported by a dedicated SQL database server for transactional data and a local file storage for application assets and documents. A firewall secure all the traffic from the clients devices. An email server handles outbound notifications to customers. All components are tightly coupled, running within the company's data center.

Component that should migrate :
- Web server would fit into PaaS 
- SQL Database Server would fit into PaaS 
- Local File Storage would fit into PaaS 
- Networking (Routers and firewalls) would fit into IaaS+Cloud Native Services
- Email Services would fit into SaaS 

## Section 2: Migration Strategies
- Web Application → PaaS -replatform : Deploy on Azure App Service for easier scaling and patching. externalize configs, integrate with managed DB and blob storage.
- Database → PaaS : Use Database migration service to replicate schema and data to Azure SQL Database.
- File Storage → PaaS :Use Azure Blob Storage, update application to reference Blob Storage URLs
- Networking → Cloud-native networking: Design a Virtual Network with subnets for application, database and file services, replace physical firewalls with Azure Firewall+NSGs. Use Azure Front Door for load balancing and https termination.
- email service → SaaS : Use Sendgrid available on Azure Marketplace. update app SMTP settings to use the SaaS provider's endpoint with API keys

### Migration Plan : Replatforming

- Step 0 : Plan, Discovery and security
- Step 1: Modify the code to get all the benefits of cloud. Externalize all secrets and configs.
- Step 2: Networking- Build VPC/VNet, subnets, routes tables, peering and firewall rules
- Step 3 : Migrate the database to PaaS with replication.
- Step 4 :App rehosting- Initially run the application in IaaS VMs to reduce code changes.
- Step 5 :Move to PaaS app Service, implement autoscaling, health checks.
- Step 6: Switch to SaaS email with Sendgrid.
- Step 7 : Implement automated backups, cost optimization, application update, network update.