## Microservices on Azure

[Microservice applications are composed of small, independently versioned, and scalable customer-focused services that communicate with each other over standard protocols with well-defined interfaces.](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-overview-microservices)

### [Service Fabric](https://docs.microsoft.com/en-us/azure/service-fabric/service-fabric-technical-overview) as a microservices platform
Azure Service Fabric emerged from a transition by Microsoft from delivering box products, which were typically monolithic in style, to delivering services. The experience of building and operating large services, such as Azure SQL Database and Azure DocumentDB, shaped Service Fabric. The platform evolved over time as more and more services adopted it. Importantly, Service Fabric had to run not only in Azure but also in standalone Windows Server deployments.

The aim of Service Fabric is to solve the hard problems of building and running a service and utilize infrastructure resources efficiently, so that teams can solve business problems using a microservices approach.

Service Fabric provides two broad areas to help you build applications that use a microservices approach:

* A platform that provides system services to deploy, upgrade, detect, and restart failed services, discover service location, manage state, and monitor health. These system services in effect enable many of the characteristics of microservices previously described.
* Programming APIs, or frameworks, to help you build applications as microservices: reliable actors and reliable services. Of course, you can choose any code to build your microservice. But these APIs make the job more straightforward, and they integrate with the platform at a deeper level. This way, for example, you can get health and diagnostics information, or you can take advantage of built-in high availability.

Service Fabric is agnostic on how you build your service, and you can use any technology.However, it does provide built-in programming APIs that make it easier to build microservices.

## Azure SQL

[Azure SQL Database Transact-SQL differences](https://docs.microsoft.com/en-us/azure/sql-database/sql-database-transact-sql-information)

[Great article about migration to Azure SQL](http://itproguru.com/expert/2015/03/how-to-move-or-migrate-sql-server-workload-to-azure-sql-database-cloud-services-or-azure-vm-all-version-of-sql-server-step-by-step/)

## Azure AD

* [What is Azure Active Directory?](https://docs.microsoft.com/en-us/azure/active-directory/active-directory-whatis)
* [Windows Azure Active Directory vs. Windows Server Active Directory](http://windowsitpro.com/identity-management/windows-azure-active-directory-vs-windows-server-active-directory)
* [Connect Active Directory with Azure Active Directory](https://docs.microsoft.com/en-us/azure/active-directory/connect/active-directory-aadconnect)
* [How to migrate existing OU - Structure to new Azure AD](http://stackoverflow.com/questions/40468428/how-to-migrate-existing-ou-structure-to-new-azure-ad)

## [IaaS & PaaS & SaaS](http://robertgreiner.com/2014/03/windows-azure-iaas-paas-saas-overview/)