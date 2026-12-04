# Nexora – Educational Learning Platform
# Project Documentation

## 1. Project Overview

Nexora is an Educational Learning Platform Analytics project developed using Microsoft Power BI.

## 2. Business Objectives

The main objectives of this project are:

- Analyze student acquisition channels and enrollment trends.
- Evaluate course performance and completion rates.
- Monitor student engagement and learning activity.
- Measure learner satisfaction through course reviews.
- Analyze revenue performance and refund trends.
- Evaluate instructor completion performance.
- Identify business opportunities and provide actionable recommendations.

## 3. Dataset Overview

The project uses multiple datasets representing different business processes within the educational platform.

### Data Tables

| Table | Description |
|---|---|
| Students | Student demographic and acquisition information |
| Enrollments | Student enrollment records |
| Payments | Payment and refund transactions |
| LearningActivity | Student learning activities |
| CourseReviews | Student ratings and course feedback |

These datasets provide the foundation for analyzing student behavior, learning outcomes, and business performance.

## 4. Data Cleaning & Transformation

Data preparation is an essential stage of the analytics workflow.

The objective of this phase is to inspect the datasets, improve data quality, and prepare the data for analysis and visualization.

### Activities

- Data inspection and quality assessment.
- Reviewing missing and duplicate values.
- Checking column names and data types.
- Reviewing data consistency.
- Preparing datasets for analytical use.
- Transforming data using Power Query.

### Tools Used
- Power Query
- Microsoft Power BI

*Note: The detailed list of individual cleaning operations will be documented from the final Power Query steps to ensure technical accuracy.*

## 5. Data Modeling

Data modeling organizes the datasets to support consistent and reliable analysis.

The project includes five main data tables:

- Students
- Enrollments
- Payments
- LearningActivity
- CourseReviews

The data model supports analysis across student acquisition, enrollments, learning activity, reviews, and financial performance.

*Note: Relationship keys, cardinality, and filter directions should be documented after verifying the final Power BI Model View.*

## 6. Data Analysis & DAX

DAX (Data Analysis Expressions) is used to develop analytical calculations and performance indicators in Power BI.

The analysis focuses on:

- Student acquisition analysis.
- Enrollment performance.
- Course completion and dropout analysis.
- Learning activity analysis.
- Instructor performance.
- Learner satisfaction.
- Revenue and refund analysis.

DAX measures support the calculation of business KPIs and enable interactive analysis across different dimensions.

## 7. Key Performance Indicators (KPIs)

The dashboard focuses on the following performance areas:

| KPI / Metric | Business Purpose |
|---|---|
| Total Students | Measure platform student volume |
| Total Enrollments | Monitor enrollment performance |
| Completion Rate | Evaluate course completion |
| Dropout Rate | Monitor learner attrition |
| Active Learners | Understand learner engagement |
| Average Rating | Measure learner satisfaction |
| Net Revenue | Evaluate financial performance |
| Revenue Growth | Monitor revenue trends |

## 8. Dashboard Development

An interactive Power BI dashboard was developed to present analytical findings and support business decision-making.

The dashboard covers the following analytical areas:

- Student Acquisition
- Enrollment Performance
- Courses & Learning
- Learning Activity
- Instructor Performance
- Revenue Performance

The dashboard enables stakeholders to explore performance across different dimensions, including country, year, course, category, and other available filters.

## 9. Business Insights & Recommendations

The following findings were identified from the 2025 dashboard analysis.

### 9.1 Revenue Performance

**Insight:** Net Revenue grew by 45.40% in 2025.

**Evidence:**
- Net Revenue: $255.46K
- Gross Revenue: $274.85K
- Refund Amount: $19.39K
- Net Revenue Growth vs. LY: 45.40%

**Recommendation:**

Review monthly net revenue, revenue by course/category, and payment type to identify the main revenue contributors.

### 9.2 Student Acquisition Channels

