# **Decision Brief**

| Question | Answer |
|---|---|
|**Decision Owner**|Management (Head of Operations)|
|**Target Metric**|Late Delivery Rate (Equivalent to On-Time Delivery Rate)|
|**Cost of Error**|**False Alarm:** Surabaya's Antar Jaya performance don't improve after executing the recommendation, missed opportunity of faster improvement if Kirim Cepat switches courier right away.<br>**Miss:** The current poor Surabaya's Antar Jaya late delivery rate keeps around 47%-54% (Q2 + 95% CI Q3-Q2) and becoming "new normal".|

# **Definitions**
**1. What counts as "on-time"?**
- An order counts as "on-time" if it has a nonnegative `time_diff` value (time_diff >= 0).
- time_diff (time difference) column is defined as **`promised_time` - `actual_time`** in time unit.
- It doesn't matter which unit is used for defining time_diff on-time: hours, minutes, or seconds. Only the sign matters, so all of them will produce the same results.
- The notebook will address further **late delivery** problem, which is equivalent to addressing **on-time delivery** problem.

**2. How should orders without a delivery scan be treated?**
- Orders without a delivery scan will be examined first to determine whether they follow any specific pattern.
- In this notebook's exploration, no particular pattern was found among these orders, so they are considered MCAR (missing completely at random).
- Therefore, along with its very small proportion in the data (around 1.34% of over 25,000 orders), these orders will be dropped from the analysis.

**3. How do you identify the week an order belongs to?**
- An order's week will be determined by extracting the week number from the promised_time column according to the ISO-8601 standard (`dt.isocalendar().week` in Python) as is (without resetting it to start from 1).
- The `promised_time` column was chosen because:
  - `promised_time` can be obtained without a scan and is already known at checkout, preventing any leakage.
  - `promised_time` is the ideal time proposed by Kirim Cepat, therefore in the absence of `order_time` data, `promised_time` serves as the best approximation for the order's timestamp.

# **Recommendations**
Since the increase of late delivery rate problem is not a temporary fluctuation and performance has deteriorated significantly, Antar Jaya's issue in Surabaya requires immediate action. However, because internal data shows no indication of increased workload, adding more fleet may not be a cost-efficient solution. Replacing the courier partner should also be avoided for now, considering that Antar Jaya's performance in other regions remains solid.
Therefore, the recommended steps to address this issue are:
**1. Investigate the Partner's Internal Logistics Issues:**
- Conduct a site visit to Antar Jaya's hub in Surabaya to check for any internal bottlenecks that are significantly slowing down deliveries.
**2. Enforce a Strict SLA:**
- Once the root cause is identified, ensure that Antar Jaya in Surabaya resolves the issue promptly, then set a maximum late delivery rate tolerance of around 24% (reflecting their Q2 performance) at least through Q4. If Antar Jaya continues to fail to meet this SLA, enforce penalties (or reconsider replacing the courier partner).
