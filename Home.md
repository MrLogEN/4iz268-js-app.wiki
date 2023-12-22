# Application for course 4iz268 - Web technology

## Frontend

## Backend

### Employee Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/employee`         |Creates new employee. New employee is passed as part of the request body. |
|Get All Employees| GET | `/api/employee` |Gets a list of all employees. |
|Get Employee | GET | `/api/employee/employeeId` | Gets an employee by *employeeId*. |
|Update Employee | PUT | `/api/employee` | Updates employee's attributes. Attributes are specified in the request body. |
|Delete Employee | DELETE | `/api/employee/employeeId` | Deletes an employee specified by *employeeId* from the database. |

### Material Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/material`         |Creates new material. New material is passed as part of the request body. |
|Get All Materials| GET | `/api/material` |Gets a list of all materials from the database. |
|Get Material | GET | `/api/material/materialId` | Gets a material by *materialId*. |
|Update Material | PUT | `/api/material` | Updates material's attributes. Attributes are specified in the request body. |
|Delete Material | DELETE | `/api/material/materialId` | Deletes a material specified by *materialId* from the database. |

### Partner Endpoints

|Action     |Type    |Endpoint                    |Description         |
|-----------|--------|------------------------|--------------------|
|Create     |POST    |`/api/partner`         |Creates new partner record. New partner is passed as part of the request body. |
|Get All Partner| GET | `/api/partner` |Gets a list of all partners from the database. |
|Get Partner | GET | `/api/partner/partnerId` | Gets a partner by his *partnerId*. |
|Update Partner | PUT | `/api/partner` | Updates partner's attributes. Attributes are specified in the request body. |
|Delete Partner | DELETE | `/api/partner/partnerId` | Deletes a partner specified by *partnerId* from the database. |

## Database
### Conceptual Data Model
### Physical Data Model