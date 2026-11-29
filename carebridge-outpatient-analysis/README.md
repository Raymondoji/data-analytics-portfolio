# CareBridge Hospital Outpatient Performance Analysis

## Business objective

Identify which outpatient departments may benefit from a closer review of waiting times, missed appointments, and patient satisfaction.

## Data and tools

I analyzed **120 appointment records** in a synthetic dataset covering July to September 2026. I used Excel, Power Query, PivotTables, and an Excel dashboard.

## How I worked

1. Removed three exact duplicate records and trimmed extra spaces from department names.
2. Retained expected blanks for missed or cancelled visits and verified waiting-time calculations for all 95 attended appointments.
3. Built PivotTables and dashboard visuals to compare attendance, waits, no-shows, and satisfaction. The no-show rate uses non-cancelled bookings as its denominator.

## Key findings

- General Medicine had the most attended appointments (**31**) and the longest average wait (**50.81 minutes**). Across all departments, **47 of 95** attended appointments waited over 30 minutes (**49.47%**).
- Dental had the highest no-show rate (**28.57%**), with 6 missed appointments out of 21 non-cancelled bookings.
- General Medicine had the lowest average satisfaction score (**3.50 out of 5**), based on 28 responses from 31 attended appointments.

## Recommendations

- Review General Medicine’s scheduling, arrival patterns, and consultation workflow. Track waiting times and satisfaction after any changes.
- Investigate why Dental patients miss appointments. Pilot reminders and easier rescheduling, then measure attendance.

## Limitations

The dataset is synthetic and covers three months. It excludes staffing levels, consultation durations, and reasons for missed appointments. Satisfaction findings reflect 85 responses out of 95 attended visits.

## Project files

- [Raw appointment data](carebridge-raw-data.xlsx)
- [Final Excel workbook with cleaned data, analysis, and dashboard](carebridge-excel-analysis.xlsx)

Download the final workbook and open the **Dashboard** sheet in Excel to explore the results.
