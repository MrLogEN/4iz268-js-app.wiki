# Application for course 4iz268 - Web technology

## Frontend

## Backend

### Material Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/material`         |Creates new material. New material is passed as part of the request body. |
|Get All Materials| GET | `/api/material` |Gets a list of all materials from the database. |
|Get Material | GET | `/api/material/{id}` | Gets a material by *id*. |
|Update Material | PUT | `/api/material` | Updates material's attributes. Attributes are specified in the request body. |
|Delete Material | DELETE | `/api/material/{id}` | Deletes a material specified by *id* from the database. |

### Warehouse Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/warehouse`         | Creates new warehouse from the request body. |
|Get All Warehouses| GET | `/api/warehouse` | Gets a list of all warehouses from the database. |
|Get Warehouse| GET | `/api/warehouse/{id}` | Gets a warehouse by *id*. |
|Update Warehouse| PUT | `/api/material/{id}` | Updates warehouse's attributes. Attributes are specified in the request body. |
|Delete Warehouse| DELETE | `/api/material/{id}` | Deletes a warehouse specified by *id* from the database. |

### Stock Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/stock`         | Creates new stock record from the request body. |
|Get All Warehouses| GET | `/api/stock/warehouse/{id}` | Gets all stocks assigned to specified warehouse *id*. |
|Get Stocks By Material| GET | `/api/stock/material/{id}` | Gets all stocks assigned to specified material *id*. |
|Change Quantity| PUT | `/api/stock` | Updates stock record. ID's and Quantity is specified in the request body. |
|Delete Stock| DELETE | `/api/stock` | Deletes a stock record specified in the request body (Material Id, Warehouse Id)|



## Database
### Conceptual Data Model
### Physical Data Model