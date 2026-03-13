# Project Brief — Product Journey Revenue Leakage

## 1. Context

Modern product teams rely on behavioral event data to understand how users interact with their product.  
In ecommerce environments, the user journey typically follows a sequence of actions such as:

view_item → add_to_cart → begin_checkout → purchase

Understanding where users drop off in this journey is critical for identifying UX friction, improving conversion rates, and maximizing revenue.

This project simulates a real analytics engineering workflow designed to support product analytics teams.

The goal is to transform raw event data into structured analytics models that enable investigation of revenue leakage across the user journey.

---

## 2. Business Question

Primary question:

**Where in the user journey is the largest revenue opportunity lost, and what user behaviors characterize those drop-offs?**

This question focuses on two dimensions:

1. **Journey stage**
   - Where users abandon the purchase process

2. **Behavioral patterns**
   - What actions users take before abandoning

By combining these dimensions we can identify potential product or UX friction points.

---

## 3. Dataset

This project uses the **GA4 sample ecommerce dataset**, which contains event-level behavioral data.

Each row represents a user event such as:

- page_view
- view_item
- add_to_cart
- begin_checkout
- purchase

Important characteristics of the dataset:

- Event-based structure
- Nested fields (`event_params`, `items`)
- Session-level behavioral signals
- Ecommerce transaction information

The dataset allows reconstruction of the ecommerce funnel and analysis of user navigation behavior.

---

## 4. Analytical Objective

The analytical objective is to:

1. Reconstruct the user journey
2. Identify where users drop from the funnel
3. Quantify the revenue opportunity associated with those drop-offs
4. Characterize user behavior prior to abandonment

The analysis will focus on identifying patterns such as:

- stages with the highest drop-off
- browsing behavior before abandonment
- device or traffic source differences
- product-level performance

---

## 5. Data Pipeline

The project implements a simplified analytics engineering pipeline:

BigQuery Public Dataset  
→ Parquet Export  
→ AWS S3 Raw Storage  
→ Athena External Table  
→ Snowflake Data Warehouse  
→ dbt Transformations  
→ Product Analytics Models

---

## 6. Planned Data Models

The following modelling layers will be implemented.

### Staging Layer

- `stg_events`
- `stg_event_params`
- `stg_items`

Purpose: normalize the raw GA4 event structure.

### Core Models

- `fct_session_funnel`
- `fct_order_items`
- `dim_products`

Purpose: reconstruct the ecommerce journey and transaction structure.

### Analytical Mart

- `mart_revenue_dropoff`

Purpose: identify where revenue opportunity is lost across the funnel.

---

## 7. Key Metrics

Metrics that will support the analysis include:

- product view → cart rate
- cart → checkout rate
- checkout → purchase rate
- purchase conversion rate
- revenue by funnel stage
- lost revenue opportunity by stage
- average browsing depth before abandonment

---

## 8. Limitations

This analysis uses a public sample dataset and therefore:

- represents simulated ecommerce behavior
- does not include causal experimentation
- cannot fully explain user intent

However, it accurately reflects the types of behavioral signals used in real product analytics environments.