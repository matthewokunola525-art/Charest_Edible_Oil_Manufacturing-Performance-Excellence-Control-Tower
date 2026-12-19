# Charest Edible Oil Manufacturing Performance & Excellence Control Tower
## This FMCG Manufacturing Performance & Excellence Control Tower is an interactive Power BI analytics solution developed to monitor, evaluate and improve manufacturing performance across critical operational functions. The project uses a manufacturing environment involving two packaging lines, 11 packaging machines and three daily production shifts.It integrates production, downtime, quality, inventory, material consumption, manufacturing cost and continuous improvement data into a unified analytical solution.The objective is to demonstrate how data analytics can support operational visibility, performance monitoring and evidence-based decision-making in an FMCG manufacturing environment.
![Dashboard](Charest_D.PNG)
![Dashboard](Charest_P.PNG)
![Dashboard](Charest_OEE.PNG)
## Executive Summary
This Manufacturing Performance & Excellence Control Tower was developed to provide an integrated view of manufacturing performance across production, equipment effectiveness, downtime, quality, inventory, manufacturing costs and continuous improvement.
Analysis of the 2026 dataset indicates that the manufacturing operation achieved 97.95% production attainment, producing approximately 64.36 million litres against a planned production volume of 65.71 million litres.
Although production attainment was relatively close to target, the Overall Equipment Effectiveness (OEE) result of 48.39% indicates a significant operational efficiency gap.
The OEE components show that Availability and Quality were comparatively strong, while Performance was substantially lower. This makes operating speed and production performance important areas for further investigation.
The analysis also highlights opportunities to strengthen equipment reliability, reduce quality losses, improve inventory visibility, understand manufacturing cost drivers and evaluate the financial contribution of improvement projects.
The report translates these findings into management priorities and recommended operational actions.
## Business Problem
Charest generates substantial amounts of operational data across production, maintenance, quality, inventory, procurement and finance. However, when these datasets are analysed independently, management may struggle to obtain a consolidated understanding of plant performance.
This can limit the ability to:
- Monitor production performance against operational targets.
- Identify equipment downtime and reliability issues.
- Measure Overall Equipment Effectiveness (OEE).
- Monitor quality losses, scrap and rework.
- Identify material shortages and replenishment risks.
- Understand manufacturing cost drivers.
- Evaluate the financial benefits of continuous improvement initiatives.
This project addresses these challenges by bringing the different operational datasets together in an integrated Power BI reporting environment.
## Project Objectives
The key objectives were to:
- Develop an integrated manufacturing performance dashboard.
- Monitor production output and production attainment.
- Evaluate equipment effectiveness and operational efficiency.
- Analyse downtime patterns and equipment reliability.
- Monitor quality performance and manufacturing losses.
- Improve inventory visibility and material availability analysis.
- Analyse manufacturing expenditure and cost per litre.
- Evaluate continuous improvement projects against expected financial benefits.
## Tools and Technologies
- Microsoft Excel – Dataset preparation and initial data inspection.
- Power Query – Data cleaning, transformation and preparation.
- Power BI Desktop – Data modelling, DAX calculations and dashboard development.
- DAX – Operational KPIs, performance indicators and analytical measures.
## Manufacturing Environment
The manufacturing data environment consists of:
- Two packaging lines: 1L and 5L.
- Eleven packaging machines.
- Three production shifts per day.
- Seven-day factory operation, including weekends.
- 365 days of operational data for 2026.
## Analysis & Insights
### Production Performance Insights
#### Key Findings
The manufacturing operation achieved 97.95% of its planned production volume, leaving a shortfall of approximately 1.35 million litres.
This indicates that the plant performed relatively close to its production plan but did not fully achieve the planned output.
Production performance should also be examined across individual production lines, products and shifts. Aggregate plant performance can conceal differences in line efficiency, product demand and shift execution.
#### Management Implications
Management should investigate the factors contributing to the production shortfall, including:
- Production schedule adherence.
- Equipment availability.
- Packaging material availability.
- Changeover and setup losses.
- Shift-level production performance.
- Quality-related production losses.
#### Recommended Actions
- Introduce routine production plan-versus-actual reviews at shift level.
- Investigate recurring production shortfalls by line and product.
- Strengthen coordination between production planning, maintenance, quality and warehouse teams.
- Establish corrective actions for recurring causes of missed production targets.
### OEE & Operational Efficiency Insights
#### Key Findings
The OEE analysis identifies Performance as the weakest of the three components.
Availability of 96.28% indicates that the production operation recorded a relatively high proportion of planned operating time as available running time.
Quality of 98.79% also indicates a relatively strong quality component under the project's measurement assumptions.
However, Performance of 50.87% substantially reduces overall equipment effectiveness.
This suggests that the most significant measured OEE opportunity is improving operating performance relative to the assumed ideal production rates.
#### Management Implications
The performance gap warrants investigation into:
- Actual operating speeds compared with rated or ideal speeds.
- Frequent minor stoppages.
- Reduced machine operating speed.
- Operator practices and machine settings.
- Material feeding and packaging constraints.
- Changeover and restart losses.
#### Recommended Actions
- Conduct machine-speed performance studies.
- Investigate recurring minor stoppages.
- Compare actual operating speeds with validated engineering standards.
- Strengthen operator standard-work practices.
- Introduce line-level performance monitoring.
- Use planned maintenance and autonomous maintenance practices to sustain equipment performance.
### Downtime & Reliability Insights
#### Key Findings
The downtime analysis provides two complementary perspectives.
Machine downtime measures interruptions recorded against individual machines, while line downtime accounts for overlapping machine downtime intervals to estimate the actual time during which the production line was affected.
The difference between machine downtime and line downtime is therefore expected. Simultaneous downtime across multiple machines should not automatically be interpreted as an equivalent loss of production-line time.
The machine-level visuals also provide a basis for identifying equipment with relatively high downtime frequency and average downtime duration.
#### Management Implications
Equipment reliability should not be assessed using downtime duration alone.
A machine experiencing frequent short stoppages may require a different corrective action from one experiencing fewer but longer breakdowns.
#### Recommended Actions
- Identify machines with the highest downtime frequency.
- Investigate equipment with unusually high average downtime duration.
- Develop preventive maintenance priorities based on recurring failure patterns.
- Strengthen root-cause analysis for repeated breakdowns.
- Monitor Mean Time Between Failures (MTBF) and Mean Time to Repair (MTTR) when the required failure and repair timestamps are available.
- Review maintenance effectiveness through recurring downtime trends.
### Quality & Waste Insights
#### Key Findings
The quality dashboard provides visibility into accepted production, scrap, rework and rejection patterns.
The recorded scrap quantity of approximately 780,860 litres represents a significant volume of material that requires investigation.
The product-level rejection analysis also helps identify products with relatively high rejected-unit quantities, while line-level analysis provides insight into differences in scrap and rework performance.
Scrap and rework should be treated separately because scrap represents permanent material loss, whereas rework represents material requiring additional processing.
#### Management Implications
Quality performance should be evaluated beyond the overall acceptance rate.
Management needs to understand where quality losses originate, which products are most affected and whether particular production lines or shifts exhibit recurring problems.
#### Recommended Actions
- Investigate products with the highest rejected-unit quantities.
- Conduct root-cause analysis of recurring scrap and rework.
- Review packaging process controls and inspection procedures.
- Strengthen in-process quality checks.
- Monitor quality trends by production line and shift.
- Track the cost implications of scrap and rework where reliable financial data becomes available.
### Inventory & Material Management Insights
#### Key Findings
The inventory analysis provides visibility into stock positions, material consumption, receipts and safety-stock requirements.
The corrected inventory dataset now reconciles daily material consumption with the production material-consumption records and carries forward closing stock as the next day's opening balance.
The replenishment analysis also provides a mechanism for identifying materials that fall below their defined safety-stock levels.
#### Management Implications
Inventory availability is important for sustaining production schedules and preventing packaging-line interruptions.
However, material quantities must be interpreted using their respective units of measurement. Litres of bulk oil cannot be meaningfully added to pieces of bottles, caps or labels.
Inventory cover should also be interpreted at individual material level because stock and consumption must use the same unit of measurement.
#### Recommended Actions
- Monitor individual material stock positions against safety-stock requirements.
- Prioritise materials approaching their replenishment thresholds.
- Strengthen coordination between procurement, warehouse and production planning.
- Monitor material consumption against production requirements.
- Introduce supplier lead-time tracking and reorder-point calculations when reliable supplier data becomes available.
- Investigate recurring material shortages and their impact on production attainment.
### Manufacturing Cost Analysis
#### Key Findings
The cost dashboard provides visibility into manufacturing expenditure by cost category and production line.
The reported manufacturing cost per litre of ₦2.88 provides a production-normalised view of expenditure.
An interesting observation is that the dashboard displays a 9.04% monthly increase in total manufacturing cost alongside a 0.53% decrease in manufacturing cost per litre.
This indicates that expenditure and unit cost are moving differently.
If both measures refer to the same comparison period and scope, this may indicate that production volume increased sufficiently to offset the higher expenditure.
However, production volume and the cost comparison periods should be checked before drawing a definitive conclusion.
#### Management Implications
Management should monitor both total manufacturing expenditure and cost per unit of production.
A reduction in unit cost does not automatically mean that total expenditure has reduced, while an increase in expenditure does not necessarily indicate declining operational efficiency.
#### Recommended Actions
- Monitor monthly manufacturing expenditure by cost category.
- Investigate cost categories with the largest contributions.
- Compare manufacturing cost per litre across production lines.
- Monitor cost movements alongside production volume.
- Introduce budget-versus-actual analysis when budget data becomes available.
- Investigate opportunities to reduce energy, maintenance, packaging and other controllable costs.
### Continuous Improvement Insights
#### Key Findings
The continuous improvement dashboard indicates that two of the four recorded projects have been completed, while the remaining two are ongoing.
Combined actual monthly savings of ₦288,000 represent approximately 85.97% of the expected monthly savings of ₦335,000.
This leaves a monthly savings gap of approximately ₦47,000.
The project-level comparison provides management with visibility into which improvement initiatives are exceeding expectations and which require additional attention.
#### Management Implications
Continuous improvement should be assessed using both operational and financial outcomes.
Completing an improvement project does not automatically guarantee that its expected benefits have been fully realised.
Likewise, ongoing projects should be evaluated in the context of their implementation status and expected completion milestones.
#### Recommended Actions
- Review projects that are delivering below expected savings.
- Establish clear ownership for each improvement initiative.
- Monitor expected versus actual savings monthly.
- Track project implementation milestones and completion dates.
- Validate realised savings against reliable financial records.
- Prioritise improvement initiatives with measurable operational and financial benefits.
### PowerBI Link
[PowerBI interactive Link](https://app.powerbi.com/view?r=eyJrIjoiYThiMzE5OTItYTVjZi00YzRiLWE1MTAtMzczYTY4NTQyYzQ5IiwidCI6IjY0M2NkODIwLWU2YzYtNGI2ZC05ZDc5LTJjOTgwOTllMTg3MCJ9)

