# **Executive Summary**
Based on the data analysis conducted on the June–August 2026 dataset, the decline in Kirim Cepat's on-time delivery rate (adressed as increase of late delivery rate in the notebook) in Q3 is a regional issue specific to one of its courier partners, Antar Jaya, in the Surabaya area.
This issue for Antar Jaya in Surabaya began in the second half of July (Week 30, July 20–26, 2026), and the trend indicates that it is not a temporary fluctuation, but rather a warning sign of a shifting trend if the root cause is not promptly identified and addressed.
An examination of internal data found no significant evidence to suggest that Antar Jaya's issues in Surabaya were caused by an increased workload from Kirim Cepat, meaning the root cause cannot be found within the data. 
Therefore, the issue likely lies within Antar Jaya's internal operations. However, the problem appears to be limited to the Surabaya area, as there were no significant changes in Antar Jaya's performance in other regions. 
As such, this issue cannot be generalized as an overall deterioration of Antar Jaya's capabilities.

# **Insights from EDA**
- There is a strong indication that the Q3 spike in the late delivery rate occurred in Surabaya and was caused by the courier partner Antar Jaya.
- Antar Jaya's issue in Surabaya is estimated to have started in Week 30 (around the second half of July 2026), and the trend shows that it is not a temporary fluctuation, but rather will continue if left unaddressed.
- The trend does not indicate that Antar Jaya's issue in Surabaya was caused by an increased workload from Kirim Cepat, whether in terms of delivery distance, order volume, or package types delivered. This signals that the underlying factor cannot yet be found in the currently available data.
- Nevertheless, this issue is not occurring with Antar Jaya in other cities (where performance remains solid), so it is not an issue with Antar Jaya's overall capability.

# **Insights from Hypothesis Testing**
At a 5% significance level, hypothesis testing shows that:
- The spike in the late delivery rate in Surabaya during Q3 (+11.20 pp, 95% CI +8.98 to +13.42, p=1.06e-21) is statistically significant.
- This issue was caused by the courier partner Antar Jaya, whose late delivery rate surged significantly (+26.82 pp, 95% CI +23.33 to +30.32, p=1.87e-43), while the other couriers showed no significant changes in performance: Kilat Express (+1.61 pp, 95% CI -1.94 to +5.17, p=0.19) and Mitra Kirim (-0.71 pp, 95% CI -5.27 to +3.85, p=0.62). On average, Antar Jaya's deliveries in Surabaya became more than 15 minutes slower (-21.59 minutes, 95% CI -24.06 to -19.12, p=6.21e-62).
- There is insufficient evidence to conclude that Antar Jaya's Q3 issue in Surabaya was caused by an increased workload from Kirim Cepat in terms of delivery distance (-0.93 km, 95% CI -2.98 to +1.13, p=0.81) or order volume (-0.76 orders/day, 95% CI -2.77 to +1.26, p=0.77). This reinforces the indication that the underlying factor cannot yet be found in the currently available data.
- There is insufficient evidence to say that the issue observed in Surabaya is also occurring with Antar Jaya in other cities: Jakarta (-0.87 pp, 95% CI -3.85 to +2.12, p=0.72), Bandung (-4.58 pp, 95% CI -9.33 to +0.17, p=0.97), and Medan (-1.66 pp, 95% CI -6.54 to +3.21, p=0.75). Therefore, the problem in Surabaya is a regional issue rather than a national one, as it does not reflect a general decline in Antar Jaya's overall capabilities.
