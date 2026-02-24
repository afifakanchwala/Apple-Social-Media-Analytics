# 🍎 Apple Social Media Analytics for Strategic Branding

## 📌 Project Overview

This project analyzes Apple's multi-platform social media performance to identify high-performing content, optimize campaign strategy, and improve ROI using Excel and Power BI techniques.

The analysis covers:

- Engagement analysis
- Platform efficiency comparison
- Hashtag performance
- Campaign effectiveness & ROI
- Follower growth and retention

---

## 🛠 Tools & Techniques Used

- MS Excel (Advanced)
- Power Query
- Pivot Tables
- Power Pivot
- SUMIFS, AVERAGEIFS
- SORT, FILTER
- INDEX-MATCH
- CORREL
- Conditional Formatting
- Scatter & Line Charts

---

# 📊 Task Breakdown

---

## 🔹 Task 1 – Data Cleaning & Preprocessing

Performed using **Power Query**:

- Removed duplicates
- Standardized date formats
- Standardized platform names
- Converted numeric columns to correct types
- Split hashtags using delimiter

---

## 🔹 Task 2 – Engagement Analysis

### Formulas Used:
- Total Engagement = Likes + Shares + Comments
- Engagement Rate = Total Engagement / Impressions

### Key Analysis:
- Top 10 posts using SORT & FILTER
- Pivot tables for engagement summary
- Conditional formatting for top posts

---

## 🔹 Task 3 – Platform Analysis

### Findings:

- Twitter showed the highest engagement rate.
- YouTube qualified as High Priority platform.
- Instagram did not meet efficiency threshold (0.592 < 0.679).

### Metrics Calculated:
- Engagement Rate per platform
- Engagement vs Ad Spend
- Weekly follower growth (Scatter chart)

  ### 📊 Highest Engagement Rate by Platform

![Highest Engagement Rate](screenshots/highest_engagement_rate.png)

### 📈 Engagement vs Ad Spend

![Engagement vs Ad Spend](screenshots/engagement_vs_Ad_spend.png)

---

## 🔹 Task 4 – Hashtag & Content Strategy

### Key Insights:

- Most used hashtag: **#AppleEvent (80 times)**
- Video & Carousel content drove highest engagement
- Best performing platform-content combination:
  - Twitter + Carousel (14.09% avg engagement rate, count ≥ 10)

    ### 🏷 Most Frequently Used Hashtags

![Apple Hashtags](screenshots/apple_hashtags.png)

### 📊 Platform Content Performance

![Platform Content Analysis](screenshots/platform_content_analysis.png)

---

## 🔹 Task 5 – Campaign Effectiveness

### Calculations:

- Engagement Before vs During Campaign
- Engagement Uplift
- ROI = Total Engagement / Total Spend
- Follower Growth = New Followers - Unfollows

### Results:

- Sustainability Awareness Drive had:
  - Highest ROI
  - Highest follower growth
  - Strongest campaign uplift
    
### 💰 ROI Analysis by Campaign

![ROI Analysis](screenshots/roi_analysis.png)
---

## 🔹 Task 6 – Follower Retention & Loyalty

- Weekly follower growth line chart
- Peak week identification using MAX & INDEX-MATCH
- Moving average smoothing
- Correlation between Ad Spend & Follower Growth using CORREL()

---

# 📈 Key Business Insights

- YouTube and Instagram drive strongest ROI.
- Video content performs significantly better than static formats.
- Campaign periods generate measurable engagement uplift.
- Sustainability campaign delivered highest engagement efficiency.
- Strategic content & platform prioritization improves marketing ROI.

---

## 📂 Repository Structure
Apple-Social-Media-Analytics/
│
├── Apple Marketing Data.xlsx
├── Project solutions.xlsx
├── screenshots/
└── README.md


---

## 🚀 Business Impact

This analysis demonstrates how data-driven decision-making can:

- Optimize marketing spend
- Improve engagement efficiency
- Identify high-performing content strategies
- Maximize follower growth & retention
