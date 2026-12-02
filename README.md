# Test Analytics and Improvement Dashboard 📊
A **Semiconductor Manufacturing Dataset** Excel file developed into an **interactive Power BI Dashboard** that monitored 93.9M+ units, 5K+ production lots, yield performance, defect frequency, recovery rates, and test time metrics, enabling engineers to **identify process improvement opportunities** and **optimize semiconductor test operations.**</br>

## About 
> [!NOTE]
> This dashboard showcases Power BI modeling, DAX measures, KPI design, and data visualization techniques. All data has been anonymized and recreated for portfolio purposes.

</br>

**Dataset:** [🔗Product Testing Dataset.xlsx](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Product%20Testing%20Dataset.xlsx)

**Power BI Dashboard:** [🔗Test Analytics & Improvement Dashboard.pbix](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Test%20Analytics%20%26%20Improvement%20Dashboard.pbix)

**Goal:** Create a dashboard for managers and engineers to aid day-to-day monitoring, analysis, and decision-making for project improvement selection.

**Description:** The dataset contains a list of the lots processed between 2018 and 2025. Each unique Lot ID is of a specific device *(or product)*, and falls under a certain Fab Lot ID. Test metrics are specified per Lot ID and are described as follows:

| Column | Description | Sample Value |
|---|---|---|
| `Device`| Unique to each `Strategy`, also called as *Product* | A2, B5 |
| `Lot ID` | Unique, acts like the Primary Key or Referenced Column | AX0453, AY7426 |
| `Fab Lot ID` | Batch ID, consists of multiple `Lot ID` | J28410, J16077 |
| `Test Date` | `Lot ID` test date | 11/23/2021, 7/26/2025 |
| `Strategy` | Department where `Device` belongs to | AUTO, LEG |
| `Target Yield` | Constant value per `Device` | 98, 94 |
| `Parts In` | Total quantity of units inserted per lot | 2214, 26167 |
| `First Parts Out` | Total quantity of passing units (first insertion) | 1799, 24621 |
| `Rescreen Parts Out` | Reject quantity from first insertion to be retested | 59, 430 |
| `Final Parts Out` | Total quantity of passing units from first insertion and rescreen | 1858, 25051 |
| `Primary Yield` | Calculated as `First Parts Out` \ `Parts In` * 100 | 81.26, 94.09 |
| `Final Yield` | Calculated as `Final Parts Out` \ `Parts In` * 100 | 83.92, 95.74 |
| `Test Time per Unit` | Total time in seconds it takes to test each `Device` | 30.1, 25.34 |
| `Tester Platform` | Tester name used to process `Lot ID` | Tester B, Tester C |
| `Handler Platform` | Handler name used to process `Lot ID` | Handler A, Handler B |

**Skills:** Data Cleaning/Validation/Transformation, Data Visualization, Performance Metrics Calculation, Custom Aggregations, Decision Support Reporting, Yield Analysis

**Tech:** Excel and Power Query, Power BI and DAX

**Results:** Identifying Yield Loss Opportunities, Detecting High-Failure Test Blocks, Identifying Long Test Time Contributors, Evaluating Process Improvement Opportunities, Performance Trend Analysis

<br>

<!------------------------------------------------------- Table of Contents ------------------------------------------------------->

## Table of Contents
The dashboard pages are coherently designed to enable an organized analysis flow for the user.

