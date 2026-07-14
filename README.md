# Gym Tracker Database System

An automated, secure, and normalized relational database built using Oracle SQL and PL/SQL. The system manages gym memberships, tracks workouts, logs system activity, and enforces business security rules directly at the database level.

---

## Project Structure & Phases

### Phase I: Problem Statement
* **Problem Definition:** Manual tracking of gym member activities, physical progress, and membership statuses is prone to errors, lacks historical traceability, and allows inactive or suspended members to access services.
* **Context of Use:** Designed for medium-to-large fitness facilities requiring centralized data management and automated security gates.
* **Target Users:** 
  * **Gym Administrators:** Manage memberships, update accounts, and audit system activities.
  * **Gym Members:** Log workout metrics (sets, reps, weights) and track performance.
* **Project Objectives:**
  * Build a secure database schema that validates user status in real time.
  * Automate performance tracking calculations (like Estimated 1-Rep Max).
  * Ensure full accountability through automated administrative and security triggers.
* **Expected Benefits:** Streamlined operational workflows, zero unauthorized session logs, and mathematical precision in member progress tracking.

---

### Phase II: Business Process Modeling (BPMN)
* **System Scope:** Covers administrative membership updates, security access validation, and member workout logs.
* **Actors:** Gym Administrator, Gym Member, and the Database System.
* **Workflow Summary:** 
  * **Administrative Path:** Updates to membership statuses automatically fire background triggers to write to a secure audit ledger.
  * **Member Activity Path:** When a member attempts to log a workout, the system checks their status. Active members can log metrics and receive automated performance calculations. Inactive members are blocked, and their access attempt is logged for security review.

---

### Phase III: Logical Database Design
The schema is normalized up to **Third Normal Form (3NF)** to eliminate redundancy and maintain high data integrity.

* **Core Entities & Attributes:**
  * `MEMBERS`: `member_id` (PK), `first_name`, `last_name`, `gender` (CHECK constraint), `phone` (UNIQUE), `email` (UNIQUE), `join_date`, `membership_status`.
  * `EXERCISES`: `exercise_id` (PK), `exercise_name` (UNIQUE).
  * `WORKOUT_LOGS`: `log_id` (PK), `member_id` (FK), `exercise_id` (FK), `sets`, `reps`, `weight`.
  * `MEMBER_STATUS_AUDIT`: `audit_id` (PK), `member_id` (FK), `old_status`, `new_status`, `changed_on`, `changed_by`.
  * `HOLIDAYS`: `holiday_date` (PK), `holiday_name` (Reference table for security constraints).
* **Cardinality & Relationships:** 
  * `MEMBERS` to `WORKOUT_LOGS` (1-to-Many): One member can have many workout entries.
  * `EXERCISES` to `WORKOUT_LOGS` (1-to-Many): One exercise can be used across multiple logs.
  * `MEMBERS` to `MEMBER_STATUS_AUDIT` (1-to-Many): One member can have multiple historical status updates.

---

### Phase IV: Database Creation
* **User Provisioning:** Built using Oracle Database with an administrative user account:
  ```sql
  CONNECT sys/dba_password AS SYSDBA;
  CREATE USER gym_tracker_ad IDENTIFIED BY SecurePass123 DEFAULT TABLESPACE users;
  ALTER USER gym_tracker_ad QUOTA UNLIMITED ON users;
