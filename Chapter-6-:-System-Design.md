Software design sits at the technical kernel of the software engineering process and is applied regardless of the development paradigm and area of application. Design is the first step in the development phase for any engineered product or system. The designer’s goal is to produce a model or representation of an entity that will later be built. Beginning, once system requirements have been specified and analyzed, system design is the first of the three technical activities - design, code, and test that are required to build and verify software.  



***

### System Workflow

![image](https://github.com/user-attachments/assets/2258a44c-aa5c-4e9a-aac4-573d347a4b39)


***

### ER Diagrams

The relation within the system is structured through a conceptual ER-Diagram, which not only specifies the existential entities but also the standard relations through which the system exists and the cardinalities that are necessary for the system state to continue.

The Entity Relationship Diagram (ERD) depicts the relationship between the data objects. The ERD is the notation that is used to conduct the date modeling activity. The attributes of each data object noted in the ERD can be described a data object descriptions.

The set of primary components that are identified by the ERD is:
* Data object  	
* Relationships
* Attributes	
* Various types of indicators.

The primary purpose of the ERD is to represent data objects and their relationships.

![image](https://github.com/user-attachments/assets/5d40c0f7-10cc-4884-884e-2bda3e69618e)

An open rectangle is a data store, data at rest, or a temporary repository of data.

![image](https://github.com/user-attachments/assets/9b476a2f-6b46-4549-a7b8-a3bebccb1b20)


***

### Data Flow Diagrams (DFD)
RULES GOVERNING THE DFD’S

PROCESS
1) No process can have only outputs.
2) No process can have only inputs.  If an object has only inputs, then it must be a sink.
3) A process has a verb phrase label.

DATA STORE
1) Data cannot move directly from one data store to another data store, a process must move data.
2) Data cannot move directly from an outside source to a data store; a process, which receives, must move data from the source and place the data into the data store
3) A data store has a noun phrase label.

SOURCE OR SINK

The origin and /or destination of data.

1) Data cannot move direly from a source to a sink; it must be moved by a process
2) A source and /or sink has a noun phrase

DATA FLOW
1) A Data Flow has only one direction of flow between symbols.  It may flow in both directions between a process and a data store to show a read before an update.  The latter is usually indicated, however, by two separate arrows since these happen at different times.
2) A join in DFD means that exactly the same data comes from any of two or more different processes data store or sink to a common location.
3) A data flow cannot go directly back to the same process it leads.  There must be at least one other process that handles the data flow produce some other data flow returns the original data into the beginning process.
4) A Data flow to a data store means update (delete or change).
5) A data Flow from a data store means to retrieve or use.

A data flow has a noun phrase label. More than one data flow noun phrase can appear on a single arrow as long as all of the flows on the same arrow move together as one package. 

