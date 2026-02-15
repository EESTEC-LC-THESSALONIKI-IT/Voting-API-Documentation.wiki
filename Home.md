## Voting App Technical Requirements
### 1. Introduction
 When developing a web service of this scale the challenge isn't just to avoid syntax and runtime errors, it's organizing the directories in a way that is easy to maintain by the developers after you. 
 This guide provides a structured approach to creating and mainting the API for the LC.

### 2. Document Structure Overview
- Executive Summary
- System Architecture
- API Organization & Structure
- Functional Requirements 
- Non-functional Requirement
- Data Model & Schema
- Authentication & Authorization
- Error Handling & Status Codes
- Testing Requirements
- Integration Requirements
- Deployment & Operations
- Appendices 

### 3. Executive Summary
**Purpose:**
The problem this API solves for the LC is the need for a robust and secure voting Web App. The primary consumers are the members of the Board and thee Supervisory Board as well as the LC's members that are allowed to vote during General Meetings.  

**Scope & Scale:**
The number of endpoints is estimated around: 100. *API VESRIONING STRATEGY NOT DECIDED YET.*

### 4. System Archritecture
**High Level Architecture:**
API type REST. Monolithic Structure (One Database, one API). The monolithic structures in our case benefits the team immensely because it reduces the need for complex DevOps (Developement Operation Teams). The layers of the API are (Entity, Repository -> Service -> Controller, Validator, Authentication).

**Component Diagram:**
*TO ADD ER(ENTITY RELATIONS) DIAGRAM*

**Technology Stack:**
- Java EE (Enterprise Edition), Spring Boot, JPA (Hibernate), Spring Security (JWT)
- SQL, MySQL DBMS (DataBase Management System) _for local environment_
- HTTP requests, HTTP sessions
- *CLOUD INFRASTRUCTURE TO BE DECIDED*

### 5. API Organization & Structure
```
main /
| controllers/
| services/
| repositories/
| entities/
| config/
| exceptions/
| enums/
| DTOs/
```
**Naming Conventions & Rules:**
- Camel Case: ``` thisIsAClass.java ```
- Controllers: ```usercontroller.java``` etc
- Services: ```userService.java``` etc
- DTOs(Data Transfer Objects): ```helloDTO.java``` etc