**Insight:** Paid Social and Organic Search had the highest displayed student counts in the Egypt 2025 view.

**Evidence:**
- Paid Social: 112 students
- Organic Search: 97 students
- Email Marketing: 7 students

**Recommendation:**

Compare acquisition volume with marketing spend, conversion rates, and downstream enrollment quality before reallocating marketing budgets.

### 9.3 Course Completion & Dropout

**Insight:** Dropout remains a major challenge in the 2025 dashboard view.

**Evidence:**
- Completion Rate KPI: Approximately 47%
- Dropout Rate KPI: 46.25%
- Dropped: 43.47%
- Completed: 44.56%
- In Progress: 6.00%
- Refunded: 5.97%

**Recommendation:**

Analyze dropout by course, category, and level to identify where learners leave and investigate possible contributing factors.

### 9.4 Instructor Completion Performance

**Insight:** Completion performance varied across the instructors displayed in the dashboard.

**Evidence:**
- Faisal Al-Harbi: 72% completion
- Mostafa Gamal: 32% completion
- Difference: 40 percentage points

**Recommendation:**

Compare course mix, learner cohorts, course levels, and engagement patterns to identify practices that may improve completion outcomes.

### 9.5 Learner Satisfaction

**Insight:** Most course reviews were positive, while a meaningful minority were below 4 stars.

**Evidence:**
- Positive Reviews (4–5 stars): 77.81%
- Positive Reviews Count: 547
- Total Reviews: 703
- Average Rating displayed: 4

**Recommendation:**

Analyze lower-rated reviews by course and category to identify recurring experience issues and prioritize improvements.

### 9.6 Revenue Concentration by Course

**Insight:** Some courses contributed substantial net revenue in the 2025 dashboard view.

**Evidence:**
- Data Analyst Career Program: Approximately $49K
- AI Engineer Program: Approximately $34K

**Recommendation:**

Review revenue by course alongside enrollments, refunds, and category performance to understand the contribution of individual courses.

### 9.7 Learning Activity Mix

**Insight:** Recorded Lessons represented the largest displayed learning-hours activity type.

**Evidence:**
- Recorded Lessons: Approximately 11.6K hours
- Live Sessions: 6.2K hours
- Assignments: 3.6K hours
- Quizzes: 3.4K hours

**Recommendation:**

Compare learning activity with course completion to understand how different learning formats relate to learner outcomes.

### 9.8 Course Completion Leaders

**Insight:** UX Research Methods was among the strongest courses for completion in the dashboard view.

**Evidence:**
- UX Research Methods: Approximately 86% completion.

**Recommendation:**

Review course structure and engagement patterns, then compare with lower-completion courses to identify practices worth testing.

## 10. Business Impact

The analysis provides stakeholders with visibility into:

- Revenue growth and financial performance.
- Student acquisition channel performance.
- Course completion and dropout patterns.
- Instructor performance differences.
- Learner satisfaction.
- Course-level revenue contributions.
- Learning activity distribution.

These findings help identify areas that require further investigation and support evidence-based business decisions.

## 11. Recommendations & Next Steps

Based on the analysis, the following actions are recommended:

1. Investigate the main drivers of student dropout.
2. Evaluate acquisition channels using cost and conversion data.
3. Review learner feedback to improve course experience.
4. Investigate differences in instructor completion performance.
5. Monitor revenue contributions across courses.
6. Compare learning activity patterns with completion outcomes.
7. Establish measurable improvement targets and monitor progress.

## 12. Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Data Modeling
- Data Visualization
- Business Analysis

## 13. Project Conclusion

The Nexora Educational Learning Platform Analytics project demonstrates how data analytics can transform educational platform data into meaningful business insights.

By combining data preparation, analytical calculations, KPI monitoring, interactive dashboards, and business storytelling, the project provides a structured approach to understanding platform performance and identifying opportunities for improvement.
