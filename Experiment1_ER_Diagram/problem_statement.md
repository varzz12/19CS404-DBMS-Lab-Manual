# ER Diagram Workshop – Submission Template

## Objective
To understand and apply ER modeling concepts by creating ER diagrams for real-world applications.

## Purpose
Gain hands-on experience in designing ER diagrams that represent database structure including entities, relationships, attributes, and constraints.

---

# Scenario A: City Fitness Club Management

**Business Context:**  
FlexiFit Gym wants a database to manage its members, trainers, and fitness programs.

**Requirements:**  
- Members register with name, membership type, and start date.  
- Each member can join multiple programs (Yoga, Zumba, Weight Training).  
- Trainers assigned to programs; a program may have multiple trainers.  
- Members may book personal training sessions with trainers.  
- Attendance recorded for each session.  
- Payments tracked for memberships and sessions.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="1021" height="691" alt="screenshot 1" src="https://github.com/user-attachments/assets/e7591342-a60c-4f9a-b9b2-66c9c6665be9" />


### Entities and Attributes

<img width="1351" height="366" alt="Screenshot 2026-12-08 103704" src="https://github.com/user-attachments/assets/32d8d940-09ec-471e-88f5-7ca4f891e775" />

### Relationships and Constraints
<img width="1166" height="407" alt="Screenshot 2026-12-08 103715" src="https://github.com/user-attachments/assets/70f8714e-d5b0-437c-9839-38c024121299" />


### Assumptions
- A member can join multiple programs.
- Trainers can be assigned to multiple programs.
- Personal training sessions always involve one trainer and one member.

---

# Scenario B: City Library Event & Book Lending System

**Business Context:**  
The Central Library wants to manage book lending and cultural events.

**Requirements:**  
- Members borrow books, with loan and return dates tracked.  
- Each book has title, author, and category.  
- Library organizes events; members can register.  
- Each event has one or more speakers/authors.  
- Rooms are booked for events and study.  
- Overdue fines apply for late returns.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="891" height="921" alt="screenhot 2" src="https://github.com/user-attachments/assets/4d17ac03-f101-4bbd-b617-06fd94c24cd0" />


### Entities and Attributes
<img width="1226" height="410" alt="Screenshot 2026-12-08 103946" src="https://github.com/user-attachments/assets/ed213033-3b25-4834-9232-6b4fe2669d71" />



### Relationships and Constraints
<img width="1205" height="360" alt="Screenshot 2026-12-08 104001" src="https://github.com/user-attachments/assets/05aa86a5-26e0-4d57-b8bd-e4bb8b7f3a4c" />



### Assumptions
A member can borrow multiple books, but each loan entry is for one book at a time.
FineAmount is calculated separately and stored in the Loan entity.
A room can host many events but an event can take place in only one room.
---

# Scenario C: Restaurant Table Reservation & Ordering

**Business Context:**  
A popular restaurant wants to manage reservations, orders, and billing.

**Requirements:**  
- Customers can reserve tables or walk in.  
- Each reservation includes date, time, and number of guests.  
- Customers place food orders linked to reservations.  
- Each order contains multiple dishes; dishes belong to categories (starter, main, dessert).  
- Bills generated per reservation, including food and service charges.  
- Waiters assigned to serve reservations.

### ER Diagram:
*Paste or attach your diagram here*  
<img width="1032" height="692" alt="screenshot 3" src="https://github.com/user-attachments/assets/df646e6e-7e29-43f3-8324-20bd1ad799b1" />


### Entities and Attributes
<img width="1283" height="408" alt="Screenshot 2026-12-08 104258" src="https://github.com/user-attachments/assets/30285e92-c1bd-434e-b41a-c6cb31584de8" />



### Relationships and Constraints
<img width="1007" height="372" alt="Screenshot 2026-12-08 104316" src="https://github.com/user-attachments/assets/dc856b7f-3c63-4ab7-a805-060286d46538" />


### Assumptions
A customer may or may not make a reservation before ordering.
Each order contains one dish per entry (multiple dishes = multiple order entries).
Billing is done per reservation, not per individual order.
A waiter can serve multiple orders but an order is handled by exactly one waiter.

---

## Instructions for Students

1. Complete **all three scenarios** (A, B, C).  
2. Identify entities, relationships, and attributes for each.  
3. Draw ER diagrams using **draw.io / diagrams.net** or hand-drawn & scanned.  
4. Fill in all tables and assumptions for each scenario.  
5. Export the completed Markdown (with diagrams) as **a single PDF**