&nbsp;&nbsp;&nbsp; [I. Overall Performance](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/README.md#1-overall-performance-high-level-overview-for-stakeholders-and-managers) - *How are we doing?*

&nbsp;&nbsp;&nbsp;[II. Product Insights](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/README.md#2-product-insights-key-contributors-to-yield-cost-and-performance-risks) - *Which products are driving the results?*

&nbsp;&nbsp;&nbsp;[III. Product Improvement](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/README.md#3-product-improvement-prioritized-actions-and-optimization-opportunities) - *What areas should we improve?*

&nbsp;&nbsp;&nbsp;[IV. Lot Monitoring](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/README.md#4-lot-monitoring-detailed-tracking-and-operational-visibility) - *Where and how are the issues occurring?*

</br>

## Dashboard Previews

<!------------------------------------------------------- Page 1 ------------------------------------------------------->

### 1. Overall Performance: High-Level Overview for Stakeholders and Managers
* Visualizations are mainly grouped by Strategy to categorize products according to metrics
* Easy comparison of historical data for Performance Trend Analysis
* This page answers questions like:
   * How much *output* was delivered since 2020?
   * What strategy had the *highest defect counts* that caused the company high scrap costs?
   * Which *top 10 products* have the *longest test time* that can be reviewed for improvement?

![Page 1 - Overall Performance.png](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Visuals/1%20-%20Overall%20Performance.png "Page 1 - Overall Performance")

#### 💡 Demo Question: Which strategy had the highest utilization time in 2022-2025?
* AUTO devices accumulated a total of **123.1K testing hours** from 2022 to 2025.
* A total of **754 distinct lots** were processed under the AUTO strategy, making it the **second most utilized strategy** by lot volume and a likely contributor to its high overall test load.
*  Device F3 is the leading product for most hours tested from this strategy.
#### 🔍 Insights: AUTO remained one of the most utilized testing strategies between 2022-2025 with accumulated **123.1K testing hours**, along with Device F3 accounting for the largest share of test activity.</br></br>

     
<!------------------------------------------------------- Page 2 ------------------------------------------------------->

### 2. Product Insights: Key Contributors to Yield, Cost, and Performance Risks
* Identifies the devices with highest impact in each key performance indicator, helping prioritize improvement efforts
* Helpful for Strategy Managers and Product Engineers that frequently track metrics

![Page 2 - Product Insights.png](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Visuals/2%20-%20Product%20Insights.png "Page 2 - Product Insights")

#### 💡 Demo Question: What AUTO product/s are flagging the KPI in 2025?</br>
* Device F3 tops both the **Defect Frequency** and **Test Time Profiler** metrics
* F3 has garnered the most rejects and is also the product most tested (hours) among its strategy in 2025
* Total test time is **30.15 sec per unit**. The main test time contributor is **Test Block 2 with 4.39 sec**, followed by **Test Block 3 with 4.02 sec**

#### 🔍 Insights: AUTO strategy managers and engineers should prioritize a performance review of Device F3, as it is the most heavily tested device in 2025 and the largest contributor to scrap costs driven by its high defect count.</br></br>

<!------------------------------------------------------- Page 3 ------------------------------------------------------->

### 3. Product Improvement: Prioritized Actions and Optimization Opportunities
* Analyzes device-level historical performance and compliance against established criteria
* Aids Test Engineers in their project selection review in search of the best candidates for improvements
  
![Page 3 - Product Improvement.png](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Visuals/3%20-%20Product%20Improvement.png "Page 3 - Product Improvement")

#### 💡 Demo Question: Is Device F3 eligible for Test Time Reduction (TTR)?</br>
* Performing a 20% TTR **meets the minimum criteria of >= 5 sec** however current overall yield is below the minimum yield of 96%
* Product is highly recommended for yield improvement instead as its **current yield of 92.77%** does not meet the target yield of 98%
* A **high recovery rate of 6.13%** can reduce operational costs by increasing Primary Yield
   * ⬇️ Initial Rejects = ⬇️ Lot Completion Time = ⬇️ Operational Costs
* Improving the overall yield of F3 also minimizes associated scrap costs
   * ⬆️ Throughput = ⬆️ Overall Yield = ⬇️ Scrap Costs
#### 🔍 Insights: Engineers must prioritize F3 yield improvement before implementing TTR initiatives to establish a stable performance baseline and minimize the risk of adverse impacts from subsequent optimization efforts.</br></br>

<!------------------------------------------------------- Page 4 ------------------------------------------------------->

### 4. Lot Monitoring: Detailed Tracking and Operational Visibility
* Highlights historical yield performance and lot-level analysis based on user's chosen data selection
* Useful for customized comparisons based on variables such as Date Tested, Device, Lot ID, Strategy, Platforms, and Test Site
* Convenient extraction of tabulated data for engineers

![Page 4 - Lot Monitoring.png](https://github.com/paolaguer/Test-Analytics-and-Improvement-Dashboard/blob/main/Visuals/4%20-%20Lot%20Monitoring.png "Page 4 - Lot Monitoring")

#### 💡 Demo Question: What significant lot information can be attributed to F3's performance? </br>
* Total of 17 lots were processed in 2025 where **minimum yield is 81.29%**, an **outlier** from the established overall yield of 92.77%.
* Scrap costs ($) were a result of **25.45K total rejects**.
#### 🔍 Insights: Product Engineers must perform an in-depth lot-level investigation to determine if low lot yields are an isolated case. Check for potential issues in the process and software that affected the specific lots. </br></br>
