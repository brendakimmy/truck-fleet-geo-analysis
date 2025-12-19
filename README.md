Truck Fleet Geospatial & Operational Analysis

Overview
This project analyzes GPS telemetry data from two trucks and vendor geolocation data to understand distance traveled, stop behavior, ignition-off events, and vendor engagement patterns. Vendor matching is performed 
using spatial proximity, as no relational keys exist between the datasets. The analysis is designed to simulate real-world fleet, logistics, and field-operations analytics use cases.
Data Description

Truck GPS Data
- Truck ID (Number Plate)
- Ignition status (ON / OFF)
- Timestamp of GPS ping
- Speed (km/h)
- Latitude & Longitude (combined coordinate string)

Vendor Data
- Vendor name
- Latitude
- Longitude
The only linkage between trucks and vendors is geospatial proximity.

Analysis Performed
- Distance calculation using the Haversine formula
- Distance aggregation (daily, weekly, monthly, quarterly)
- Stop detection using speed and ignition status
- Ignition-off event detection and duration analysis
- Vendor matching using spatial radius (≤ 50 meters)
- Vendor visit frequency and dwell-time analysis

Business Question 1 : How far does each truck travel on a daily basis, and how consistent is usage?
- Calculated daily distance traveled per truck using GPS timestamps.
- Identified idle days (<1 km traveled).
- Highlighted peak travel days to detect long-haul activity.
- Compared distribution and variability between trucks.
Key Findings
- Truck_A shows high variability, with many idle days and occasional long-haul trips.
- Truck_B demonstrates steadier daily usage, typically within a mid-range distance band.
- Truck_B has fewer idle days, suggesting more consistent operational deployment.

Insight
- Truck_B functions as the primary workhorse, while Truck_A appears to be used intermittently or for specific assignments.

Business Question 2 : How does truck usage aggregate at a weekly and monthly level?

Analysis
- Aggregated daily distances into weekly totals.
- Summarized mileage by month to detect trends.
- Compared performance between trucks over time.

Key Findings
- Weekly mileage fluctuates significantly for Truck_A, including weeks of near-total downtime.
- Truck_B consistently records higher weekly and monthly totals.
- Both trucks peak mid-year (May–July).

Insight
- Weekly and monthly aggregation reveals sustained performance gaps between the two trucks and highlights periods of operational intensity.

Business Question 3 : Is there evidence of seasonality in fleet usage?

Analysis
- Aggregated total distance by quarter.
- Compared quarter-over-quarter changes for both trucks.

Key Findings
- Both trucks show low activity in Q1.
- Strong ramp-up occurs in Q2, with sustained high usage into Q3.
- Truck_B consistently outperforms Truck_A across all quarters.

Insight
- Fleet activity follows a seasonal business cycle, likely driven by demand patterns. Planning for capacity should prioritize Q2–Q3.

Business Question 4 : Where do trucks stop, and what types of locations are most common?

Analysis
- Matched truck stop coordinates to nearby vendors using distance thresholds.
- Measured stop duration (dwell time) per vendor.
- Grouped vendors by visit frequency and total dwell time.

Key Findings
- Stops are heavily concentrated around restaurants, cafes, hotels, and malls.
- Certain vendors receive repeat visits, indicating regular routes or partnerships.
- Some locations have long dwell times (60–100+ minutes).

Insight
- Stops align with rest points, delivery hubs, or overnight stays, rather than random locations. Repeat visits suggest stable operational routes.

Business Question 5 : Which locations act as key operational hubs?

Analysis
- Ranked vendors by:
- Number of visits
- Total dwell time
- Average dwell time per visit

Key Findings
- A small number of vendors dominate visit frequency.
- Some vendors show unusually high total dwell time, standing out as major hubs.
- High dwell time + repeat visits suggest operational dependency.

Insight
- These locations likely serve as critical rest or delivery hubs and should be prioritized for route optimization, partnerships, or service-level monitoring.

Overall Operational Insights
- Truck_B is the most reliable and consistently utilized asset.
- Truck_A shows underutilization and variability, indicating room for optimization.

Seasonality
- Demand increases significantly after Q1.
- August shows signs of slowdown.
- Capacity planning should account for mid-year peaks.

Vendor Engagement
- Frequent, repeated stops point to established operational routes.
- High dwell-time locations may represent overnight stays, loading points, or bottlenecks.

Tools & Techniques Used
- Python (Pandas, NumPy)
- GPS distance calculations (Haversine formula)
- Time-based aggregations (daily, weekly, monthly, quarterly)
- Vendor proximity matching
- Exploratory data analysis & visualization
