#  Travel Administration System

A **Travel Administration System** built with **ASP.NET MVC 5** to manage tours and contact requests with **role-based authentication and authorization**.

This project demonstrates a complete MVC architecture including **ASP.NET Identity**, **Entity Framework**, and CRUD operations.

---

##  Features

###  User Features
- User registration and login (ASP.NET Identity)
- View tour list and tour details
- Access payment simulation page (**authorized users only**)

###  Admin Features
- Admin-only access to management panels
- Full CRUD operations for **Tours**
- Full CRUD operations for **Contacts**

###  Authentication & Authorization
- Cookie-based authentication (OWIN)
- Role-based authorization (`Admin`, `User`)

---

## ️ Technologies Used
- **ASP.NET MVC 5**
- **.NET Framework 4.7.2**
- **Entity Framework 6**
- **ASP.NET Identity**
- **SQL Server LocalDB**
- **Razor Views**
- **Bootstrap / jQuery**

---

##  Project Structure (MVC)

- **Controllers**: Handles HTTP requests and application flow  
- **Models**: Contains entities such as `Tour`, `Contact`, `Payment`  
- **Views**: UI layer built with Razor pages  
- **Data**: Entity Framework `DbContext` and database operations  

---

##  User Roles

| Role  | Permissions |
|------|------------|
| User | View tours, view tour details, access payment page |
| Admin | Manage tours, manage contacts, administrative access |

---

##  Payment Module (Simulation)

>  **Note:**  
The payment feature is **for demonstration only**.  
No real payment provider integration exists and no sensitive data should be stored.

---