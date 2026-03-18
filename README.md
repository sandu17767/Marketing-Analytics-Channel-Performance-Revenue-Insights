# 📊 Marketing Analytics: Channel Performance & Revenue Insights

## 📌 Project Overview

This project analyzes marketing channel performance using the Google Analytics BigQuery dataset.


⚡ Key Insight: The best channel is not the one with the most traffic or highest conversion — it's the one that balances both.

The goal is to understand which marketing channels truly drive **business growth**, not just traffic.


Rather than focusing only on visits, this analysis evaluates user behavior, conversions, and revenue to determine the real value of each channel.

---

## 🎯 Business Problem

Companies invest in multiple marketing channels such as organic search, paid ads, referral traffic, and direct visits.

However, not all channels contribute equally to revenue.

The key question is:

> Which marketing channels actually drive revenue and sustainable growth?

This analysis helps identify where to invest, what to optimize, and what to reconsider.

---

## 🗂 Dataset & Schema

The dataset comes from Google Analytics (BigQuery) and represents website sessions.

Each row corresponds to a single user visit.

### Key Fields

- **date** → when the user visited the website  
- **fullVisitorId** → unique identifier for each user  
- **trafficSource.source** → where the user came from (e.g. Google, YouTube)  
- **trafficSource.medium** → type of marketing channel (organic, cpc, referral, direct)  
- **transactions** → number of purchases in that session  
- **revenue** → total revenue generated from that session  

In simple terms, this data shows **who visited the website, where they came from, and whether they converted**.

---

## 🧠 Analytical Approach

### Step 1: Understanding Traffic

Users were segmented by marketing channel to understand how traffic is distributed.

This answers:
- Which channels bring the most users?

---

### Step 2: Measuring Performance

For each channel, the following were calculated:

- Users → number of unique visitors  
- Transactions → number of purchases  
- Revenue → total business value generated  

This shifts focus from traffic to **actual impact**.

---

### Step 3: Building Metrics

To evaluate quality:

- **Conversion Rate = Transactions / Users**

This measures how effectively each channel converts visitors into customers.

---

### Step 4: Channel Comparison

Data was grouped by marketing channel to compare performance.

This allows us to identify:
- High-volume channels  
- High-conversion channels  
- High-revenue channels  

---

## 📈 Key Findings

### Direct
- Users: 275K
- Revenue: $1.33M
- Conversion: 3.3%

High volume combined with strong conversion makes Direct the primary revenue driver.

---

### Referral
- Users: 239K
- Revenue: $47K
- Conversion: 0.13%

Despite high traffic, this channel contributes very little revenue, indicating low-quality users.

---

### Organic
- Users: 195K
- Revenue: $241K
- Conversion: 1.13%

Strong traffic source with moderate conversion performance.

---

### Affiliate
- Users: 13K
- Revenue: $654
- Conversion: 0.06%

Very low contribution to revenue.

---

### CPC
- Users: 9.8K
- Revenue: $27K
- Conversion: 2.5%

Balanced performance but not a major driver.

---

### CPM
- Users: 4K
- Revenue: $130K
- Conversion: 3.7%

Highest conversion rate, indicating high-quality users, but limited by low volume.

---

## 🔍 What This Means

### Volume vs Efficiency

- Direct combines high volume with strong conversion → highest revenue  
- CPM has the highest conversion but lacks scale  

---

### High Traffic ≠ High Revenue

- Referral brings a large number of users  
- But generates minimal revenue  

---

### High Conversion ≠ Best Channel

- CPM converts the best  
- But low user volume limits total business impact  

---

## 💡 Business Insights

- Direct is the strongest channel overall due to its balance of volume and conversion  
- CPM is the most efficient channel in terms of user quality  
- Referral and Affiliate channels underperform significantly  

---

## 🚀 Recommendations

- Invest more in Direct as the main revenue driver  
- Scale CPM campaigns to leverage high-quality traffic  
- Optimize Organic and CPC to improve conversion rates  
- Re-evaluate Referral and Affiliate channels  

---

## ⚠️ Limitations

- Google Analytics data may include tracking gaps (e.g. missing attribution)  
- Revenue is measured at session level, not customer lifetime  
- No campaign-level breakdown available  
- Assumes all conversions have equal value  

---

## 📊 Future Work

- Customer segmentation (new vs returning users)  
- Cohort analysis (retention over time)  
- Campaign-level performance analysis  
- Funnel analysis to identify drop-off points  

---

## 🧠 Key Takeaways

- Traffic alone is not a reliable performance metric  
- Conversion rate reveals user quality  
- The best channel balances volume and efficiency  
- High-performing channels can be scaled for growth  
- Data-driven insights enable better marketing decisions


