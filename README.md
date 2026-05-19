# 📊 Project: Visualize traffic and population in Berlin

This project visualizes population and traffic situations in districts of Berlin. The final Ouput will show the population distribution in each district, histograms about vehicles passing through and traffic density of major routes.

---
## 🔄 Workflow
1. Organizing data
2. Merge data to get all the districts in one table
3. Dissolve the district polygons to create the boundary of Berlin
4. Visualize line features proportional to data vales
5. Visualize attribute values using bar charts
6. Visualize values using a color ramp
7. Create a map and export it as file

## 🏆 Final Outputs

These are the primary visualization of traffic and population distribution in Berlin.

### 1. Traffic and population map
<p align="center">
  <img src="images/results.png" width="800" alt="Traffic and population in Berlin ">
</p>

---

## 🛠️ Tools & Data Sources
* **Software:** QGIS 3.44.9
* **Input Data:** *Berlin traffic information
*Berlin districts areas with information about population
* **Core Algorithms:** Dissolve, Delete Holes, Merge.

## 📁 Repository Structure & Instructions
1. Raw and processed data layers are located in the `/data` directory.
2. Processing map outputs are stored in `/immediate` directory
2. Final map outputs are exported to the `/result` directory.
3. To view the interactive map, open the `berlin_info.qgz` file in QGIS.

---
*Author: Minh Duc Ha*

