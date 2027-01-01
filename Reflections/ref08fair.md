# Reflection on the Database Fair
**17 December 2026**

During the Database Fair, I visited four projects and learned about their objectives, database solutions, and design decisions. Due to noise and occasional interruptions, it was difficult to catch every detail or ask all my questions. The following reflection summarises my understanding and personal observations.

## Group 1: Laboratory Equipment Booking System

- **Story:** Users sharing laboratory equipment need to check availability and reserve suitable time slots without scheduling conflicts.
- **Solution:** The team developed a booking system that handled overlapping requests and tracked equipment returns.
- **Decision:** Booking conflicts were resolved through manual approval, giving priority to the request submitted first.
- **Comment:** I found the first-come, first-served approach fair and easy to understand. However, manual approval could become time-consuming as booking requests increase. Some automation could improve efficiency while maintaining fairness.

## Group 2: Satellite Health Monitoring

- **Story:** A damaged solar cell on the UGUISU satellite can cause a drop in current similar to a normal eclipse. Operators need to distinguish between these situations.
- **Solution:** The team imported real telemetry data into SQLite, used an SQL rule to identify suspicious readings, and displayed the results through a dashboard and incident worklist.
- **Decision:** The team used a documented rule to determine which incidents required investigation, leaving machine learning for future development.
- **Comment:** I found the eclipse example effective because it explained why a simple low-current alert would be insufficient and highlighted the importance of the database rule.
- **Interface demo feedback:** The Streamlit dashboard presents telemetry charts and an incident worklist. I would suggest demonstrating one flagged reading, comparing current and voltage, and opening the corresponding incident to clarify how the data supports the operator's decision.