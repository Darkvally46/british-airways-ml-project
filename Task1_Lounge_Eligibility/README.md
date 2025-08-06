# 🛫 British Airways – Task 1: Lounge Eligibility Lookup Table + Justification

This folder contains my solution to **Task 1** from the **British Airways Data Science Virtual Internship** hosted by Forage.

---

## 📊 Task Summary

The goal of this task is to help British Airways estimate how many passengers are eligible to use each of its lounges at **London Heathrow Terminal 3**, by building a **Lounge Eligibility Lookup Table** and providing a **business justification**.

---

## 🎯 Objective

- Analyze flight schedules and customer tiers to estimate eligibility.
- Group flights meaningfully to simplify predictions.
- Justify assumptions, logic, and scalability of your approach.

---

## 📁 Files Included

| File Name                        | Description                                                                 |
|----------------------------------|-----------------------------------------------------------------------------|
| `Lounge_Eligibility_Input.xlsx` | Raw or grouped data used to estimate eligibility per flight or customer    |
| `Lounge_Eligibility_Result.xlsx`| Final lookup table with eligibility percentages and justification |

---

## 🧠 Approach & Logic

### 🔹 Flight Grouping Strategy:
- Grouped flights based on **destination region**, **departure time window**, and **flight frequency**.
- Ensures that groupings are both **manageable** and **relevant to customer behavior patterns**.

### 🔹 Assumptions:
- Assumed a typical Tier distribution per group based on BA's customer demographic insights.
- Assumed lounge capacity constraints and typical business/first class availability.
- Assumed that frequent fliers are more likely on high-traffic routes and at peak times.

### 🔹 Why This Model Works:
- Scales well to unknown flight schedules by grouping based on stable features (region/time).
- Provides BA leadership with a **data-driven framework** for resource and capacity planning.
- Allows simple adjustments in assumptions to model different scenarios.

---

## ✅ Outcome

✔️ Completed the eligibility table with meaningful grouping and tier-based logic  
✔️ Provided business reasoning for each assumption and grouping  
✔️ Created a scalable model for future flight schedules

---

## 📜 Disclaimer

> This simulation is part of the **British Airways Virtual Experience Program** on **Forage**.  
> All data and materials are used for **educational and portfolio purposes only**.

