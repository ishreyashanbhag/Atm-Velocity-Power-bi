# ATM Velocity: Network Reliability & Maintenance Optimizer

## Project description

This project analyses the reliability and maintenance performance of a 200-ATM bank network, where downtime is hard to pinpoint, repair tickets regularly miss their service-level target, and maintenance costs are not well understood. Using Power Query, a star-schema data model, DAX and Power BI, I built a 4-page interactive dashboard covering network health, ATM reliability, maintenance operations, and SLA(Service Level Agreement) and technician performance, with region-based row-level security.

> **Note:** the data is simulated for portfolio purposes.

**Interactive Dashboard Link:**
[Click here to View](YOUR_POWERBI_LINK)

**Presentation Link:**
[Click here to View](YOUR_VIDEO_LINK)

![Landing page](images/landing-page.png)

## Table of Contents

* [Project Description](#project-description)
* [Overview](#overview)
* [Business Problem](#business-problem)
* [Tools & Technologies](#tools--technologies)
* [Datasets](#datasets)
* [Data Model & KPI Definitions](#data-model--kpi-definitions)
* [Dashboard Pages](#dashboard-pages)
* [Key Insights](#key-insights)
* [Final Recommendations](#final-recommendations)
* [Data Notes](#data-notes)
* [Author & Contact](#author--contact)

## Overview

* The network has 200 ATMs across 5 regions, observed from January 2024 to December 2025. Availability looks healthy at 99.86%, but repair performance is weak: only 59% of tickets are resolved within the 96-hour SLA.
* This project analyses downtime, repair time, maintenance cost and SLA compliance to show where the network is failing and what to fix first.

## Business Problem

* How available is the network, and where does it lose uptime per ATM?
* Which ATMs are repeat offenders and should get preventive maintenance first?
* How long do repairs take, how much do they cost, and is the money going to parts or labour?
* Are tickets resolved within the SLA, and which regions and technicians fall short?

## Tools & Technologies

* **Power Query:** data cleaning (duplicates, nulls, data types, duration columns)
* **Power BI:** interactive dashboards, KPI cards, conditional formatting
* **DAX:** 30+ measures (availability, downtime, MTTR, SLA compliance, cost, month-over-month change)
* **Data Modelling:** star schema with two fact tables and conformed dimensions
* **Row-Level Security:** one role per region

## Datasets

* `Dim_ATM`: ATM attributes (model, manufacturer, region, location type, criticality)
* `Dim_Technician`: technician ID, vendor, certification level
* `Dim_Date`: calendar table (2024 to 2025)
* `Fact_ATM_Status_Log`: status events with downtime minutes and error category (3,995 rows after removing 5 duplicates)
* `Fact_Maintenance`: service tickets with opened, arrival and resolved timestamps, and labour and parts cost (1,500 tickets)

## Data Model & KPI Definitions

Both fact tables connect to `Dim_ATM` and `Dim_Date` through one-to-many, single-direction relationships. There are no fact-to-fact relationships.

![Data model](images/data-model.png)

| KPI | Definition |
|---|---|
| Downtime | Sum of downtime minutes on **Offline and Maintenance** events, shown in hours |
| Availability % | (Total ATM minutes − downtime minutes) ÷ total ATM minutes |
| Response Time | Ticket opened → technician arrival |
| MTTR | Technician arrival → ticket resolved |
| Resolution Time | Ticket opened → ticket resolved |
| SLA Compliance % | Tickets resolved within **96 hours** of opening ÷ total tickets |
| Avg Cost per Ticket | (Labour + parts cost) ÷ total tickets |

## Dashboard Pages

### 1. Executive Overview
* 200 ATMs, 99.86% availability, about 4,879 hours of downtime, 1,500 tickets, MTTR 60.07 hours, SLA compliance 59.07%.
* Region scorecard shows downtime per ATM and SLA together. North loses the most downtime per ATM (27.3 hrs) and South has the lowest SLA (55.6%).

![Executive Overview](images/executive-overview.png)

### 2. Reliability
* Downtime per ATM by model and location type, plus error-category breakdown.
* A Top 10 ATM chart with a network-average line. The worst ATMs lose 47 to 71 hours against a 24.4-hour average.

![Reliability](images/reliability.png)

### 3. Maintenance
* Average response 24.09 hrs + MTTR 60.07 hrs = 84.16 hrs resolution time.
* Total maintenance cost of about 1.27M, with parts at 68% of the total. Cost by region, remote vs on-site fixes, and resolution time by ATM criticality.

![Maintenance](images/maintenance.png)

### 4. SLA & Tech
* 886 tickets within SLA and 614 breached, missing the 96-hour limit by 26 hours on average.
* Monthly SLA trend against a 95% target, Top 10 slowest technicians, and a technician scorecard (minimum 20 tickets), with key insights and recommendations.

![SLA & Tech](images/sla-tech.png)

## Key Insights

* **SLA is the main problem, not availability.** Compliance is 59% against a 95% target, no month reached 70%, and every region is below target.
* **Repeat-offender ATMs drive downtime.** The worst ten lose up to about 3x the network average, with ATM0069 at 70.7 hours.
* **Critical ATMs are not prioritised.** P1 ATMs take about as long to resolve as P4 (84.5 vs 83.7 hours).
* **Waiting is a large share of resolution time.** About 24 of 84 hours is spent before a technician arrives.
* **Parts dominate cost.** 68% of maintenance spend is parts, in every region.
* **Three technicians stand out.** TECH009, TECH039 and TECH042 have both the lowest SLA (about 39 to 42%) and the longest resolution times (96 to 100 hours).
* **Remote fixes are no faster or cheaper** than on-site fixes, and differences by model, location type and error category are small.

## Final Recommendations

* Introduce priority dispatch rules for P1 ATMs, and cut the waiting time before technician arrival.
* Start preventive maintenance with the top 10 downtime ATMs.
* Review workload and coach the three slowest technicians.
* Set a staged SLA goal, such as 75% first and then 95%, starting with South and North.
* Review parts procurement, since parts are the biggest cost lever.
* Review the effectiveness of remote-fix triage.

## Data Notes

* The data is **simulated**, so findings demonstrate the method more than real operations. Differences between regions, models and error categories are small.
* 5 duplicate status-log rows were removed. Blank error categories were set to "Unknown", and blank parts costs were kept as blank, with cost totals built so labour cost is not lost.
* Rows marked **Online** also contained downtime minutes, which is contradictory. They were **excluded** from downtime and availability. Counting them would give 99.43% availability instead of 99.86%.
* The SLA target of 96 hours is an assumption, because the source data has no SLA column.
* A small number of records (87 status rows, 25 tickets) are dated before the ATM's installation date. They were left in and noted as a limitation.
* Currency is shown as ₹ in the dashboard, but the source data does not state a currency.
* Row-level security uses five static regional roles. A production version would use dynamic RLS with a user-to-region mapping table.

## Author & Contact

👩‍💻 **Author:** Shreya Shanbhag
📧 **Email:** [shreyashanbhag2401@gmail.com](mailto:shreyashanbhag2401@gmail.com)
🔗 **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/shreya-shanbhag7b7902284)
