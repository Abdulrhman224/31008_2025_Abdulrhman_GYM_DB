Phase I: Problem Statement

Problem Definition: Manual tracking of gym member activities, physical progress, and membership statuses is prone to errors, lacks historical traceability, and allows inactive or suspended members to access services.
Context of Use: Designed for medium-to-large fitness facilities requiring centralized data management and automated security gates.
Target Users:
Gym Administrators: Manage memberships, update accounts, and audit system activities.
Gym Members: Log workout metrics (sets, reps, weights) and track performance.

Project Objectives:
Build a secure database schema that validates user status in real time.
Automate performance tracking calculations (like Estimated 1-Rep Max).
Ensure full accountability through automated administrative and security triggers.

Expected Benefits: Streamlined operational workflows, zero unauthorized session logs, and mathematical precision in member progress tracking.

Phase II: Business Process Modeling (BPMN)

System Scope: Covers administrative membership updates, security access validation, and member workout logs.
Actors: Gym Administrator, Gym Member, and the Database System.
Workflow Summary:
Administrative Path: Updates to membership statuses automatically fire background triggers to write to a secure audit ledger.
Member Activity Path: When a member attempts to log a workout, the system checks their status. Active members can log metrics and receive automated performance calculations. Inactive members are blocked, and their access attempt is logged for security review.


Phase III: Logical Database Design
The schema is normalized up to Third Normal Form (3NF) to eliminate redundancy and maintain high data integrity.

Core Entities & Attributes:
MEMBERS: member_id (PK), first_name, last_name, gender (CHECK constraint), phone (UNIQUE), email (UNIQUE), join_date, membership_status.
EXERCISES: exercise_id (PK), exercise_name (UNIQUE).
WORKOUT_LOGS: log_id (PK), member_id (FK), exercise_id (FK), sets, reps, weight.
MEMBER_STATUS_AUDIT: audit_id (PK), member_id (FK), old_status, new_status, changed_on, changed_by.
HOLIDAYS: holiday_date (PK), holiday_name (Reference table for security constraints).

Cardinality & Relationships:
MEMBERS to WORKOUT_LOGS (1-to-Many): One member can have many workout entries.
EXERCISES to WORKOUT_LOGS (1-to-Many): One exercise can be used across multiple logs.
MEMBERS to MEMBER_STATUS_AUDIT (1-to-Many): One member can have multiple historical status updates.


Phase IV: Database Creation

User Provisioning: Built using Oracle Database with an administrative user account:

SQLCONNECT sys/dba_password AS SYSDBA;
CREATE USER gym_tracker_ad IDENTIFIED BY SecurePass123 DEFAULT TABLESPACE users;
ALTER USER gym_tracker_ad QUOTA UNLIMITED ON users;
CONNECT gym_tracker_ad/SecurePass123;

Privileges Granted: System and object privileges assigned to the schema owner.

Phase V: Table Implementation
All tables are created with strict declarative constraints:

Primary Keys (PK) & Foreign Keys (FK): Enforces parent-child relational integrity.
NOT NULL & UNIQUE: Ensures data completeness and prevents duplicate contacts.
CHECK Constraints: Validates domains (e.g., sets > 0, reps > 0, weight >= 0, gender IN ('M', 'F')).
Sample Data: Loaded with meaningful test records for immediate evaluation.

Phase VI: PL/SQL Programming
The business logic is encapsulated in a central PL/SQL package called gym_package:

Calculations Function: Computes estimated performance metrics using mathematical formulas like:

SQLEstimated 1-Rep Max = Weight × (1 + 30 / Reps)

Parameterized Procedures: Safely processes workout logging transactions using cursor-based validation, custom exception handling, and transaction control (COMMIT on success, ROLLBACK on error).

Phase VII: Advanced Database Programming

Membership Auditing: Triggers automate logging whenever membership attributes are modified.
Access Control: Row-level triggers prevent unauthorized logging for blocked users.
Business Rule (Weekday & Holiday Lock): To enforce operational standards, a database trigger blocks all INSERT, UPDATE, and DELETE operations on core workout tables during:
Weekdays (Monday–Friday)
Public Holidays: Reference dates stored inside the HOLIDAYS reference table.


Phase VIII: Documentation & Presentation
This repository contains the complete deliverables for review:

/docs: Problem statement presentations and flowcharts.
/scripts/ddl: SQL scripts for database schemas, constraints, and initial table setups.
/scripts/plsql: PL/SQL package, procedures, and trigger configurations.
/screenshots: Visual validation of test cases, trigger block confirmations, and execution runs.