![image](https://github.com/user-attachments/assets/438427c6-3f49-41a4-970c-07ba9d656cf5)

***

### UML Diagrams - Unified Modeling Language Diagrams

The Unified Modeling Language allows the software engineer to express an analysis model using the modeling notation that is governed by a set of syntactic, semantic, and pragmatic rules. A UML system is represented using five different views that describe the system from distinctly different perspectives. Each view is defined by a set of diagrams, which is as follows.

User Model View
* This view represents the system from the user's perspective.
* The analysis representation describes a usage scenario from the end-users' perspective.

Structural model view
* In this model, the data and functionality are derived from inside the system.
* This model views the static structures.

Behavioral Model View
* It represents the dynamic of behavior as parts of the system, depicting the interactions of collection between various structural elements described in the user model and structural model view.

Implementation Model View
* In this, the structural and behavioral aspects of the system are represented as they are to be built.

Environmental Model View
* In this the structural and behavioral aspects of the environment in which the system is to be implemented are represented.


UML is specifically constructed through two different domains, which are
* UML Analysis modeling, which focuses on the user model and structural model views of the system
* UML design modeling, which focuses on behavioral modeling, implementation modeling, and environmental model views.

UML DIAGRAMS
Every complex system is best approached through a small set of nearly independent views of a model; no single viewer is sufficient. Every model may be expressed at different levels of fidelity. The best models are connected to reality. The UML defines the following graphical diagrams.

1. Class diagram
2. Object diagram
3. Use-case diagram
4. Behavior diagrams
5. Interaction diagram
6. Sequence diagram
7. Collaboration diagram
8. Activity diagram


***


USE CASE DESIGN: 

![image](https://github.com/user-attachments/assets/fc47473a-bb12-41ae-9db1-4b0f3aea48ea)

![image](https://github.com/user-attachments/assets/de1b8be3-2304-42d2-9db4-9340b9586d88)

![image](https://github.com/user-attachments/assets/a184d147-86e2-40fb-8a89-d8b3120d43d4)

![image](https://github.com/user-attachments/assets/59d58e8c-c05b-4b2b-9448-a739ad387123)

![image](https://github.com/user-attachments/assets/d233572a-91cd-4021-825c-7feca5d7d625)

Use Case Sequence Diagrams

![image](https://github.com/user-attachments/assets/04be5467-9542-4bbe-b7cb-cd1901eb193a)

(Fig. 1.1) – Searching Categories

![image](https://github.com/user-attachments/assets/06e61fa1-dcc0-44aa-9d59-c34855f23d6c)

(Fig. 1.2) – Searching Products List

![image](https://github.com/user-attachments/assets/8ae2e3df-77f6-4d85-abed-50d58262f2d1)

Fig. 1.3 – User Registration

![image](https://github.com/user-attachments/assets/89a07098-33d4-4537-a50b-294a9fd5c0e7)

Fig. 1.4 – Product Purchase Process

![image](https://github.com/user-attachments/assets/2139733b-9ee6-4227-ad57-a22d73c52dc3)

Fig. 1.5 - Order Management


***

### DATA DICTIONARY

After carefully understanding the requirements of the client the the entire data storage requirements are divided into tables. The below tables are normalized to avoid any anomalies during the course of data entry.

Table: tblAddress

![image](https://github.com/user-attachments/assets/c7ef2b73-321c-415f-81f8-87158d15af94)

Table: tblAdminMenu

![image](https://github.com/user-attachments/assets/09f23b93-a49c-4611-aca9-f5b8210551ce)

Table: tblAttributes

![image](https://github.com/user-attachments/assets/d02e4660-aee7-4b49-8c3c-2feb7b775ddd)

Table: tblBrands

![image](https://github.com/user-attachments/assets/bcc3e42b-d65f-41a3-96c3-9a7d15e69fc0)

Table: tblCategories

![image](https://github.com/user-attachments/assets/22d39721-8551-4642-8c61-5d9d7f2a0e4f)

Table: tblCity

![image](https://github.com/user-attachments/assets/9daa73ab-d2c7-4556-8cc7-ac4ea40872f6)

Table:tblCountry

![image](https://github.com/user-attachments/assets/7b7b8c47-efa7-4274-a39d-862642a1e1b4)

Table:tblCustomer

![image](https://github.com/user-attachments/assets/22d0bc7e-7cb1-412f-8e00-d2fb03cd7c48)

Table: tblFeaturedProducts

![image](https://github.com/user-attachments/assets/3ac86333-b373-4561-8ede-54efe56a120e)

Table: tblHintQuestion

![image](https://github.com/user-attachments/assets/c1ee4f19-74a8-450d-ac8e-2f8b5422017f)

Table: tblHotSellingProducts

![image](https://github.com/user-attachments/assets/d679acc3-b5e8-43a3-a761-afff72c9d6d5)

Table: tblNewlyAddedProducts

![image](https://github.com/user-attachments/assets/f9ed106b-88a4-4d35-95a1-5bebf8258870)

Table: tblOfferedProducts

![image](https://github.com/user-attachments/assets/9450623a-aad2-4bd7-a897-a6ea0783cf83)

Table: tblOrderDetails

![image](https://github.com/user-attachments/assets/170f5ae6-d8a2-4025-9e3b-1cc342b18ab0)

Table: tblOrders

![image](https://github.com/user-attachments/assets/e6afa4e8-e36e-4931-b4be-fb7d5fc2724a)

Table: tblOrderStatus

![image](https://github.com/user-attachments/assets/b733eb48-c940-48d9-ab39-4e97cecd0dd4)

Table: tblPageContent

![image](https://github.com/user-attachments/assets/d5e30930-f881-4545-a90c-d90a6d8a3738)

Table: tblPostageCalculator

![image](https://github.com/user-attachments/assets/f7425c29-2c01-408f-89f6-26b7366ec704)

Table: tblProductsAdditionalPrice

![image](https://github.com/user-attachments/assets/f7a85bd1-a727-4bd5-b406-6d31549c0f90)

Table: tblProducts

![image](https://github.com/user-attachments/assets/e83a231a-927c-4b7b-b91c-2c18a7338974)

Table: tblProductAttribute

![image](https://github.com/user-attachments/assets/afaadadc-e5d5-4fef-9190-2a3e0ed420c9)

Table: tblProductImages

![image](https://github.com/user-attachments/assets/44e21d04-09c9-4e47-9e52-f408455cb4ca)

Table: tblProductRating

![image](https://github.com/user-attachments/assets/fcb5163a-cf72-428f-a27e-e4fdfe727404)

Table: tblShoppingCart

![image](https://github.com/user-attachments/assets/77db9560-63b3-41c8-9a2f-d323c70b5492)

Table: tblState

![image](https://github.com/user-attachments/assets/7bdb41d3-d86c-4a3a-9a84-77078c0e6ae7)

Table: tblUpComingProducts

![image](https://github.com/user-attachments/assets/b04cc9da-8cb2-43f5-8fcf-bc8812b3c6b7)

Table:tblUser

![image](https://github.com/user-attachments/assets/4c06f687-023b-49ce-b307-77682e9e5ab0)

Table:tblWishList

![image](https://github.com/user-attachments/assets/1219ac71-4064-4cca-831b-4c1ccd003e80)























