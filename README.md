# Student Performance & Engagement Database

A relational database that normalizes the **xAPI-Edu-Data** student performance dataset from a single flat CSV into a clean **Third Normal Form (3NF)** schema in **SQLite**, with analytical SQL queries for teachers and school administrators.

## Overview

The original dataset stores everything in one table: 480 rows × 17 columns covering student demographics, courses, parents, engagement, attendance, and grades. That layout repeats data and causes update, insert, and delete anomalies.

This project:
- Imports the CSV as a raw staging table (`RawXAPI`)
- Decomposes it into six normalized tables linked by primary and foreign keys
- Migrates the data with `INSERT ... SELECT` scripts
- Answers real questions with SQL queries (joins, filters, `CASE` aggregations)

## Problems with the flat table

| Problem | Example |
| --- | --- |
| Redundancy | The same student and parent details repeat across many rows |
| Update anomaly | Changing one student attribute means editing several rows |
| Insert anomaly | A new student or course can't be added without a full record |
| Delete anomaly | Deleting one course attempt can erase all data about a student |

## Normalized schema (3NF)

| Table | Columns | Rows |
| --- | --- | --- |
| **Students** | StudentID (PK), Gender, Nationality, PlaceOfBirth, StageID, GradeLevel, SectionID | 128 |
| **Courses** | CourseID (PK), Topic, Semester, InstructorID | 23 |
| **Parents** | ParentID (PK), StudentID (FK, UNIQUE), Relation, ParentAnsweringSurvey, ParentSchoolSatisfaction | 128 |
| **Engagement** | EngagementID (PK), StudentID (FK), CourseID (FK), RaisedHands, VisitedResources, AnnouncementsView, Discussion | 480 |
| **Attendance** | AttendanceID (PK), StudentID (FK), CourseID (FK), AbsenceCategory, Semester | 480 |
| **Grades** | GradeRecordID (PK), StudentID (FK), CourseID (FK), FinalClass, NumericGPA, Remarks | 480 |

- **Dimension tables:** Students, Courses, and Parents store master data once.
- **Fact tables:** Engagement, Attendance, and Grades store records per student, course, and semester.
- **Relationships:** Fact tables link back through `StudentID` and `CourseID`. Parents has a one-to-one relationship with Students.

## Use cases

1. **A student's classes and grades.** What classes and final results does a student have in a given semester? Joins Grades, Courses, and Students.
2. **Identify at-risk students.** Which students have high absences (`Above-7`) and low engagement (raised hands or resources visited)? Joins Students, Attendance, Engagement, and Courses.
3. **Average GPA per instructor.** Maps FinalClass H/M/L to a numeric GPA and averages it by instructor and semester.
4. **Performance by stage and grade.** Counts High, Medium, and Low results for each school stage and grade level with `CASE` expressions.

## Tools

- **Database:** SQLite
- **GUI:** DB Browser for SQLite
- **Language:** SQL (DDL, `INSERT ... SELECT` migration, analytical `SELECT` queries)
- **Dataset:** [xAPI-Edu-Data](https://www.kaggle.com/datasets/aljarah/xAPI-Edu-Data) (Students' Academic Performance Dataset)

## How to run

1. Install [DB Browser for SQLite](https://sqlitebrowser.org/).
2. Download the [xAPI-Edu-Data](https://www.kaggle.com/datasets/aljarah/xAPI-Edu-Data) CSV and import it as a table named `RawXAPI`.
3. Open `project 1.1.sqbpro` in DB Browser for SQLite.
4. Run the normalization SQL to create the six tables and migrate the data, then run the use-case queries.

## Repository structure

```
├── Student_Performance_Database_Project- Final.pptx   # project presentation: ERDs, schema, queries, results
├── project 1.1.sqbpro                                 # DB Browser for SQLite project file
└── README.md
```

## Results

- Converted a flat 17-column CSV into a 6-table 3NF relational schema.
- Removed redundancy and the update, insert, and delete anomalies.
- Built queries for grades, engagement, at-risk detection, and performance summaries.

## Future improvements

- Add indexes on foreign keys for faster joins
- Build reports or a dashboard (Power BI or Tableau) on top of the database
- Add a simple GUI for teachers and administrators

## Author

**Reema Giri**, M.S. Data Analytics, Oklahoma City University
