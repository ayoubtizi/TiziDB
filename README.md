# TiziDB
### A Relational Database Engine & Data Management Platform

TiziDB is a long-term software engineering project focused on designing and developing a custom relational database management system (RDBMS), built around an independently implemented database engine.

The project aims to progressively evolve from a functional relational database engine into a broader data management and engineering platform.

## Project Overview

Modern relational database systems such as PostgreSQL and MySQL provide sophisticated solutions for storing, managing, and retrieving structured data.

TiziDB explores the engineering principles behind these systems by implementing a smaller, educational, yet functional database engine from the ground up.

Rather than building an application on top of an existing database, the objective is to develop our own storage and query processing mechanisms and progressively build a complete DBMS around them.

The project prioritizes understanding database internals, software architecture, data management, and performance engineering.

## Core Objectives

- Design and implement a custom relational database engine.
- Develop storage management and record organization mechanisms.
- Implement SQL parsing and query execution.
- Explore indexing and query optimization.
- Introduce transaction management and durability.
- Build database administration and management capabilities.
- Develop an interface for interacting with the DBMS.
- Integrate data ingestion, transformation, and processing capabilities.
- Explore cloud deployment, monitoring, and scalability.
- Investigate practical applications of analytics and AI.

## System Architecture

TiziDB is envisioned as a modular platform composed of several interconnected components.

### 1. Database Engine

The foundation of TiziDB.

Planned responsibilities include:

- Storage and file management.
- Page and record organization.
- Table storage and retrieval.
- Data types and relational structures.
- SQL parsing and execution.
- Indexing and query processing.
- Transactions and concurrency control.
- Durability and recovery.

### 2. Database Management System

The management layer built around the database engine.

Planned capabilities include:

- Database and table management.
- CRUD operations.
- Primary and foreign keys.
- Constraints and indexes.
- User management and permissions.
- Metadata inspection.
- Backup and restoration.
- Performance monitoring.

### 3. Management Interface

An application allowing users to interact with TiziDB, manage databases, execute queries, inspect metadata, and monitor operations.

### 4. Data Engineering Integration

Future capabilities may include:

- CSV and JSON ingestion.
- External API integration.
- Data cleaning and transformation.
- Data quality validation.
- Automated batch pipelines.
- Pipeline scheduling and monitoring.
- Streaming data ingestion.

### 5. Cloud and Infrastructure

Future infrastructure developments may explore:

- Linux deployment.
- Remote database connections.
- Persistent cloud storage.
- Automated backups.
- Monitoring and performance benchmarking.
- Scalability experiments.

### 6. Analytics and AI

Potential extensions include:

- Analytical SQL and reporting.
- BI integration.
- Natural-language-to-SQL assistance.
- SQL explanation and query assistance.
- Anomaly detection.
- Intelligent indexing and query recommendations.

## Long-Term Vision

The long-term objective is to evolve TiziDB from a custom relational database engine into a comprehensive data management and engineering platform.

The project will be developed progressively, prioritizing functional implementations, engineering quality, and practical demonstrations over the premature introduction of advanced features.
