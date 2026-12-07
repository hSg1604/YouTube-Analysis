# YouTube Analysis – Power BI Dashboard

## Project Overview

**YouTube Analysis** is an interactive Power BI dashboard designed to explore YouTube performance across different content categories. The report provides an overview of key channel and video metrics, helping users compare categories and understand patterns in views, engagement, subscribers, likes, comments, and video duration.

The project is built in **Microsoft Power BI Desktop** and is saved as a `.pbix` file.

## Project Objectives

- Compare YouTube performance across content categories.
- Explore views and engagement by category.
- Review subscriber, like, and comment metrics.
- Examine the relationship between video duration and engagement.
- Present key performance indicators in an interactive dashboard.

## Tools & Technologies

- **Microsoft Power BI Desktop** – dashboard development and data visualization
- **Power Query** – data preparation within Power BI, if used in the project
- **DAX** – measures and calculations used by report visuals

## Dashboard Pages

The PBIX report contains three pages:

### 1. YouTube Analysis

This page provides category-level comparisons using:

- Clustered bar chart: category-wise average views
- Clustered column chart: total videos by category
- Scatter chart: total videos, average views, and average engagement by category
- Donut chart: distribution of total videos by category

### 2. YouTube Analysis – Engagement Details

This page explores engagement and audience metrics using:

- Line and clustered column combo chart: category-wise average comments and average likes
- Pivot-style table: average comments, engagement, likes, and views by category
- Bar chart: subscriber count by category
- Scatter chart: average video duration versus average engagement

### 3. YouTube Performance Overview

This page presents high-level performance indicators and a category comparison:

- Average Engagement
- Average Subscribers
- Average Views
- Average Duration (Minutes)
- Column chart: category overview using average views

## Key Metrics

The report references the following metrics:

| Metric | Description |
|---|---|
| Total Videos | Number of videos represented in the category data |
| Average Views | Average views across the relevant category |
| Average Engagement | Engagement metric used in the report |
| Average Subscribers | Average subscriber count |
| Average Likes | Average likes |
| Average Comments | Average comments |
| Average Duration (Min) | Average video duration in minutes |

*Metric definitions and calculations should be checked against the underlying model and DAX expressions before being reused in another report.*

## Data Model

The report visuals reference a table named **`category_summary`**. Fields visible in the report include:

- `category`
- `avg_views`
- `avg_comments`
- `avg_subscriber_count`

The report also references measures named **Average Engagement**, **Average Subscribers**, **Average Views**, **Average Likes**, **Average Comments**, **Avg Duration (Min)**, and **Total Videos**.

The README describes the fields and measures visible in the report definition. It does not assume additional source columns or undocumented calculation logic.

## Interactive Features

- Category-based comparisons across multiple visual types.
- Cross-visual filtering and highlighting where supported by the report.
- Page navigation buttons between report pages.
- Dark report theme.

## How to Open the Project

1. Download or clone this repository.
2. Make sure **Microsoft Power BI Desktop** is installed.
3. Open `YouTube Analysis.pbix` in Power BI Desktop.
4. If Power BI prompts for data-source access or credentials, reconnect the required source.
5. Refresh the data if the original source is available and a refresh is required.

## Repository Structure

```text
YouTube-Analysis/
│
├── YouTube Analysis.pbix
└── README.md
```

## Dashboard Preview

Add screenshots of your report here after publishing the project to GitHub.

For example:

```markdown
![YouTube Performance Overview](images/performance-overview.png)
![YouTube Analysis](images/youtube-analysis.png)
![Engagement Details](images/engagement-details.png)
```

## Key Takeaway

This project demonstrates how Power BI can be used to build a multi-page, interactive dashboard for comparing YouTube performance metrics across content categories.

---

**Project:** YouTube Analysis  
**File:** `YouTube Analysis.pbix`  
**Tool:** Microsoft Power BI Desktop

# YouTube-Analysis
