# Bellabeat: How People Use Their Smart Devices
> The second case study in my Google Data Analytics Capstone.

A marketing analysis of Fitbit tracker data, built as Case Study 2 of the Google Data Analytics Certificate. I played a junior data analyst on Bellabeat's marketing analytics team, using non-Bellabeat device data to guide marketing for one Bellabeat product.

**Tools:** Python, pandas, matplotlib, Google Colab
**Deliverables:** Summary of the analysis, presentation of key findings, three (3) high-level recommendations based on the findings. 

## Business Questions
1. What are some trends in smart device usage?
2. How could these trends apply to Bellabeat customers?
3. How could these trends be helpful in informing Bellabeat's marketing strategies?

I focused on **Bellabeat Time**, the wellness tracker that tracks activity, sleep and stress.

## Data
FitBit Fitness Tracker Data; 30 consenting Fitbit users, in two exports covering 3/12–4/11/2016 and 4/12–5/12/2016.
> (https://www.kaggle.com/datasets/arashnic/fitbit)

| Dataset | Size |
|---|---|
| Daily activity | 1,397 rows (two exports combined) |
| Weight logs | 100 entries |
| Heart rate | 3,614,915 records, 15 users |
| Sleep (minute level) | 382,780 logs, 25 users |
> The raw files are not included because of their size.

## Process
1. **Prepare:** loaded both exports and checked structure and coverage.
2. **Process:** combined the two exports for daily activity and weight logs.
3. **Data integrity:** flagged outliers with the interquartile range (IQR) method, with bounds at Q1 - 1.5 x IQR and Q3 + 1.5 x IQR. See the [outlier report](reports/outliers_report.pdf).
4. **Analyze:** wear time, weekday patterns, heart rate by hour, sleep composition, and sleep versus activity.
5. **Share and act:** a slide deck with recommendations.


### Data integrity findings
 
| Metric | Export 1 outliers | Export 2 outliers |
|---|---|---|
| Total steps | 5 | 12 |
| Total distance | 7 | 23 |
| Calories | 22 | 16 |
| Very active minutes | 37 | 65 |
| Sedentary minutes | 0 | 0 |
| Weight (kg) / BMI | 1 / 4 | 1 / 3 |

- A few very active users account for most high-activity outliers. They look like genuine heavy users, not errors.
- Zero-calorie days cluster on the first and last days of each export (4/12 and 5/12), which suggests incomplete days.
- **Outlier treatment:** kept genuine heavy users and excluded zero-calorie days
- **Overlapping exports:** used SQL to check for duplicates, merged exact duplicates.

## Key findings
 
**1. Devices are worn most of the day.** On 60.3% of tracked days, users wore the device for 18–24 hours. Another 35.9% covered 12–18 hours, and only 3.9% covered under 12 hours.
 
**2. Activity dips on Sunday.** Average daily steps were highest on Saturday (7,752) and lowest on Sunday (6,607), about 15% lower. Other days ranged from 7,084 to 7,548.
 
**3. Heart rate peaks in the late afternoon.** The overall average was 78.1 BPM. Average heart rate was highest between 4 and 7 pm (about 84–86 BPM). Only 15 of 30 users have heart rate data.
 
**4. Sleep is well logged.** Of logged sleep minutes, 91.9% were asleep, 7.0% restless and 1.1% awake. 25 of 30 users have sleep data.
 
**5. More steps did not mean better sleep.**

| Daily steps | Avg minutes asleep | Avg sleep efficiency |
|---|---|---|
| Under 5,000 | 418.4 | 91.5% |
| 5,000–10,000 | 386.7 | 92.1% |
| Over 10,000 | 373.4 | 90.3% |

![Sleep vs activity](images/sleep_vs_activity.png)
![Average daily step count](images/daily_steps.png)

## Recommendations for Bellabeat Time
 
| Recommendation | Evidence |
|---|---|
| **Market Time as an all-day watch.** | 60% of tracked days cover 18–24 hours of wear, and 25 of 30 users logged sleep. |
| **Win the Sunday slump.** Send Sunday-evening app nudges and a Monday challenge on Instagram and Facebook. | Sunday steps are about 15% below Saturday. |
| **Promote Membership as guidance tailored to activity level.** Don't promise "walk more, sleep better". | A few users far exceed the typical range, and steps barely predict sleep. |

## Limitations
 
- Only 30 users, collected in 2016, and not specific to women.
- No demographic information.
- Heart rate covers 15 users, and sleep tracking time varies widely between users.
- There is no hydration data, so the Spring bottle could not be assessed.
- The sleep-versus-activity result is pooled across users.

## Next steps
 
- Add a second dataset, such as more recent or women-specific data.
- Test the sleep result within each user.
- Examine hourly activity patterns to time marketing messages.
