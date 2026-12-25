# Job & Application Tracker - System Architecture

## 1. Requirement Analysis

### Users
- **Candidate:** Job dekh sakta hai, Apply kar sakta hai, Apni application ka status dekh sakta hai
- **Employer:** Job post kar sakta hai, Applications dekh sakta hai, Accept / Reject kar sakta hai
- **Admin:** Sab users aur jobs ko control kar sakta hai

### Main Features
- Register / Login
- Job Post karna aur dekhna
- Job par Apply karna
- Application ka status track karna
- Search aur Filter

## 2. Database Design (ERD)

### Tables
- **users:** id, name, email, password, role (candidate, employer, admin)
- **companies:** id, user_id, company_name, description
- **jobs:** id, company_id, title, description, location, salary, deadline
- **applications:** id, job_id, user_id, resume, status, created_at
- **skills:** id, name

### Relations
- Ek User ke paas Ek Company ho sakti hai
- Ek Company ki Bohat sari Jobs ho sakti hain
- Ek Job par Bohat sari Applications aa sakti hain
- Ek Candidate Bohat sari Jobs par Apply kar sakta hai

## 3. System Architecture Overview

User (Browser) -> Laravel Routes -> Controller -> Model -> Database (MySQL)
Database se data wapas aata hai -> View (Blade) -> User ko dikhta hai

- **Frontend:** Blade, HTML, CSS, JavaScript
- **Backend:** Laravel (PHP)
- **Database:** MySQL
- **Auth:** Laravel Breeze / Auth

## 4. Implementation Plan - 6 Weeks

- **Week 1:** Project Setup, Auth, Database Design
- **Week 2:** Jobs CRUD - Job Post, Edit, Delete
- **Week 3:** Apply System - Candidate Apply karega
- **Week 4:** Admin Panel aur Status Tracking
- **Week 5:** Search, Filter, Resume Upload
- **Week 6:** Testing, Final Polish aur Deployment
