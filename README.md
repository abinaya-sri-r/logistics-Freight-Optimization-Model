# logistics-Freight-Optimization-Model
A dynamic Freight Performance &amp; Cost Optimization model built in Excel to audit carrier reliability (OTIF) and shipping cost efficiencies across 30+ logistics lanes. Features a professional interactive dashboard for executive decision-making.
Project Overview
This project was developed to provide deep visibility into freight operations. In many logistics environments, data is scattered across multiple shipments, making it difficult to identify which carriers are underperforming or which routes are becoming too expensive. This model centralizes that data into a single, automated analytical tool.

**2. Business Problem Solved**
Carrier Inconsistency: Identified that some carriers have significantly higher delay rates than others, impacting customer satisfaction.

Cost Variance: Analyzed "Cost per KG" to find lanes where shipping expenses were disproportionately high.

Lead-Time Uncertainty: Calculated variability in transit days to help supply chain managers set more accurate "Safety Stock" levels and delivery promises.

**3. Data Architecture**
The project is structured into three logical layers:

Layer 1: Shipment Data (Source): Contains raw shipment details including dates, carriers, costs, and weights.

Layer 2: Analytical Engine (Pivot Tables): Aggregates data to calculate carrier reliability, regional costs, and throughput.

Layer 3: Executive Dashboard (Visualization): A clean interface allowing users to filter data by carrier or origin to see instant performance updates.

**4. Key Performance Indicators (KPIs)**
OTIF (On-Time In-Full) %: The percentage of shipments delivered by the expected date.

Cost per KG: A normalized metric to compare shipping efficiency across different shipment sizes and distances.

Transit Lead Time: The actual time taken from origin to destination versus the carrier's promised lead time.

**5. Tools & Technical Skills**
Advanced Formulas: Used IFS, AVERAGEIFS, MAXIFS, and Date-Difference logic to automate performance tracking.

Data Modeling: Implemented a relational-style structure between raw data and summary sheets.

Visualization: Designed a professional UI using Slicers, Pivot Charts, and Conditional Formatting to create "Traffic Light" status reporting.

**6. Impact & Insight**
Using this model, I identified that GlobalEx currently has a 40% higher delay rate than other carriers on West Coast routes. The model suggests that shifting 15% of this volume to SwiftLog would improve overall regional reliability while maintaining a lower average cost per kilogram.
