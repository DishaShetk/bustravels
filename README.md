# Bus Travel Booking Management System

## 1. Project Overview

The **Bus Travel Booking Management System** is a web-based application
developed using Java and Spring Boot. It provides a user-friendly
interface to book bus tickets, manage existing bookings, select seats,
view ticket details, and generate booking reports.

The application automatically displays the bus number and ticket fare
based on the selected source and destination when a supported route is
available.

**Live Application:**\
https://bustravels-production.up.railway.app/

**GitHub Repository:**\
https://github.com/DishaShetK/bustravels

## 2. Features

-   Dashboard displaying total bookings, total fare collected, and
    today's travel count.
-   Book new bus tickets by entering passenger details.
-   Source and destination selection using dropdown lists.
-   Automatic bus number and ticket fare based on the selected route.
-   Support for multiple predefined routes and their return journeys.
-   Bus seat layout with 50 seats.
-   Display available, selected, and already-booked seats.
-   Prevent selection of the same city as both source and destination.
-   Prevent booking a seat that is already reserved for the same bus and
    travel date.
-   View all booking records.
-   Search bookings by passenger name.
-   Pagination for the bookings list.
-   Update existing ticket details.
-   Cancel bookings with a confirmation dialog.
-   View ticket details.
-   Print and download bus tickets.
-   Generate route-wise booking reports.
-   Generate date-wise booking reports.
-   Generate passenger-wise booking reports.
-   Automatic capitalization of the first letter of each word in the
    passenger name.
-   Responsive interface for different screen sizes.

## 3. Technologies Used

  Technology          Purpose
  ------------------- -----------------------------------------------
  Java 17             Programming language
  Spring Boot 3.2.5   Backend framework
  Spring Web          REST API development
  Spring Data JPA     Database operations
  Hibernate           Object-relational mapping
  MySQL               Database storage in the current GitHub source
  HTML5               Web page structure
  CSS3                Styling
  Bootstrap 5.3.3     Responsive user interface
  Bootstrap Icons     Interface icons
  JavaScript          Frontend functionality and validation
  Fetch API           Communication between frontend and backend
  Maven               Dependency management and project build
  Docker              Containerization
  Railway             Cloud deployment
  GitHub              Source code hosting

## 4. Project Structure

``` text
bustravels/
│
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── busbooking/
│       │           ├── controller/
│       │           ├── dto/
│       │           ├── entity/
│       │           ├── exception/
│       │           ├── repository/
│       │           ├── service/
│       │           └── BusTravelBookingApplication.java
│       │
│       └── resources/
│           ├── static/
│           │   ├── index.html
│           │   ├── css/
│           │   │   └── style.css
│           │   └── js/
│           │       └── app.js
│           │
│           └── application.properties
│
├── Dockerfile
├── pom.xml
└── README.md
```

## 5. Installation and Setup

### Requirements

-   Java Development Kit (JDK) 17
-   Eclipse IDE or IntelliJ IDEA
-   Maven
-   MySQL Server
-   Git

### Steps to Run the Project

1.  Clone the GitHub repository:

``` bash
git clone https://github.com/DishaShetK/bustravels.git
```

2.  Open the project folder:

``` bash
cd bustravels
```

3.  Import the project into Eclipse:
    -   Select **File → Import**.
    -   Choose **Maven → Existing Maven Projects**.
    -   Browse and select the project folder.
    -   Click **Finish** and wait for Maven dependencies to download.
4.  Create the MySQL database:

``` sql
CREATE DATABASE bus_travel_db;
```

5.  Configure the database connection in:

``` text
src/main/resources/application.properties
```

6.  Build the project:

``` bash
mvn clean package
```

7.  Run the Spring Boot application:

``` bash
mvn spring-boot:run
```

Alternatively, run the main class:

``` text
BusTravelBookingApplication.java
```

using **Run As → Java Application** in Eclipse.

8.  Open the application in a browser:

``` text
http://localhost:8080/
```

## 6. Database Configuration

The current GitHub source code is configured to use **MySQL** with
Spring Data JPA and Hibernate.

**Database Details:**

-   Database: MySQL
-   Database name: `bus_travel_db`
-   JDBC driver: `com.mysql.cj.jdbc.Driver`
-   Default local username in the example configuration: `root`
-   Hibernate table management: `update`

The database connection is configured in:

``` text
src/main/resources/application.properties
```

Example local configuration:

``` properties
server.port=8080

spring.datasource.url=jdbc:mysql://localhost:3306/bus_travel_db?createDatabaseIfNotExist=true&useSSL=false&allowPublicKeyRetrieval=true&serverTimezone=UTC
spring.datasource.username=root
spring.datasource.password=YOUR_MYSQL_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.format_sql=true
```

Replace `YOUR_MYSQL_PASSWORD` with your local MySQL password. Do not
commit real database passwords or other secrets to GitHub.

Hibernate creates or updates the database table based on the JPA entity
mapping. The booking entity uses the `BusBookings` table and enforces a
unique combination of bus number, travel date, and seat number.

**Important:** The current committed `pom.xml` and
`application.properties` use MySQL. If you later switch the project to
H2, update the Maven dependency and database properties before changing
this section of the README.

## 7. REST API Endpoints

