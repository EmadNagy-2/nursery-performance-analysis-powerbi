# Nursery Performance Analysis

A Power BI dashboard and analysis report for a nursery, covering **finance, attendance, retention and marketing** for the school year 2025-26 (September to June). It answers one question: where is the nursery losing money and children, and what should management do first?

> **Note:** the dataset is **illustrative**. It was generated for practice and does not describe a real nursery.

## Business Problem
The nursery runs a small deficit even though most fees are collected. Management needs to know what drives the gap, how full each class is, why children leave, and which marketing channels bring families that stay.

## Dataset
| Item | Count |
|---|---|
| Children | 140 |
| Families | 105 |
| Classes | 4 (Toddlers, Pre-KG, KG1, KG2) |
| Staff | 25 |
| Attendance records | 23,841 |
| Monthly payment records | 1,233 |
| Incidents | 191 |
| Expense lines | 90 |

Period: September 2025 to June 2026 (10 school months, Sunday to Thursday).

## Tools
Power BI · DAX · Data Modeling · Data Storytelling

## Dashboard Preview

### 1. Finance and Occupancy
<img width="1895" height="954" alt="01-finance-occupancy png" src="https://github.com/user-attachments/assets/c9d64426-0656-4b87-9fa7-423a34683e0d" />


### 2. Attendance and Retention
<img width="1895" height="946" alt="02-attendance-retention png" src="https://github.com/user-attachments/assets/f0748c38-cfeb-4169-beac-40c183a9278a" />


### 3. Marketing and Recommendations
<img width="1913" height="947" alt="03-marketing-recommendations png" src="https://github.com/user-attachments/assets/94f839c2-7c2a-46a7-a51f-9d06ce460222" />


## Key Metrics
| Metric | Value |
|---|---|
| Fees collected | 2.45M EGP of 2.63M due (93.0% collected) |
| Net result | -116K EGP (-4.8% of collected fees) |
| Occupancy | 76% (126 active children) |
| Late payments | 16.1%, with 185K EGP still outstanding |
| Dropout rate | 10% (14 of 140 children) |
| Absence rate | 12.0% (peak 18.9% in January) |

## Key Insights

**Finance**
- Expenses (2.56M EGP) exceeded collected fees (2.45M EGP) by 116K EGP. About 86% of the gap falls in September to December.
- Salaries (1.52M) and rent (0.45M) are 77% of all spending.
- Only 73% of payments arrive on time; 16.1% are late, 5.9% partial and 4.9% unpaid.

**Operations**
- Absence peaks in winter: 18.9% in January against 7.3% in June. 73% of absence days are sickness, and fever is the top incident.
- Toddlers lose children fastest: 6 of 24 left (25%), against 6% to 8% in other classes.
- The most common reasons for leaving are fees (4) and relocation (4).

**Growth**
- KG1 is 90% full while KG2 is only 60% full, at the highest fee (2,400 EGP a month).
- Friend referrals and Facebook bring 79 of 140 children (56%). Instagram brings 26 children, but 23% of them left.

## Recommendations
| Priority | Action | Expected impact |
|---|---|---|
| High | Fill empty seats, starting with KG2 | 10 extra KG2 seats are about 240K EGP a year, more than the 116K deficit |
| High | Tighten fee collection | Automatic reminders and a small early-payment incentive. Recovering half of the outstanding amount is about 93K EGP |
| High | Protect the Toddlers class | A settling-in plan and a parent check-in during the first 60 days |
| Medium | Prepare for winter illness | Stricter hygiene routine and a clear sick-child policy from November |
| Medium | Double down on what works in marketing | Parent-referral reward, keep Facebook, review Instagram targeting |
| Medium | Review cost structure | Check staff-to-child ratios per class. Every 1% saved is about 26K EGP |

## Definitions
- **Collection rate:** fees collected / net fees due (after sibling discount, transport fee included).
- **Net result:** fees collected minus recorded operating expenses. It excludes other income, depreciation and owner withdrawals.
- **Dropout rate:** children who left / all children enrolled during the year.
- **Occupancy:** active children / class capacity.
- **Absence rate:** absent records / all attendance records.

## Limitations
- The data is generated for practice, not taken from a real nursery.
- Capacity figures (25 Toddlers, 40 Pre-KG, 50 KG1, 50 KG2) are assumptions. Real licensed capacity would change the occupancy and the KG2 estimate.
- Dropout by class and channel rests on only 14 children who left, so differences are signals to monitor, not proof.
- The estimates assume fees stay unchanged and seats are filled for the full 10-month year.

## Repository Structure
```
├── Dashboard/       Power BI report (.pbix) and dashboard PDF
├── Data/            Source data files
├── Documentation/   Full performance report (PDF)
└── Images/          Dashboard screenshots
```

## How to Open
Download the `.pbix` file from `Dashboard/` and open it with Power BI Desktop. The full written analysis is in `Documentation/Nursery_Performance_Report.pdf`.

*Prepared by Emad Nagy, Data Analyst.*
