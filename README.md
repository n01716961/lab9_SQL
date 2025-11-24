# lab9_SQL
# Lab 9 – SQL Server Performance Optimization  
### AdventureWorks2019 – Cursor Logic, Set-Based Rewrite, and Index Tuning  

**Author:** Manvi  
**Course:** SQL Server Development – ITS  
**Instructor:** Vitalii Bohudskyi 
**Lab Number:** 9  
**Database Used:** AdventureWorks2019  
**Schema Used:** SalesOps  

---

## 📘 **Overview**
This lab focuses on optimizing SQL Server performance by improving legacy cursor-based business logic and designing indexing strategies for reporting queries. The work is based on real-world enterprise scenarios using the AdventureWorks2019 database.

You will complete:  
- Cursor-based processing  
- Cursor comparison (Static vs Dynamic)  
- Set-based rewrites  
- Execution plan analysis  
- Index creation and tuning  
- Performance comparison using STATISTICS IO and TIME  

---

## 🧩 **Tasks Completed**

### **🔹 Task 1 – Environment Setup**
- Created `SalesOps` schema  
- Enabled performance measurement tools  
- Confirmed database connectivity  

### **🔹 Task 2 – Static Cursor Processing**
- Created `SalesOps.HighValueOrderLog`  
- Processed SalesOrderHeader rows using STATIC cursor  
- Applied 2%–3% discount logic  
- Inserted processed results into the log table  

### **🔹 Task 3 – Static vs Dynamic Cursor Behavior**
- Copied 200 rows into `SalesOps.SalesOrderHeaderCopy`  
- Demonstrated that STATIC cursors do **not** detect updates  
- Demonstrated that DYNAMIC cursors **do** detect updates  

### **🔹 Task 4 – Set-Based Rewrite**
- Replaced cursor logic using `INSERT…SELECT`  
- Collected STATISTICS IO and TIME outputs  
- Compared set-based speed vs cursor speed  

### **🔹 Task 5 – Index Design & Query Tuning**
- Created non-clustered index with INCLUDE  
- Created filtered index on `SalesOrderHeader`  
- Captured execution plan before and after indexing  
- Measured improvement in logical reads and CPU time  

### **🔹 Task 6 – Summary & Analysis**
- Included final technical analysis  
- Explained when cursors are needed  
- Explained performance differences  

---

## 📸 **Included Screenshots (in `/screenshots`)**

The following screenshots are included as required by the assignment:

### **Task 2 Screenshots**
- Log table rows inserted (`HighValueOrderLog`)

### **Task 4 Screenshots**
- STATISTICS IO/TIME for cursor vs set-based version

### **Task 5 Screenshots**
- Execution plan *before indexing*  
- STATISTICS IO/TIME *before indexing*  
- Execution plan *after indexing*  
- STATISTICS IO/TIME *after indexing*  

---

## 📁 **Repository Structure**

