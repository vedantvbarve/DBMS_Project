# DBMS_Project

# Healthcare Database Management System

This project implements a robust **Healthcare Database Management System (HDBMS)** using **Oracle SQL**. It manages patients, doctors, pharmacies, prescriptions, pharmaceutical companies, drugs, and contracts with full support for CRUD operations and reporting via stored procedures.

---

## Contents

- [Overview](#overview)
- [Schema Design](#schema-design)
- [Stored Procedures](#stored-procedures)
- [Sample Data](#sample-data)
- [How to Use](#how-to-use)
- [Key Features](#key-features)
- [Future Improvements](#future-improvements)

---

## Overview

This system is designed for hospitals and pharmacies to:
- Track patient information and their prescriptions.
- Manage doctor details and their relationships to patients.
- Handle pharmacy inventory and stock.
- Manage contracts between pharmacies and pharmaceutical companies.

It follows a relational schema and supports dynamic data operations using PL/SQL stored procedures.

---

## Schema Design

### Entities and Relationships:

- **Patient**
- **Doctor**
- **Pharmacy**
- **PharmaceuticalCompany**
- **Drug**
- **Prescription**
- **Contract**

Referential integrity is enforced using `FOREIGN KEY` constraints, and cascading deletes are used where appropriate.

---

## Stored Procedures

The following PL/SQL procedures are included for core functionality:

### Patients
- `add_patient`
- `update_patient`
- `delete_patient`
- `get_patients_by_doctor`

### Doctors
- `add_doctor`
- `update_doctor`
- `delete_doctor`

### Drugs
- `add_drug`
- `update_drug`
- `delete_drug`
- `get_drugs_by_company`

### Prescriptions
- `add_prescription`
- `update_prescription`
- `delete_prescription`
- `get_prescription_by_date`
- `get_prescriptions_between_dates`

### Pharmacy
- `add_pharmacy`
- `update_pharmacy`
- `delete_pharmacy`
- `get_stock_position`

### Pharmaceutical Company
- `add_pharmaceutical_company`
- `update_pharma_company`
- `delete_pharma_company`

### Contracts
- `add_contract`
- `update_contract`
- `delete_contract`
- `get_contract_details`

### Miscellaneous
- `get_contact_details`

---

## Sample Data

The script includes realistic sample data for:
- 3 doctors
- 3 patients
- 4 drugs from 4 companies
- 2 pharmacies with stocked drugs
- 3 prescriptions
- 4 contracts

---

## How to Use

1. **Set up Oracle SQL environment (e.g., SQL*Plus or Oracle SQL Developer).**
2. **Run the schema SQL statements to create tables and constraints.**
3. **Insert the sample data provided.**
4. **Execute and test stored procedures using `EXEC` or `CALL` commands.**

---

## Key Features

- Strong relational structure with referential integrity.
- Modular and reusable stored procedures.
- Uses `ON DELETE CASCADE` for automatic cleanup.
- Real-world sample data for testing and demonstrations.
- Centralized contract and inventory tracking.

---

## License

This project is released under the MIT License.

---

## Author

*Developed by: Vedant Barve, Ayaan Siddiqui, Manas Tripathi and Atharv Singhal*  
Student

---

## Feedback

Feel free to open issues or submit pull requests for improvements. Contributions are welcome!

