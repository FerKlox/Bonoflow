# Bonoflow

Bonoflow is a project developed for the efficient management and administration of bond workflows. This repository contains the backend and frontend of an application designed to facilitate the handling of bonds, allowing operations such as creation, tracking, and validation.

## Main Features

- **Bond Management:** Create, edit, and delete bonds.
- **Custom Workflows:** Configure different stages in the bond flow.
- **RESTful API:** Interface for integration with other systems.

## Technologies Used

- **Main Language:** TypeScript (Frontend), Java (Backend)
- **Frontend Framework:** Angular (CLI v20+)
- **Backend Framework:** Spring Boot (Java)
- **Database:** JPA (commonly used with PostgreSQL or MySQL, check your configuration)
- **Other services:** Firebase (for storage and authentication)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/FerKlox/Bonoflow.git
   ```

2. Install dependencies for the frontend:

   ```bash
   cd Frontend
   npm install
   ```

3. Install dependencies for the backend:

   ```bash
   cd Backend
   mvn install
   ```

4. To run the frontend development server:

   ```bash
   ng serve
   # Then open http://localhost:4200 in your browser
   ```

5. To run the backend server:

   ```bash
   # Assuming Maven is used
   mvn spring-boot:run
   # The backend will be available on http://localhost:8080 by default
   ```
## Author

Developed by [FerKlox](https://github.com/FerKlox).

---
