# Human Resources Management System

A modular HR system built with Python, Jupyter notebooks and MySQL. It covers the employee cycle from CV screening to departure and management reporting, using interactive forms inside the notebooks.

University final project for Human Resources Management (1IL252), Group 6, Universidad Tecnológica de Panamá. The interface and code comments are in Spanish.

## Features

| Module | Notebook | What it does |
|---|---|---|
| 0. Departments | `modulo_departamentos.ipynb` | Create, list, edit and delete departments |
| 1. Recruitment | `Modulo_1_Reclutamiento/modulo1.ipynb` | Screens CVs against job keywords and exports a CSV report |
| 1. Keyword manager | `Modulo_1_Reclutamiento/KeywordsBinderManager.ipynb` | Creates and edits keyword files (`.keyb`) |
| 2. Personnel | `Modulo_2_Personal/modulo2.ipynb` | Registers personal and job data, and generates employee codes |
| 3. Daily control | `Modulo_3_Control_Diario/modulo3.ipynb` | Records attendance, absences and vacations |
| 4. Development | `Modulo_4_Desarrollo/modulo4.ipynb` | Tracks training and performance evaluations |
| 5. Departures | `Modulo_5_Salida/modulo5.ipynb` | Handles internal moves and final departures |
| 6. Reports | `Modulo_6_Reportes/modulo6.ipynb` | Shows KPIs, a dashboard, charts and CSV exports |

## How it works

**CV screening.** The system reads PDF, DOCX, DOC, ODT and TXT files, searches for the job's keywords and calculates the percentage found. CVs are then classified as high accuracy, low accuracy or discarded. This is keyword matching, so results should be reviewed by a person.

**Performance score.** Each absence in the current month subtracts 2 points from the raw score, up to 20 points.

**Database.** `rrhh_schema.sql` creates the MySQL database `rrhh_sistema`, with tables for departments, employees, job data, attendance, absences, vacations, training, evaluations, departures and movements, plus summary views.

## Tech stack

Python, Jupyter, ipywidgets, MySQL, pandas, Matplotlib, PyPDF2, python-docx, odfpy

## Setup

1. Install Python, Jupyter and MySQL Server.
2. Install the libraries:
   ```bash
   pip install notebook ipywidgets mysql-connector-python pandas matplotlib PyPDF2 python-docx odfpy
   ```
3. Run `rrhh_schema.sql` on your MySQL server.
4. In each database notebook, set `DB_CONFIG` to your own host, port, user and password. The project uses port `1989`; MySQL's default is `3306`.
5. Run `jupyter notebook` from the project folder.

## Usage

1. Add departments with Module 0.
2. Screen candidates with Module 1 (it does not need the database).
3. Register employees with Module 2.
4. Record daily activity, training and evaluations with Modules 3 and 4.
5. Manage moves and departures with Module 5.
6. Review the results in Module 6.

## Authors

- **Josue Gonzalez:** coding, testing and debugging of the project
- **David Tao:** helped code parts of Modules 3, 4 and 5
