FIR has a statistics module that should be able to respond to most reporting needs. It breaks down into six main modules:

### Yearly

This is a yearly view of incidents and events in FIR. Different graphs show the same data broken down by category, severity, origin of detection, and business line.

![stats_yearly](https://github.com/user-attachments/assets/c88db63f-36e4-427f-8a2b-c6140e729ec7)
screenshots/stats_yearly.png)

![stats_yearly_by_properties](https://github.com/user-attachments/assets/4413cb92-734d-49ea-a355-4b0f3202b15c)

### Quarterly

Incident statistics broken down by Business Line and by quarter. This page has a special `@print` stylesheet to generate PDF reports by printing the webpage.

![stats_quarterly](https://github.com/user-attachments/assets/ecbabfa8-01e9-40e4-a309-0eb6cad15dde)

### Compare with previous year

This will compare incident data with the previous year. Useful to see incident evolution and trends over a year.

### Major incidents

This will show incident data regarding major incidents and Basel III categories over the last quarter.

![stats_major](https://github.com/user-attachments/assets/545dfaac-c5cf-4963-9c26-f154453a4010)

### Sandbox

The sandbox is an experimental stats webpage. Odds are that the statistic you're looking can be generated here if it's not already in the other pages. 

![stats_sandbox](https://github.com/user-attachments/assets/b762f727-e8a0-4c03-9a20-c79469c088eb)

### Attributes

This is a special view that can generate statistics and compare them with eventual [[attributes|Attributes]] that have been set on specific incidents. For example, it will allow you to graph downtime over DDoS incidents, or amount of impacted users over malvertisement campaigns (provided you have specified the correct attributes: see the [[Attributes]] page for more details on this).

![stats_attributes](https://github.com/user-attachments/assets/b3d40ac1-b2b0-4f52-a3b2-71d8be5839e5)