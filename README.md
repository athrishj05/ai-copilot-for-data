AI Copilot for Data Teams is an intelligent assistant that bridges the gap between natural language questions and actionable data insights. Built for enterprise-grade data warehouses, 
it enables analysts, engineers, and executives to query complex databases using plain English, without writing SQL. The system leverages Google’s Gemini generative AI to:
•	Translate natural language prompts into high-performance SQL queries – It understands the database schema dynamically, generates syntactically correct SQLite code, and executes it against a simulated production warehouse.
•	Automatically heal and cleanse query results – A multi pass self healing engine corrects data quality issues: it fixes temporal corruptions, imputes missing values, inverts negative numbers, 
  and attenuates statistical outliers using IQR based clipping, ensuring the dataset is reliable for downstream analysis.
•	Synthesize executive summaries and generate custom visualizations – From the cleaned data, the copilot produces a concise business insight and a fully functional Python plotting script (using Matplotlib/Seaborn) 
  that is executed on the fly, delivering a dynamic dashboard tailored to the user’s question.
•	Resilient pipeline with extensive testing – The system includes a test matrix of real world business questions (e.g., revenue per product, customer ranking, monthly trends) to demonstrate robustness 
  against API rate limits, malformed data, and model errors.
The project simulates a complex enterprise warehouse with customers, orders, products, and support tickets – intentionally seeded with anomalies (nulls, outliers, negative quantities, date corruptions) to stress 
test the self healing capabilities. The copilot acts as a data engineer, analyst, and visualization expert in one, drastically reducing the time from question to answer.
