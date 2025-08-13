# Direct-Report-Analysis

### **Overview**

This project analyzes an organizational reporting structure based on a provided employee dataset.
The dataset contains:

* **Employee ID** – Unique identifier for each employee.
* **Employee Role** – Job title or position of the employee.
* **Manager** – The Employee ID of the manager to whom the employee reports.

The analysis focuses on understanding direct and indirect reporting relationships, managerial hierarchy, and team sizes within the organization.



### **Objectives**

* Identify **direct reports** for each manager.
* Calculate the **number of employees reporting** to each manager.
* Visualize the **hierarchical structure** of the organization.
* Detect **managers with the highest number of direct reports**.
* Optionally, explore **multi-level reporting** (indirect reports).



### **Key Features**

* **Data Cleaning**: Handling missing manager values (e.g., top-level executives).
* **Grouping & Aggregation**: Using `groupby()` to count direct reports.
* **Hierarchy Mapping**: Creating a structure of who reports to whom.
* **Visualization**: Generating organizational charts and bar plots for report counts.



### **Potential Insights**

* Which managers lead the largest teams.
* Distribution of employees across different roles.
* Identification of top-level executives without managers.
* Possible bottlenecks in the reporting structure.


