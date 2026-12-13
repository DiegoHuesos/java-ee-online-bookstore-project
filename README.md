# E-Commerce Final Project

A Java EE coursework project that models an online bookstore. A SOAP order endpoint coordinates three services for warehouse inventory, payments and invoices, and shipping. The three services persist their data in a shared Apache Derby database. See the [project report](DocumentoProyectoFinal.pdf) and the [companion coursework repository](https://github.com/DiegoHuesos/SistemasDeComercioElectronico) for the smaller Java RMI and SOAP exercises.

## Architecture

```mermaid
flowchart LR
    Client["PojoTiendaOnline Java client"] -->|SOAP order| Assembly["TiendaOnline4 HTTP endpoint"]
    Assembly --> Workflow["TiendaOnline3 BPEL workflow"]
    Workflow -->|SOAP| Warehouse["WAAlmacen · Inventory"]
    Workflow -->|SOAP| Payments["WAPagos · Payments and invoices"]
    Workflow -->|SOAP| Shipping["WAEntregas · Shipping"]
    Warehouse --> DB[("Apache Derby · BDLibros")]
    Payments --> DB
    Shipping --> DB
```

[TiendaOnline4](TiendaOnline4) is the OpenESB composite application. It exposes the HTTP endpoint and packages the [TiendaOnline3](TiendaOnline3) BPEL process. BPEL defines the order of calls across services. Each service publishes a WSDL contract that describes its SOAP operations and message formats.

The workflow receives a `PedidoLibrosOperation` request and asks Payments to validate the customer. On the order path, it asks Inventory to reduce stock and calculate the total, then asks Payments to debit the balance. If the debit succeeds, Payments creates an invoice and links the books to it before Shipping creates the shipment. If the debit fails, the workflow calls Inventory to return the books to stock. It then sends an order response to the caller.

## Components and requirements

| Component | Role | Runtime or dependency |
| --- | --- | --- |
| [WAAlmacen](WAAlmacen) | Checks stock, adjusts quantities, and calculates order totals. | Java EE application server with JAX-WS, EJB, and JPA support, and the Derby datasource. |
| [WAPagos](WAPagos) | Validates customers, debits balances, and creates invoices. | Same Java EE and Derby setup. |
| [WAEntregas](WAEntregas) | Creates shipment records for invoices. | Same Java EE and Derby setup. |
| [TiendaOnline3](TiendaOnline3) and [TiendaOnline4](TiendaOnline4) | Orchestrate service calls and expose the bookstore order endpoint. | OpenESB with the BPEL Service Engine and SOAP/HTTP Binding Component, plus reachable URLs for the three deployed services. |
| [PojoTiendaOnline](PojoTiendaOnline), [Pojo_Almacen](Pojo_Almacen), [Pojo_Pagos](Pojo_Pagos), and [Pojo_Entregas](Pojo_Entregas) | Java clients for the bookstore and the individual SOAP services. | JDK 8 and JAX-WS client proxies generated from the corresponding WSDLs. |
| [SimpleRMIAutonomo_ObjServ](SimpleRMIAutonomo_ObjServ) | Companion RMI exercise with batch launchers and packaged variants. | Java, an RMI registry and the JARs used by the chosen launcher. |

## Deployment order

The repository contains legacy NetBeans projects. The sequence below follows their checked-in configuration. The complete bookstore deployment has not been verified from a clean clone.

1. Use JDK 8 and a compatible GlassFish installation for the Java EE applications. Open the projects in a NetBeans setup that supports their Java EE and OpenESB project types.
2. Start Apache Derby in network-server mode. Create the `BDLibros` database at `jdbc:derby://localhost:1527/BDLibros`, run [BDLibros.sql](BDLibros.sql) to create the schema, then run [inserts.sql](inserts.sql) to load the sample data. The three Java EE modules expect the JPA datasource `java:app/BDLibros`. Their `web/WEB-INF/glassfish-resources.xml` files define the corresponding JDBC resources.
3. Deploy the three Java EE web modules to GlassFish. The checked-in SOAP contracts expect `http://localhost:8080/WAAlmacen/WSAlmacen?WSDL`, `http://localhost:8080/WAPagos/WSPagos?WSDL`, and `http://localhost:8080/WAEntregas/WSEntregas?WSDL`. If the server host or port differs, update the service references and bindings.
4. Build the BPEL module and deploy the `TiendaOnline4` composite application to OpenESB. Check the deployed order endpoint and generate or refresh the Java client's proxy from its WSDL before submitting an order.