**Base URL:**

``` text
/api/v1/bus-bookings
```

  -------------------------------------------------------------------------------------------------------------------------
  HTTP Method             Endpoint                                                                  Description
  ----------------------- ------------------------------------------------------------------------- -----------------------
  POST                    `/api/v1/bus-bookings`                                                    Add a new bus booking

  GET                     `/api/v1/bus-bookings`                                                    Retrieve all bookings

  GET                     `/api/v1/bus-bookings/{id}`                                               Retrieve a booking by
                                                                                                    ID

  PUT                     `/api/v1/bus-bookings/{id}`                                               Update an existing
                                                                                                    booking

  DELETE                  `/api/v1/bus-bookings/{id}`                                               Cancel a booking

  GET                     `/api/v1/bus-bookings/reports/route?source={source}&dest={destination}`   Generate a route-wise
                                                                                                    report

  GET                     `/api/v1/bus-bookings/reports/date?travelDate=YYYY-MM-DD`                 Generate a date-wise
                                                                                                    report

  GET                     `/api/v1/bus-bookings/reports/passenger?passengerName={name}`             Generate a
                                                                                                    passenger-wise report
  -------------------------------------------------------------------------------------------------------------------------

### Example: Add a New Booking

**Request:**

``` http
POST /api/v1/bus-bookings
Content-Type: application/json
```

**Example JSON body:**

``` json
{
  "passengerName": "Asha Rao",
  "busNumber": "KA-09-1101",
  "source": "Bengaluru",
  "destination": "Mysuru",
  "travelDate": "2026-12-20",
  "seatNumber": 12,
  "ticketFare": 250.00
}
```

The API returns the created booking details with HTTP status
`201 Created`.

### Example: View All Bookings

``` http
GET /api/v1/bus-bookings
```

### Example: View a Booking by ID

``` http
GET /api/v1/bus-bookings/1
```

### Example: Update a Booking

``` http
PUT /api/v1/bus-bookings/1
Content-Type: application/json
```

### Example: Cancel a Booking

``` http
DELETE /api/v1/bus-bookings/1
```

### Example: Generate Reports

**Route-wise report:**

``` http
GET /api/v1/bus-bookings/reports/route?source=Bengaluru&dest=Mysuru
```

**Date-wise report:**

``` http
GET /api/v1/bus-bookings/reports/date?travelDate=2026-12-20
```

**Passenger-wise report:**

``` http
GET /api/v1/bus-bookings/reports/passenger?passengerName=Asha%20Rao
```

## 8. Cloud Deployment

The application is deployed on **Railway**.

**Live Application:**\
https://bustravels-production.up.railway.app/

### Deployment Steps

1.  Push the project source code to GitHub.
2.  Create a new project in Railway.
3.  Select **Deploy from GitHub Repo**.
4.  Connect the `bustravels` repository.
5.  Railway builds the application using the Dockerfile available in the
    root directory.
6.  Configure the required database connection and credentials for the
    cloud environment.
7.  Ensure the Spring Boot application listens on the port provided by
    the hosting platform.
8.  Generate or use the Railway public domain to access the application.

### Docker Commands

Build the Docker image:

``` bash
docker build -t bus-booking .
```

Run the Docker container locally:

``` bash
docker run -p 8080:8080 bus-booking
```

Open the application:

``` text
http://localhost:8080/
```

### Deployment Notes

-   The deployed application needs a database that is reachable from
    Railway.
-   Do not use `localhost` as the database host in cloud deployment
    configuration.
-   Keep database credentials in environment variables or secure service
    settings.
-   Use persistent or managed database storage to retain booking records
    across deployments.
-   Check Railway deployment logs if the service fails to start.

## 9. Application Usage

1.  Open the Bus Travel Booking Management System.
2.  Use the dashboard to view booking and fare summaries.
3.  Select **Book Ticket**.
4.  Enter the passenger name.
5.  Choose the source and destination from the dropdown lists.
6.  The matching bus number and ticket fare are filled automatically for
    supported routes.
7.  Select the travel date.
8.  Click **Choose** to open the bus seat layout.
9.  Select an available seat and confirm it.
10. Click **Book Ticket** to save the booking.
11. View the generated ticket and print or download it.
12. Open **View Bookings** to search, edit, cancel, or view tickets.
13. Open **Reports** to generate route-wise, date-wise, or
    passenger-wise reports.

## 10. Project Information

-   **Project Name:** Bus Travel Booking Management System
-   **Project Type:** Java Full-Stack Web Application
-   **Backend:** Java and Spring Boot
-   **Frontend:** HTML, CSS, Bootstrap, and JavaScript
-   **Database:** MySQL
-   **Deployment Platform:** Railway
-   **Source Code:** https://github.com/DishaShetK/bustravels
-   **Live Application:** https://bustravels-production.up.railway.app/

This project is developed as an academic mini project.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/fd32442d-806c-47e3-87e4-a3cacbe12345" />
<img width="1917" height="1077" alt="image" src="https://github.com/user-attachments/assets/93b27734-03e9-4a43-839b-6ab235727fd2" />


<img width="1821" height="1037" alt="image" src="https://github.com/user-attachments/assets/98a7b3c6-639c-4369-b83e-31d628eef8d5" />

