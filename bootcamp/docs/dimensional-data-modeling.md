# Complex Data Types and Cumulation

![1-1](images/Lecture1-1.png)

## Master Data
- Master data is the consistent, non-transactional, core business data that defines key entities like customers, products, and employees. It is shared widely across enterprise systems and acts as the "source of truth" providing context for transactions
- Eg: 
    - A retail business with many branches nationwide uses different systems to manage customer, product, supplier, and employe information. This system is not synchronized, so it is prone to errors and confusion, affecting business operations. To solve this problem, the business decided to implement MDM (Master data management).

    - The MDM implementation process involves collecting data from all systems into a centralized "data warehouse." Then, the data is cleaned to remove duplicate, incomplete, or erroneous entries.

    - The final data is standardized into a uniform format, ensuring consistency. The MDM system maintains an accurate and reliable database for departments to use, serving management and business purposes.

## Cumulative Table Design
- Cumulative table design is a powerful data modeling technique that tracks historical state, metrics, or totals by incrementally merging daily data with a running, long-term table. It uses FULL OUTER JOIN and COALESCE to combine "today's" data with "yesterday's" data, creating an efficient, comprehensive view that avoids expensive daily recalculations for large time frames
- Core concepts:
    - Purpose: To track the state of an asset, user, or metric over time without scanning the entire history repeatedly.
    - Common Use Cases: User activity tracking, cumulative sales, inventory management, and long-term trends.
- Advantages:
    - Performance: Drastically improves query speeds for long-term trends by eliminating repetitive, heavy aggregations.
    - Reduced Cost: Significantly reduces compute costs by aggregating incrementally (often by 95%+).
    - Historical Consistency: Maintains an accurate historical record of changes.

## Cumulative Tables vs. Daily Snapshots
- “How do you track data changes over time?” Two common methods are Daily Snapshots and Cumulative Tables. 
- [More details](https://www.linkedin.com/posts/akshay-kumar-93759615a_dataengineering-interviewtips-bigdata-activity-7239722994896396290-8oil?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFW7eR4B35gueAiPbMP75hLPUCO26y-FTxg)