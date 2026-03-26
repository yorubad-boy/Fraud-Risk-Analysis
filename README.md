# Building a Fraud Risk Monitoring Dashboard for a Digital Payments Company
## Introduction
As digital payments continue to grow across mobile apps, web platforms, and POS systems, fraud risk has become one of the most critical challenges facing fintech companies. The same speed and convenience that enable seamless transactions also create opportunities for fraudsters to exploit weak controls, timing gaps, and behavioral blind spots.

In this project, I built a fraud risk monitoring dashboard for Monetrust, a fictional digital payments company. The goal was not to create a predictive fraud model, but to design a decision-support dashboard that helps stakeholders understand where fraud exists, how it behaves, and which segments require attention.

This article walks through the data, design decisions, insights, and business implications behind the dashboard.

## Project Objective
The dashboard was designed to answer a simple but powerful question:

“If I were a fraud or risk manager, what would I need to see to act quickly and confidently?”

More specifically, the objectives were to:

• Monitor transaction and fraud performance at a high level

• Identify risk concentration across channels, devices, regions, and time

• Evaluate how well risk scoring aligns with actual fraud outcomes

• Highlight areas where fraud detection may be missing cases

• Present insights in a way that is accessible to non-technical stakeholders

## Dataset Overview
The analysis is based on a synthetic transaction dataset created to reflect real-world fintech behavior.

## Dataset characteristics:
• 15,000 transactions

• 13 variables

• One full calendar year of activity

• Mix of numerical, categorical, and datetime fields

## Key fields include:
• Transaction amount and type (card, transfer, POS, ATM)

• Channel and device type (mobile, web, POS; Android, iOS, browser)

• Customer attributes (region, age)

• Risk indicators (risk score, international flag)

• Fraud outcome (fraud vs non-fraud)

Importantly, the dataset intentionally includes imperfect patterns, such as confirmed fraud cases with low risk scores. This mirrors real-world conditions where fraud detection systems are never 100% accurate.

## Dashboard Structure
The dashboard is split into two pages, each serving a distinct purpose.

## Page 1: Executive Overview
This page answers the “What is happening?” question.

It focuses on scale, exposure, and high-level performance.

## Page 2: Fraud Monitoring
This page answers the “Why is it happening?” question.

It focuses on behavior, segmentation, and risk drivers.

This separation ensures clarity for executives while still supporting deeper analytical exploration.

## Key Metrics Tracked
Across both pages, the dashboard tracks:

• Total transactions

• Total transaction amount

• Fraud transaction count

• Fraud rate

• Total fraud amount

• Year-over-year movement for key KPIs

These metrics provide immediate context before drilling into patterns.

## Page 1 Insights: Executive Overview

### Growth vs Risk
Transaction volume and total transaction value show strong year-over-year growth, indicating business expansion. Fraud transactions and fraud amount also increase, which is expected as volume scales.

However, the fraud rate remains relatively stable, suggesting that fraud growth is largely volume-driven rather than systemic.

### Fraud by Transaction Type
ATM withdrawals and POS transactions show slightly higher fraud rates compared to card payments and transfers. This indicates that semi-physical transaction environments may carry higher operational risk.

### Regional Distribution
Fraud rates across regions remain fairly consistent, with only modest variation. This suggests fraud activity is not geographically concentrated, reducing the likelihood of location-based exploitation at scale.

### Risk Band vs Fraud Outcome
High-risk transactions account for the majority of confirmed fraud cases, validating the usefulness of the risk scoring framework.

However, fraud is still present in medium- and low-risk bands, highlighting false negatives and reinforcing the need for continuous calibration.

## Page 2 Insights: Fraud Monitoring
