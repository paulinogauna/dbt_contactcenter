Snowflake is secure by default. MFA is enforced for all Snowsight users. The process below explains how to set your password,  set up MFA, and then log in to your Snowflake account.
storage y compute operan están separados, organiza speed, cost y escalamiento
una sola copia central de los datos mientras compute engine corren separados, no escalan juntos storage y compute
comprimida y lista para q sea utilizada
virtual warehouses provide de compute
cloud services, autentication, query optimization, metadata, control y todo trabajando junto

cada microparticion tiene min y max values, null counts, distintcs counts
virtual warehouses son clusters independientes con su propia cpu, memoria y temporary storage

Snowflake splits storage and compute into independent layers. All your data lives in a central, optimized storage layer, while any number of compute engines (called warehouses) can access it without interfering with each other. You can scale compute up or down as needed, and only pay for what you use.

It’s like having one well-stocked pantry, but as many kitchens as you need—each team can cook their own meal without waiting for someone else to finish.

A micro-partition is a small, compressed chunk of data (50–500 MB uncompressed) that Snowflake creates automatically as data is loaded.

Warehouses come in t-shirt sizes (XS–6XL); each size up doubles compute power and cost, letting you match resources to workload.

You pay per second while a warehouse is running, with auto-suspend and auto-resume to control costs; cache is lost when suspended.

Warehouses are sized from X-Small to 6X-Large. Each step up doubles both compute power and credit cost, so you can scale up for complex queries or down for lighter work.

You can resize a warehouse at any time - even while queries are running. Existing queries finish at the old size, and new ones use the new size, with no disruption.

Auto-Suspend/Resume and Caching
Warehouses only consume credits while running. Auto-suspend turns them off after inactivity, and auto-resume brings them back online in seconds for the next query.

Each running warehouse maintains a cache of recently accessed data for faster queries. Suspending a warehouse drops the cache, so there’s a tradeoff between saving credits and keeping queries fast.

Standard warehouses are the default compute option for most SQL workloads. They come in Gen1 and Gen2 versions—Gen2 offers faster hardware at a higher credit rate, and is the default in the regions where it is available. You can size Gen1 from XS to 6XL and Gen2 from XS to 4XL.

You can scale up for complexity or out for concurrency with multi-cluster options.

Billing is per second while running, with auto-suspend and resume. To switch to Gen2, use ALTER WAREHOUSE SET GENERATION = '2' or specify it when creating a new warehouse. Test your own queries to see if Gen2’s speed offsets its higher rate.

Snowpark-optimized warehouses are built for memory-intensive tasks like machine learning, large data transformations, or heavy user-defined functions in Python or Java. They have more memory per node than Standard warehouses, but use the same sizing model.

Choose Snowpark-optimized when your workload needs more memory than compute, especially for advanced analytics or data science projects. You won’t need these for basic SQL, but they’re essential as your data processing grows more complex.

Interactive warehouses are designed for always-on, low-latency workloads—think dashboards or applications where users expect sub-second response times. They support high concurrency and are ideal for powering data APIs or BI tools.

These warehouses are always running, with a 24-hour minimum billing period. Use Interactive when you need guaranteed speed and availability for many simultaneous users.

Adaptive warehouses use a fundamentally different billing model: you pay only for the compute each query actually consumes, not for clock time. There’s no idle cost and no 60-second minimum—charges start when a query runs and stop when it finishes.

Admins can set MAX_QUERY_PERFORMANCE_LEVEL (controls per-query speed) and QUERY_THROUGHPUT_MULTIPLIER (controls concurrency). Adaptive is best for mixed or spiky workloads, but requires Enterprise Edition.

SPCS (Snowpark Container Services) compute pools provide container-based compute for running applications, machine learning models, or notebooks. They’re not used for standard SQL queries, but are available for advanced scenarios.

Choose SPCS when you need to run containerized workloads directly in Snowflake, such as deploying ML models or supporting complex app logic.


Your role determines what actions you can perform and what data you can access in Snowflake.

Use SHOW SCHEMAS to list all schemas in a database, and SHOW TABLES IN SCHEMA to see tables in a specific schema.
comandos
USE ROLE {{my_role}};
CREATE WAREHOUSE IF NOT EXISTS {{my_wh}}
  WAREHOUSE_SIZE = XSMALL AUTO_SUSPEND = 60 AUTO_RESUME = TRUE INITIALLY_SUSPENDED = TRUE;
USE WAREHOUSE {{my_wh}};
-- Your personal database + the schema(s) this lab writes to
CREATE DATABASE IF NOT EXISTS {{my_db}};
CREATE SCHEMA IF NOT EXISTS {{my_db}}.SANDBOX;
CREATE SCHEMA IF NOT EXISTS {{my_db}}.STAGING;
-- Read from the shared, read-only course data
USE DATABASE PLATPLUS_DB;
USE SCHEMA ROASTERY_SALES;

These are context functions — each returns one piece of your current session: CURRENT_USER(), CURRENT_ROLE(), CURRENT_WAREHOUSE(), CURRENT_DATABASE(), and CURRENT_SCHEMA(). They're handy any time you're unsure where a query will run. See the context functions reference.

Plotly is a charting library pre-installed in Snowflake Notebooks — pass it a table and specify which columns map to x and y; it renders an interactive bar chart you can hover over. A quick look at sales by store — your first inline chart.

CoCo
CoCo is Snowflake’s AI assistant for technical users. It is designed to help you write, explain, and refine SQL or code. CoCo is ideal for anyone who needs to generate queries, debug code, or automate complex data tasks. It’s your go-to tool for hands-on, code-driven work.

With CoCo, you can quickly turn business questions into working SQL, get explanations for complex queries, and iterate on your code—all within a secure, governed environment.
CoWork is built for business users who want to explore data and generate insights without writing SQL. CoWork provides a natural-language interface for asking questions, producing charts, and summarizing findings. CoWork is perfect for creating reports, visualizations, and sharing results with stakeholders.

CoWork is powered by Cortex Agents, which orchestrate an LLM to interpret user intent, select the right tools (Cortex Analyst for querying semantic views, Cortex Search for unstructured data, and custom tools for user-defined functions/procedures), and synthesize trustworthy, traceable answers with built-in visualizations, tables, or generated documents.

Many teams use both CoCo and CoWork together for seamless collaboration. For example, a developer might use CoCo to build and validate a data model, then a business analyst can explore that model and generate reports in CoWork. This integrated approach ensures technical accuracy and business relevance.

By leveraging both tools, organizations can bridge the gap between technical and non-technical users, making data-driven decision-making accessible to everyone in the workflow.
Both CoCo and CoWork inherit Snowflake’s robust governance features, including role-based access control (RBAC), data masking, and audit trails. This means that every action you take with these assistants respects your existing permissions and security policies.

No matter which tool you use, sensitive data stays protected and all activity is tracked for compliance and accountability.

CoCo and CoWork are context-aware, meaning they understand your current environment—databases, schemas, tables, and user roles. This grounding ensures that AI-generated answers are relevant to your actual data and business logic.

By operating within your Snowflake environment, both assistants provide accurate, meaningful insights tailored to your organization’s needs.

Security
Security is built into the foundation of both CoCo and CoWork, not added as an afterthought. All data processing happens within your Snowflake account, so nothing sensitive leaves your environment or is used to train external models.

This approach protects your data from unauthorized access and ensures compliance with enterprise security standards.

The quality of your prompt directly affects the SQL CoCo generates. If you ask a vague question, you’ll get a vague—or even incorrect—result. Being specific about what you want ensures CoCo’s output is much closer to your real business need, saving you time and reducing the need for revisions.
coco Use Quick-Edit to make targeted changes to your query without rewriting the whole thing. This saves time and helps you iterate rapidly.
Highlight any part of your SQL and use Explain to see what each clause does. This is especially helpful for learning and catching subtle mistakes.
Always use @-mentions to specify the exact table or schema you want CoCo to use. This grounds the AI in your real data structure, reducing errors.
Never assume the output is correct. Compare results to your expectations and known data to ensure accuracy before sharing or acting on the answer
Generative AI is non-deterministic. Read the SQL and sanity-check the results before you trust the numbers.

What is CoCo?
CoCo is an AI-driven intelligent agent integrated into the Snowflake platform, and exposed in the Snowsight interface. It is optimized for complex data engineering, analytics, machine learning, and agent-building tasks. It uses an autonomous agent framework to interact directly with your Snowflake environment, with deep understanding of Snowflake's Role-Based Access Control (RBAC), schemas, and best practices.

It can:

Generate SQL and Python code from natural language descriptions
Explain existing code - paste something in and ask "what does this do?"
Help with data exploration - ask it about your tables, stages, and schemas
Debug errors - paste an error message and ask for help

 What to watch for: CoCo should surface LISTAGG — a Snowflake aggregate function that concatenates text values into a single delimited string per group. It will also point you to the Snowflake aggregate functions reference. Read the explanation before running anything.

/skill list

The warehouse skill specialises in Snowflake compute: sizing, generations (Gen1 vs Gen2 vs Adaptive), credits, performance tuning, and DDL. Ask CoCo to elaborate on the skills capabilities.

/warehouse I created an XSMALL warehouse with AUTO_SUSPEND=60 and AUTO_RESUME=TRUE. I'm running SQL analytics queries that join a few tables with a couple of thousand rows each. Is this the right size and configuration for this kind of workload? What does it cost per hour?

Dynamic tables are tables whose contents are defined by a SELECT query. Snowflake runs that query on a schedule and keeps the results up to date for you, refreshing incrementally (processing only changed rows) when it can. You get a pipeline without writing streams, tasks or MERGE logic, and you can chain dynamic tables together so Snowflake refreshes them in dependency order.

Why TARGET_LAG is crucial:

It sets how fresh the data is. It's the maximum time the table may fall behind its source tables, and Snowflake schedules refreshes to stay within it. The minimum is 1 minute.
It sets the cost. A shorter lag means more frequent refreshes and more warehouse time. A longer lag means fewer refreshes and lower cost.
It controls chained pipelines. A table can't be fresher than the tables it reads from. With TARGET_LAG = DOWNSTREAM, an intermediate table refreshes only when a table built on it needs fresh data.
It's a target, not an exact cron schedule. A refresh can come early, and it can miss the target if the warehouse is undersized.

📘 What is TARGET_LAG? It tells Snowflake the maximum acceptable staleness for the dynamic table's data. TARGET_LAG = '1 hour' means: "recompute the underlying query whenever the result is more than one hour old." Snowflake handles the scheduling — you just declare how fresh you need it.
CREATE SCHEMA IF NOT EXISTS LEARNER_DB.LAB;

CREATE OR REPLACE DYNAMIC TABLE LEARNER_DB.LAB.MOM_REVENUE
  TARGET_LAG = '1 hour'
  WAREHOUSE = LEARNER_WH
  REFRESH_MODE = AUTO
  INITIALIZE = ON_CREATE
AS
WITH monthly AS (
    SELECT DATE_TRUNC('month', order_ts)::DATE AS order_month,
           SUM(total_amount)                   AS revenue,
           COUNT(*)                            AS order_count
    FROM PLATPLUS_DB.ROASTERY_SALES.ORDERS
    GROUP BY order_month
)
SELECT order_month,
       revenue,
       order_count,
       LAG(revenue) OVER (ORDER BY order_month)            AS prev_month_revenue,
       revenue - LAG(revenue) OVER (ORDER BY order_month)  AS mom_change,
       ROUND(100 * DIV0NULL(revenue - LAG(revenue) OVER (ORDER BY order_month),
                            LAG(revenue) OVER (ORDER BY order_month)), 2) AS mom_change_pct
FROM monthly;

role:A collection of privileges that define what actions can be performed. Example: ANALYST_RL lets you query tables.
Permission to perform a specific action on a specific object. Example: SELECT on a table allows reading its data.
ownership: The role that created an object and has full control over it. Example: The owner can grant or revoke privileges on a table.

Privileges Granted to Roles
Privileges are specific permissions, like SELECT or USAGE, that determine what actions can be taken on which objects. In Snowflake, you never grant a privilege directly to a user—privileges are always granted to a role using SQL like GRANT SELECT ON TABLE my_table TO ROLE analyst_rl.

This ensures that permissions are managed centrally and can be reused across multiple users.

Roles Granted to Users
Roles are collections of privileges. Once privileges are assigned to a role, that role is then granted to users. For example, GRANT ROLE analyst_rl TO USER alice; gives Alice all the privileges associated with the analyst_rl role.

Users can have multiple roles and can switch between them as needed, controlling what they can see and do in Snowflake.
Ownership and Its Significance
Every object in Snowflake has an owner - usually the role that created it. The owner has full control, including the ability to grant or revoke privileges on the object.

Ownership is important because only the owner can transfer ownership or manage access at the most granular level.

Secondary roles are additional roles that a user can have active in a session, in addition to their primary role. By default, Snowflake now activates all your granted roles at once, giving you the combined privileges of each.

This means you can access more objects without switching roles, but it can also make troubleshooting access issues more complex.
With all secondary roles active, you see the union of privileges from every role you have. If you want to test what a single role can see, use USE SECONDARY ROLES NONE to isolate just your primary role’s privileges.

To see which roles are active, use SELECT CURRENT_SECONDARY_ROLES(). Switch between ALL and NONE with USE SECONDARY ROLES ALL or USE SECONDARY ROLES NONE as needed.

This is essential for least-privilege testing and for accurately diagnosing access problems.

Important: CREATE privilege is never inherited through secondary roles. For object creation, you must switch to the role that has CREATE directly.

What Are Database Roles?
Database roles are roles scoped to a single database. They cannot be granted directly to users—instead, they’re granted to account roles, which are then granted to users.

Snowflake provides built-in database roles, like SNOWFLAKE.CORTEX_USER and SNOWFLAKE.AI_FUNCTIONS_USER, to control access to platform features.

USE ROLE switches your active role in the current session. This instantly changes what objects you can see and what actions you can perform. For example, switching from an admin role to an analyst role may make certain tables disappear from view, demonstrating how access is determined by your current role.

By using USE ROLE, you can simulate exactly what another user or role can see. This is crucial for reproducing access issues and verifying that a grant has fixed the problem.

SHOW GRANTS TO USER lists all roles assigned to a user, while SHOW GRANTS TO ROLE reveals all privileges granted to a specific role. You can also use SHOW GRANTS ON OBJECT (like a table or schema) to see which roles have access to that object.

These commands let you trace the privilege chain and quickly spot any missing links. They are your primary tools for diagnosing why access is failing.

By combining USE ROLE and SHOW GRANTS, you can systematically check each level of the access hierarchy—database, schema, and table. If a privilege is missing at any level, the object will be invisible to the role.

This approach helps you avoid over-granting and ensures you only request or apply the minimum permissions needed to restore access.
para diagnosis problema de acceso:
List Your Roles
Run SHOW GRANTS TO USER your_user; to see all roles assigned to your user. This helps you understand your current access landscape.
Reproduce the Error
Switch to the role experiencing the problem using USE ROLE. Try the query that fails. This confirms the issue is role-specific.
Check Role Privileges
Use SHOW GRANTS TO ROLE your_role; to view all privileges granted to the role. Look for missing SELECT or USAGE privileges.
Trace the Hierarchy
Check for USAGE on the database, USAGE on the schema, and SELECT on the table. Missing any of these will block access. Use SHOW GRANTS ON DATABASE, SCHEMA, and TABLE as needed.
Identify the Missing Grant
Document which privilege is missing. This pinpoints exactly what needs to be granted to resolve the issue.
When troubleshooting, always check if secondary roles are active. If you’re seeing unexpected access, use SELECT CURRENT_SECONDARY_ROLES(); to see which roles are in play. Switch to USE SECONDARY ROLES NONE for a true single-role test.
For database roles, remember that granting the database role to an account role is required before users can benefit. Use GRANT DATABASE ROLE syntax to assign these roles appropriately, and always verify access from the intended user’s perspective.


The system-defined role hierarchy:

ACCOUNTADMIN
  ├── SECURITYADMIN  (manages grants + roles)
  │     └── USERADMIN  (manages users)
  └── SYSADMIN  (manages warehouses + databases)
        └── custom roles (yours!)
              └── PUBLIC  (everyone)

You can activate secondary roles to combine privileges from multiple roles in one session:

USE SECONDARY ROLES ALL;
Default behaviour: In this lab environment (and which is not a Snowflake default) Secondary roles are OFF (NONE) when a new session starts. You only get your primary role's privileges unless you explicitly activate secondary roles. This is a deliberate security design for these labs — access is opt-in, not automatic.

Options:

Command	What it does
USE SECONDARY ROLES ALL	Activates all roles granted to you
USE SECONDARY ROLES NONE	Deactivates all secondary roles (back to primary only — the default)
USE SECONDARY ROLES (ROLE_A, ROLE_B)	Activates only specific named roles
REVOKE is the inverse of GRANT — access can be removed just as easily as it's given. If a project ends or a team member changes roles, privileges get revoked.

Credit is the basic unit of Snowflake compute consumption; credits measure how much compute or AI processing you use.

Billing rate is the number of credits charged per hour for a warehouse, based on its size and type.
Each time you increase your warehouse size, the credit cost per hour doubles. For example, an standard Gen 1 X-Small warehouse costs 1 credit per hour, a Small costs 2, a Medium costs 4, and so on up to 6X-Large. This simple rule helps you quickly estimate how scaling up impacts your spend.

Always choose the smallest size that meets your workload needs—oversizing leads to unnecessary costs without added benefit.
Snowflake bills warehouses by the second, but each time a warehouse starts, you’re charged for at least 60 seconds. If your query runs for 10 seconds, you still pay for a full minute. If it runs for 90 seconds, you pay for exactly 90 seconds.

Frequent starts and stops can add up, so it’s important to set auto-suspend thoughtfully to avoid paying the minimum charge repeatedly.
Auto-suspend automatically pauses your warehouse after a period of inactivity, stopping credit charges. Auto-resume restarts the warehouse when a new query comes in, making the process seamless for users.

However, if your auto-suspend is set too short, you might trigger frequent restarts and pay the 60-second minimum multiple times, wasting credits instead of saving them.
Configure auto-suspend to pause your warehouse after 5-10 minutes of inactivity. This range works well for most workloads, balancing cost savings and performance.
Monitor for Idle Time
Regularly check if your warehouse is staying active or sitting idle. Adjust the auto-suspend timer if you notice frequent unnecessary restarts or long idle periods.
Try to prevent your warehouse from suspending and resuming too often. Each restart triggers the 60-second minimum billing, which can add up if not managed carefully.
Periodically assess if your warehouse is over- or under-provisioned. Scale down if you’re consistently underutilizing resources, or scale up if queries are slow due to insufficient size.

The metadata cache holds information about data structure and statistics, helping Snowflake quickly prune unnecessary data during queries.

Recall the discussion on micro-partitions from the Architecture section of this course. When you load data into Snowflake, it’s automatically split into micro-partitions—small, compressed, columnar chunks. Each micro-partition comes with built-in statistics: minimum and maximum values for each column, distinct value counts, and null counts. This metadata is the foundation for fast query performance.

The metadata cache is always available and doesn’t depend on warehouse state, so it doesn’t impact your credit usage directly.

The result cache stores the output of queries for 24 hours. If you run the exact same query again, Snowflake returns the cached result instantly and for free—no warehouse needs to be running.

This is a great way to save credits, especially for repeated queries or dashboards.

The data cache lives in your warehouse’s memory and speeds up access to recently used data. However, it’s cleared every time the warehouse suspends.

While it can improve performance, it doesn’t directly save credits since compute charges only apply when the warehouse is running.

Query History in Snowsight is your go-to tool for a fast, visual overview of recent queries. It shows which warehouse each query used, how long it ran, and how many credits it consumed.

This is perfect for quickly spotting expensive queries or understanding your own usage patterns without writing any SQL. The query history view in Snowsight shows the queries for the last 14 days.

Grouped Query History is a newer feature that automatically groups identical queries together. If a dashboard runs the same expensive query hundreds of times, you’ll see it as a single ranked row.

This makes it much easier to identify repeated, high-cost operations and optimize for efficiency.

The ACCOUNT_USAGE schema in the SNOWFLAKE database provides a set of powerful system views that let you analyze credit usage across your entire Snowflake account.

Useful views:

QUERY_HISTORY - Same data as the Query History view in Snowsight with a longer retention

QUERY_ATTRIBUTION_HISTORY - Attributes credit usage to individual queries, helping you pinpoint the most expensive operations.

WAREHOUSE_METERING_HISTORY - Tracks credits spent by each warehouse over time, useful for trend analysis.

CORTEX_AI_FUNCTIONS_USAGE_HISTORY - Tracks usage history of Cortex AI Functions.

Access to ACCOUNT_USAGE is typically limited to account administrators, but in some environments, broader access can be granted for analysis and troubleshooting.
Open the Query History tab in Snowsight to review your recent queries. Look for details like warehouse used, duration, and credits consumed for each query.
Query the WAREHOUSE_METERING_HISTORY view to see how many credits each warehouse has used over a specific period. This helps you spot which warehouses are driving most of your spend.
Use the QUERY_ATTRIBUTION_HISTORY view to identify your most expensive queries. Sort by credits used to see which operations are costing the most.
Review Grouped Query History to detect repeated high-cost queries. This can reveal dashboards or jobs that are running the same expensive operations multiple times a day.
If you don’t see the results you expect, check your permissions for ACCOUNT_USAGE and remember that there may be a delay before recent queries appear in these views.
Credits by Warehouse: WAREHOUSE_METERING_HISTORY
This query groups credit usage by warehouse over the last 7 days, helping you see which warehouses are consuming the most credits.

Sample SQL:

SELECT warehouse_name,
SUM(credits_used_compute) AS credits
FROM WAREHOUSE_METERING_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY 2 DESC;

Most Expensive Queries: QUERY_ATTRIBUTION_HISTORY
This query lists your top 10 most expensive queries by attributed compute credits over the past 7 days. It’s a quick way to spot outliers.

Sample SQL:

SELECT query_id, user_name, warehouse_name,
ROUND(credits_attributed_compute, 4) AS credits
FROM QUERY_ATTRIBUTION_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
ORDER BY credits DESC
LIMIT 10;

To track credits spent on AI functions, use the CORTEX_AI_FUNCTIONS_USAGE_HISTORY view. This helps you monitor serverless AI costs, which are billed by tokens.

Sample SQL:

SELECT * FROM CORTEX_AI_FUNCTIONS_USAGE_HISTORY

WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP());

How AI Functions Use Credits in Snowflake

Snowflake’s AI functions open up powerful new ways to analyze and transform your data—everything from sentiment analysis to summarizing text. But these smart features come with their own price tag, and it’s not the same as running a warehouse.

Instead of billing by compute time, Snowflake charges for AI functions based on the number of tokens processed. If you want to harness AI’s potential without blowing your budget, it’s essential to understand how these costs work and how to keep them under control—no matter your role on the data team.

Explore each section below to understand how credits are consumed, how to estimate costs, and how to track your AI spend.

Token-Based Billing: How It Works
AI functions in Snowflake are billed by the number of tokens processed, not by how long a warehouse runs. A token is about four characters of text. This means that the more text you process, the more credits you’ll use—regardless of warehouse size.

Input tokens are the characters you send to the AI function; output tokens are the results you get back—both count toward cost. For further details review Cost Considerations for Cortex AI Functions(opens in a new tab).

For example, analyzing a 200-word customer comment might use around 250 tokens. Both the input (your data) and the output (the AI’s response) are counted toward your total.

Estimating AI Function Costs
Snowflake documents the AI Credits per one million Tokens for each AI Function and each LLM in the Snowflake Service Consumption Table(opens in a new tab).

To estimate your AI function costs, multiply the number of tokens per row by the number of rows and then by the model’s rate per million tokens. For instance, if you process 1,000 rows at 250 tokens each using a model that charges 1.6 credits per million tokens, your cost is (1,000 × 250) ÷ 1,000,000 × 1.6 = 0.4 credits.

You can use the AI_COUNT_TOKENS function to help estimate the number of tokens that will be processed by an AI Function call.

Always check the model’s rate—smaller models are much cheaper, and the difference in quality may be minor for simple tasks.

Tracking AI Spend: Which Views to Use
Snowflake provides the CORTEX_AI_FUNCTIONS_USAGE_HISTORY view to help you track how many credits each AI function is using. This lets you monitor spend by function, user, or time period.

Use this view regularly to spot trends, identify unexpected spikes, and keep your AI costs predictable.
AI Credits Table - Common AI Functions

The table shows a list of specialized AI functions and their credit rate. Snowflake chooses the model for these specialized functions.

AI Function

AI Credits per one million Tokens

AI_AGG

1.85

AI_CLASSIFY

1.62

AI_EXTRACT

5.55

AI_FILTER

1.62

AI_REDACT

0.69

AI_SENTIMENT

1.6

AI_SUMMARIZE

1.6

AI_SUMMARIZE_AGG

1.85

AI_TRANSLATE

1.63

Controlling AI Function Costs in Snowflake
Learn how to effectively manage and minimize your AI function costs in Snowflake by following a series of practical steps. These strategies will help you optimize both performance and budget.
Start with the Smallest Model
Begin by choosing the smallest AI model that meets your needs. Smaller models are about 10 times cheaper per token than the largest ones, and often deliver similar quality for basic tasks.
Estimate Cost with AI_COUNT_TOKENS
Before running large jobs, use the AI_COUNT_TOKENS function to estimate how many tokens your data will use. This helps you predict costs and avoid surprises.
Persist Results Using CTAS
Run your AI function once over your full dataset and save the results in a table using CREATE TABLE AS SELECT (CTAS). This way, you only pay for the AI processing once, not every time you query the data.
Monitor Spend with Usage History
Regularly check the CORTEX_AI_FUNCTIONS_USAGE_HISTORY view to see how many credits your AI functions are consuming. This helps you stay on top of your budget and spot any unexpected increases.
Adjust as Needed
If your costs are higher than expected, consider switching to a smaller model or reducing the amount of data processed. Fine-tune your approach to balance quality and cost.
You want to summarize customer comments using an AI function. How can you avoid paying for the same AI processing every time someone refreshes a dashboard?

Use CTAS to persist results in a table
Correctly selected

Use a larger AI model
Correctly unselected

Turn off auto-suspend on your warehouse
Correctly unselected

Increase your token limit
Correctly unselected

1 · What Costs Money?
Snowflake bills primarily on two axes: compute (credits consumed by warehouses and serverless features, billed by the second) and storage (per TB/month, usually a much smaller line item). There are additional billing dimensions (cloud services, data transfer) covered in the full pricing documentation — for this lab, we focus on the two that make up 90%+ of most bills.

The table below shows what draws on the compute meter.

1 · What Costs Money?
Snowflake bills primarily on two axes: compute (credits consumed by warehouses and serverless features, billed by the second) and storage (per TB/month, usually a much smaller line item). There are additional billing dimensions (cloud services, data transfer) covered in the full pricing documentation — for this lab, we focus on the two that make up 90%+ of most bills.

The table below shows what draws on the compute meter.

💡 What's a credit? A Snowflake credit is the unit of compute consumption — the currency you spend while warehouses run and serverless features work. Your account draws down credits from a prepaid contract or an on-demand balance, and their dollar value depends on your edition, cloud, and region. Everything in this lab is ultimately measured in credits — for reference, an X-Small warehouse burns 1 credit per hour.

Service	When it burns credits
Virtual warehouse	Every second it runs (60-second minimum each time it resumes)
Snowpipe (serverless)	Per GB ingested (fixed credits/GB)
Scheduled tasks (serverless)	Per execution
Cortex AI functions	Per token / API call
Storage	Per TB/month (on daily-average storage) — a separate, lower meter
📌 Your #1 cost lever: a warehouse costs credits only while it runs — an idle, auto-suspended warehouse costs zero. Setting auto-suspend well is the simplest, highest-leverage control you have.

2 · Monitor Your Costs (Part 1)
Snowflake's SNOWFLAKE.ACCOUNT_USAGE schema is a built-in telemetry database of everything that has happened in your account. Three telemetry areas cover most cost investigation work.

🔐 Access note. ACCOUNT_USAGE is restricted by default — a data engineer normally wouldn't have it. For this lab your role has been granted two read-only Snowflake database roles: USAGE_VIEWER (warehouse & credit usage) and GOVERNANCE_VIEWER (query history). Snowflake recommends these fine-grained database roles over the older, broad IMPORTED PRIVILEGES grant precisely so you don't hand out more access than you intend. In production, this access is typically an admin or governance-team privilege.

⏱️ Expect a lag. ACCOUNT_USAGE views are not real-time — they refresh on a delay that varies by view (see current latencies): WAREHOUSE_METERING_HISTORY up to ~3 hours, QUERY_HISTORY up to ~45 minutes, QUERY_ATTRIBUTION_HISTORY up to ~8 hours, and the Cortex usage views up to ~1 hour. An empty or incomplete result in a fresh training account is normal.

2a · Warehouse-level spend
WAREHOUSE_METERING_HISTORY records credits consumed per warehouse, aggregated by hour. The query below rolls the last 7 days up per warehouse.
SELECT warehouse_name,
       ROUND(SUM(credits_used), 3) AS credits_7d
FROM SNOWFLAKE.ACCOUNT_USAGE.WAREHOUSE_METERING_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY credits_7d DESC;

2b · Per-query cost
Why this matters for engineers: This is how you identify which pipeline step (MERGE, CTAS, transform) is your most expensive — the evidence for optimizing or splitting stages. QUERY_ATTRIBUTION_HISTORY records a credit cost for each individual query. It does not include query text — for that you join to QUERY_HISTORY. Together they let you find the most expensive pipeline steps or ad-hoc queries.

-- A query can appear as several rows in QUERY_ATTRIBUTION_HISTORY (e.g. if it
-- spans a warehouse resize), so we SUM credits per query_id first, then join
-- to QUERY_HISTORY for the text and execution details.
WITH qa AS (
    SELECT query_id,
           MAX(warehouse_name)              AS warehouse_name,
           SUM(credits_attributed_compute)  AS credits_attributed_compute
    FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
    WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
    GROUP BY query_id
)
SELECT LEFT(qh.query_text, 70)                  AS query_preview,
       qa.warehouse_name,
       ROUND(qa.credits_attributed_compute, 5)  AS credits,
       ROUND(qh.execution_time / 1000.0, 1)      AS secs,
       ROUND(qh.bytes_scanned / 1024 / 1024, 1)  AS mb_scanned,
       qh.query_type
FROM qa
JOIN SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY qh
  ON qa.query_id = qh.query_id
ORDER BY credits DESC
LIMIT 10;

Why this matters for engineers: If your pipeline calls Cortex AI functions (AI_COMPLETE, AI_CLASSIFY), this view separates that cost from warehouse compute — useful for estimating per-record AI processing budgets. Snowflake provides dedicated ACCOUNT_USAGE views for each AI service. Here are the current-generation views to use (older views like CORTEX_FUNCTIONS_QUERY_USAGE_HISTORY are deprecated):

View	What it tracks
CORTEX_AI_FUNCTIONS_USAGE_HISTORY	All Cortex AI SQL functions (AI_COMPLETE, AI_CLASSIFY, AI_SENTIMENT, etc.) — per query, function, and model
CORTEX_CODE_SNOWSIGHT_USAGE_HISTORY	Cortex Code (CoCo) usage inside Snowsight
CORTEX_ANALYST_USAGE_HISTORY	Cortex Analyst (natural language to SQL)
CORTEX_AGENT_USAGE_HISTORY	Cortex Agents API
These usage views refresh with a latency of up to ~1 hour (see the access & latency note in Section 2). We'll explore Cortex AI functions themselves in Lab 5 — here we're only looking at their cost. 👉 Try the example below:
-- AI function credit consumption by function and model (last 7 days)
SELECT function_name,
       model_name,
       ROUND(SUM(credits), 4)         AS credits_7d,
       COUNT(DISTINCT query_id)        AS queries
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_AI_FUNCTIONS_USAGE_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY 1, 2
ORDER BY credits_7d DESC;
CoCo (Cortex Code) usage in Snowsight. The query below sums CoCo usage over the last 7 days, one row per user. It reads the source columns TOKEN_CREDITS (credit cost), TOKENS (volume) and USAGE_TIME, and returns them under friendlier aliases you'll see in the result: CREDITS_7D, TOKENS_7D and REQUESTS (a count of CoCo calls).

What's a token? Language models don't read whole words — they break text into tokens, chunks of roughly ¾ of a word (about 4 characters of English). Both your prompt and the model's response are measured in tokens, and token volume is what drives AI credit cost. TOKENS_7D is the total tokens processed; CREDITS_7D converts that volume into credits.
-- CoCo usage inside Snowsight (chat, SQL generation, code assist)
SELECT user_name,
       ROUND(SUM(token_credits), 4) AS credits_7d,
       SUM(tokens)                  AS tokens_7d,
       COUNT(*)                     AS requests
FROM SNOWFLAKE.ACCOUNT_USAGE.CORTEX_CODE_SNOWSIGHT_USAGE_HISTORY
WHERE usage_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY credits_7d DESC;

2d · Snowsight Cost Management
Snowsight has a built-in Cost Management page that shows the same data without SQL. Navigate to Admin → Cost Management and use the controls:

Consumption tab, Usage Type = Compute: warehouse credit trend by day — the same data as WAREHOUSE_METERING_HISTORY, visualised
Consumption tab → set the View by control (top-right of the chart) to By Service: consumption splits into warehouse usage plus each serverless feature (e.g. WAREHOUSE_METERING, PIPE, and the serverless Cortex/AI features) as its own line — serverless spend visible without SQL
Account Overview tab: summary cards for total spend, budget utilisation, anomaly alerts
📌 What you cannot see in the UI: per-query credit attribution is not surfaced in Snowsight. QUERY_ATTRIBUTION_HISTORY (Section 2b) is the only way to get cost at the individual query level.
3 · Estimate Before You Build (Part 2)
Monitoring tells you what has happened. Estimation helps you plan before you build. Snowflake recommends selecting a starting warehouse size based on workload type and query complexity, not on row count alone — then adjusting based on observed performance signals.

How Snowflake recommends selecting warehouse size
From the Warehouse considerations docs: start with the size that matches your workload type, then adjust based on observed performance. Per-second billing means you can upsize, run a job, and suspend without committing permanently. And 'larger is not necessarily faster' for small, basic queries.

Starting size by workload type:

Workload	Starting size	Key sizing factor
Development, testing, PoC	X-Small	Sufficient for exploration and Snowsight UI queries
Interactive analytics (small datasets)	X-Small – Small	Single-table queries, light filters
Regular reporting (multi-table JOINs, GBs scanned)	Small – Medium	Query complexity and bytes scanned
Heavy ELT, large transforms	Medium – Large	Data volume in bytes, not row count
Very large-scale production workloads	Large – X-Large	Experiment across sizes and compare runtime
Credit rates. The table below shows the published Gen1 per-hour rates (the in-docs baseline). Gen2 standard warehouses are now the default for new accounts in most AWS/Azure regions — they run on faster hardware at a higher credit rate: roughly ~35% more on AWS/GCP and ~25% more on Azure than the Gen1 figures below. Existing accounts may still be on Gen1 unless explicitly upgraded. The doubling-per-size-step pattern still holds within Gen2's own rates. Because Gen2 finishes many queries faster it consumes fewer seconds, so whether it costs more in practice depends on the workload — Snowflake's guidance is to test, don't assume faster is cheaper. For exact current numbers see the Gen2 warehouses documentation, which links the Snowflake Service Consumption Table.

Size	Credits/hr (Gen1 ref)	Credits/sec
X-Small	1	0.0003
Small	2	0.0006
Medium	4	0.0011
Large	8	0.0022
X-Large	16	0.0044
Adaptive Warehouses — sizing without the guesswork
Adaptive Warehouses are a newer warehouse type (Enterprise Edition, select AWS regions) that remove the sizing decision entirely. Instead of you picking XS/S/M and hand-tuning auto-suspend, Snowflake allocates compute per query automatically and scales resources up or down to match each workload as it runs.

Different billing model: you're charged per query based on the compute actually consumed — not per-second for a fixed-size warehouse that may sit partly idle. (Per-query credit usage for Adaptive Warehouses shows up in the QUERY_METERING_HISTORY view.)
Good fit: varied, unpredictable analytical workloads and mixed ELT + BI, where right-sizing by hand is a constant chore.
Not for: HTAP (hybrid table) workloads or Snowpark-optimised (ML / memory-heavy) workloads.
📌 If Adaptive Warehouses are available in your region, evaluate them before manually sizing — they can remove the size-tuning cycle for mixed analytical workloads. The manual-sizing guidance in this lab still applies to standard (Gen1/Gen2) warehouses, which remain the default elsewhere.

# YOUR TURN: pick your starting workload tier and working hours, then run
# Step 1 — choose a tier from the workload-type table above
workload_tier        = 1   # <- 1=X-Small  2=Small  3=Medium  4=Large  5=X-Large

# Step 2 — estimate your working hours per day
hours_active_per_day = 8   # <- how many hours per day the warehouse is running

# -- official Gen1 credit rates (don't change below this line) ----------
WH_SIZES = {1: ('X-Small', 1), 2: ('Small', 2), 3: ('Medium', 4), 4: ('Large', 8), 5: ('X-Large', 16)}
wh_size, cph = WH_SIZES.get(workload_tier, ('X-Large', 16))
monthly_credits = cph * hours_active_per_day * 30

print(f'Starting WH size:      {wh_size}')
print(f'Credits/hr:            {cph}')
print(f'Est. monthly credits:  {monthly_credits}  ({hours_active_per_day}h/day x 30 days)')
print()
print('This is a starting estimate. Run your actual workload, check for spilling in')
print('QUERY_HISTORY.bytes_spilled_to_local_storage, and resize based on those signals.')

4 · Control Cost: Right-size + Auto-suspend
Why this matters for engineers: Scheduled pipelines have predictable run patterns — you can size the warehouse to the workload and set auto-suspend to match the gap between runs, minimizing idle burn. Two warehouse settings that are always worth checking:

WAREHOUSE_SIZE — bigger warehouses cost more per hour but finish jobs faster. Match the size to the workload, not the other way around.
AUTO_SUSPEND — idle timeout in seconds before the warehouse suspends itself. 60 seconds is a sensible default for interactive workloads.
Why not to set auto-suspend too aggressively: a suspended warehouse drops its local disk cache. The first few queries after resume run cold — slower until the cache rebuilds. If your workload has regular short gaps (e.g. a dashboard refreshing every 2 minutes), aggressive auto-suspend triggers repeated suspend-resume cycles, each billed a minimum 60 seconds. Match the suspend window to your actual inter-query gap pattern.

Auto-resume: a warehouse with AUTO_RESUME = TRUE (the default) restarts automatically the moment any query is issued against it — typically 1–2 seconds. Users see no error; they simply wait slightly longer for the first query after an idle period.

Set both on your own warehouse now.

ALTER WAREHOUSE {{my_wh}} SET AUTO_SUSPEND = 60;
ALTER WAREHOUSE {{my_wh}} SET WAREHOUSE_SIZE = XSMALL;
SHOW WAREHOUSES LIKE '{{my_wh}}';

Spot under-sizing: check for spilling
After you've run your workload, confirm your sizing choice with evidence. The clearest sign a warehouse is too small is spilling: when a query runs out of memory it writes intermediate results to disk (local first, then remote). Learn more: What spilling is and why it hurts · Finding and fixing spilling queries. Spilling is one tool in your right-sizing arsenal, and you can see it two ways:

In the UI: open a query's Query Profile and read the Bytes spilled to local/remote storage statistics.
Programmatically: query the bytes_spilled_to_* columns in SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY (the cell below).
💡 First line of defense: read the query, not just the size. Before upsizing, check the query itself — pull only the columns and rows you need, and confirm every join has a condition. A poorly-written query (missing filter, accidental cross join) is a common root cause of spilling; a bigger warehouse just pays to move the same waste faster.

How to read the result:

spill_local_mb > 0: mildly undersized — upsize one step
spill_remote_mb > 0: severely undersized — upsize 2+ steps
No rows: no queries spilled — the warehouse is big enough for current workloads (on its own this doesn't prove it isn't over-sized; use the metering + query-cost views to check for waste)

-- Check for any spilling in the last 7 days (the signal to upsize)
SELECT LEFT(query_text, 150)              AS query,
       warehouse_name,
       ROUND(bytes_spilled_to_local_storage / 1024 / 1024, 2)    AS spill_local_mb,
       ROUND(bytes_spilled_to_remote_storage / 1024 / 1024, 2)   AS spill_remote_mb,
       query_acceleration_bytes_scanned AS qas_bytes,
       ROUND(execution_time / 1000.0, 1) AS secs
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
  AND (bytes_spilled_to_local_storage > 0
    OR bytes_spilled_to_remote_storage > 0)
ORDER BY bytes_spilled_to_local_storage DESC
LIMIT 10;

Try a CoCo skill: /warehouse
Skills were introduced in Lab 2. Here's the first skill use in this lab. /warehouse has structured knowledge of Gen2 architecture, credit billing mechanics, sizing trade-offs, and auto-suspend patterns.

👉 Open the CoCo panel, type / to open the skill picker, select warehouse.

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

/warehouse For a data engineer running 10 queries per day against the Roastery orders table (small dataset, XSMALL warehouse with AUTO_SUSPEND=60), is this the right configuration? What would you recommend for a mixed workload of ad-hoc queries and scheduled daily reports?
📌 What to expect: The skill validates the configuration, explains Gen2 billing mechanics, and advises on the auto-suspend vs cache warmth trade-off.
5 · CoCo Cost Intelligence — Ask the AI
CoCo has a built-in cost-intelligence skill that runs ACCOUNT_USAGE queries for you and adds a plain-English summary — the same data as Sections 2a–2c, surfaced through AI.

How to invoke the skill:

Open the CoCo panel (chat icon, top-right in Snowsight)
Type / — a skill picker appears
Select cost-intelligence
Ask your questions
👉 Try these three questions in order:

Q1 — Biggest spenders:

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

/cost-intelligence What are my top 3 warehouses by credit spend in the last 30 days?
📌 After CoCo answers, find the SQL it generated (you may need to unfurl its execution steps), click Copy, paste it into the cell below, amend the date range to show the last 90 days, and add LIMIT 10. Run it. Is your warehouse in this list?

Q2 — Drill into a warehouse:

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

/cost-intelligence How many credits per day is {{my_wh}} consuming and what can I do to reduce it?
Q3 — AI and service costs:

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

/cost-intelligence Show me credit spend by service type in the last 30 days, including any Cortex AI or CoCo usage.
🔎 Review CoCo's output. Notice it generates SQL, executes it, and adds a summary. The skill is doing exactly what you did manually in Sections 2a–2c — this is how AI assistance accelerates the cost-monitoring workflow.

Find your most expensive recurring pipeline patterns: Pipelines run the same query shape on a schedule — so the DE cost question isn't "which single query was most expensive?" (that's the analyst view from Section 2) but "which recurring pattern, across all its runs, cost the most — and how often does it run?" QUERY_ATTRIBUTION_HISTORY carries the per-query credit cost plus a QUERY_PARAMETERIZED_HASH that is identical across every run of the same query shape. Group by that hash to roll cost up per pattern. (Credit cost lives in QUERY_ATTRIBUTION_HISTORY; the query text lives in QUERY_HISTORY — so we join the two, the same join you used in Section 2.)

 Review the output. The runs column is the pipeline insight: a cheap query fired hundreds of times can outrank a single heavy one on total_credits — that's the step to optimise first. Grouping by query_parameterized_hash collapses every run of the same query shape into one row, ignoring the literal values that change between runs.

The DE multiplier — why a "cheap" step still hurts: A query that costs a fraction of a credit looks harmless — until you remember a pipeline runs it on a schedule, forever. The number that matters to a data engineer isn't the cost of one run, it's per-run cost × runs per day × 30 days. Take the avg_credits_per_run from your top pattern above, decide how often it runs, and project the monthly cost.

Tag a query, then find it in attribution history: Setting a QUERY_TAG before a pipeline step makes cost attribution clean. QUERY_ATTRIBUTION_HISTORY has a QUERY_TAG column directly — no join required to filter by tag.

👉 Run the tagged query below. This sets your session tag, runs the aggregation, then unsets it.

⏱️ Heads-up on latency: your freshly tagged query won't appear in QUERY_ATTRIBUTION_HISTORY for up to ~8 hours (ACCOUNT_USAGE lag), so don't expect to find it there during class. However, you can confirm your tagged query ran immediately using the real-time table function:

SELECT query_id, query_tag, execution_status
FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
WHERE query_tag = '{{user}}_LAB4_DE_DEMO' ORDER BY start_time DESC LIMIT 5;
This has no latency — it proves the tag worked. Credit attribution just needs time to propagate.

👉 Try it: Click + SQL in the toolbar to add a SQL cell below, paste the query above, and run it.

That's exactly why the next step uses a query the account pre-tagged for you at setup time — so you can see real attribution now instead of waiting.

ALTER SESSION SET QUERY_TAG = '{{user}}_LAB4_DE_DEMO';
-- A tagged pipeline step — visible in QUERY_ATTRIBUTION_HISTORY
SELECT store_id, COUNT(*) AS order_count, ROUND(SUM(total_amount), 2) AS revenue
FROM PLATPLUS_DB.ROASTERY_SALES.ORDERS
GROUP BY store_id
ORDER BY revenue DESC;
ALTER SESSION UNSET QUERY_TAG;

🔎 Review the output. Your tagged query ran successfully — but remember the latency note above: it takes up to ~8 hours to appear in QUERY_ATTRIBUTION_HISTORY, so don't expect to find it there during class. The next cell uses the account's pre-tagged query so you can see real attribution now. The workflow is the same: tag every pipeline step → filter by tag → get per-job cost.

Isolate the cost of a pre-tagged query: The account setup script ran a query tagged PLATPLUS_LAB4_DEMO at provisioning time — run early so it has time to propagate into QUERY_ATTRIBUTION_HISTORY before class. The query below looks it up directly using the QUERY_TAG column.

⏱️ Empty result? If the setup script's tagged query hasn't propagated to QUERY_ATTRIBUTION_HISTORY yet (up to ~8 hours after provisioning), this query returns empty. That's expected on a freshly provisioned account — the pattern is what matters, not seeing this specific row.

-- Credit cost of the setup-tagged query (tagged during account provisioning)
SELECT ROUND(SUM(credits_attributed_compute), 6) AS credits_attributed,
       COUNT(DISTINCT query_id)                   AS executions,
       MIN(start_time)                            AS first_seen
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE query_tag = 'PLATPLUS_LAB4_DEMO';

SELECT COALESCE(query_tag, '(no tag)') AS tag,
       COUNT(*)                         AS queries,
       ROUND(SUM(credits_attributed_compute), 5) AS total_credits
FROM SNOWFLAKE.ACCOUNT_USAGE.QUERY_ATTRIBUTION_HISTORY
WHERE start_time >= DATEADD(day, -7, CURRENT_TIMESTAMP())
GROUP BY 1
ORDER BY total_credits DESC
LIMIT 10;

Cost-aware pipeline design patterns:

Pattern	Why it saves credits
Right-size per job type	XSMALL for light ELT; MEDIUM only for heavy transforms
Batch after business hours	Avoid peak concurrency; larger WHs run fewer hours
60s auto-suspend between steps	Stops idle billing during gaps in a pipeline
SET QUERY_TAG before each step	Makes attribution easier; trace cost to specific jobs
Avoid SELECT * in pipelines	Pull only the columns needed to reduce data scanned

Now put that tag data to work. Instead of asking CoCo how to tag, ask it to act on the tags you already have — find your most expensive tagged job and tell you where to cut it. That's chargeback and optimization in one step.

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

/cost-intelligence Which of my tagged pipeline jobs is the most expensive over the last 30 days, and what specific changes would reduce its credit consumption?

You want to find out which individual SQL query in your pipeline cost the most credits last week. Which ACCOUNT_USAGE view do you query?

QUERY_HISTORY

QUERY_ATTRIBUTION_HISTORY
Correct! QUERY_ATTRIBUTION_HISTORY gives per-query credit cost via the credits_attributed_compute column.

WAREHOUSE_METERING_HISTORY

METERING_DAILY_HISTORY
QUERY_HISTORY shows execution details (time, rows, status) but does not include credit cost. Use QUERY_ATTRIBUTION_HISTORY for that.
WAREHOUSE_METERING_HISTORY aggregates credits per warehouse per hour — useful for fleet-level spend, but not per-query.
METERING_DAILY_HISTORY is a daily credit summary — still warehouse-level, not per-query.
A teammate says: “Our fact table just crossed 4 billion rows, so we need a bigger warehouse.” Based on how this lab says to choose a starting warehouse size, what's the best response?

It's impossible to choose a size without loading the whole table first

Size to the workload type and query complexity, then adjust on observed spill — row count alone doesn't set the size
Correct! Snowflake's guidance (and this lab's workload-type table) starts from how the data is used — exploration vs. reporting vs. heavy ELT — and the bytes/complexity of the queries, not the raw row count. You pick a starting size, then tune up only if you see spilling.

Yes — 4 billion rows always requires at least a Medium warehouse

Yes — jump straight to Large to be safe

You're unsure whether your XSMALL warehouse with AUTO_SUSPEND=60 is the right setup for a mix of ad-hoc queries and scheduled daily reports. Which CoCo skill is purpose-built to advise on warehouse sizing, Gen2 billing mechanics, and the auto-suspend vs. cache-warmth trade-off?

/warehouse
Correct! The /warehouse skill has structured knowledge of Gen2 architecture, credit billing, sizing trade-offs, and auto-suspend patterns — it validates and recommends warehouse configuration.

/cost-intelligence

/data-quality

/workload-performance-analysis
/cost-intelligence runs ACCOUNT_USAGE queries to show where credits go — it reports spend, it doesn't advise on how to configure a specific warehouse.
/data-quality is about monitoring data correctness — unrelated to warehouse configuration.
That skill diagnoses query-level performance patterns (spill, pruning). Useful, but it isn't the one built to recommend warehouse size and auto-suspend settings.
You want CoCo to run the ACCOUNT_USAGE queries for you and give a plain-English summary of your top warehouses by credit spend, plus suggestions to reduce it. Which skill do you invoke?

/lineage

/cost-intelligence
Correct! /cost-intelligence generates and runs the cost queries, then summarizes spend and recommends reductions — the same data you queried by hand in Section 2, surfaced through AI.

/warehouse

/workload-performance-analysis
/lineage traces data dependencies between objects — it has nothing to do with cost reporting.

/warehouse advises on configuring a warehouse; it doesn't pull and rank your account's credit spend.
/workload-performance-analysis 
That skill focuses on query performance patterns, not on ranking warehouses by total credit spend.

High credits on a warehouse often trace back to specific query patterns — missing filters, full-table scans, or spilling to disk. Which skill diagnoses those query-level patterns and links them to cost?

/cost-intelligence

/warehouse

/workload-performance-analysis
Correct! It scans QUERY_HISTORY for the top patterns by execution time and spill, then gives concrete fixes (add filters, avoid SELECT *, right-size) — connecting performance to credit cost.

/search-optimization


/cost-intelligence
/cost-intelligence shows *where* credits go; it doesn't diagnose *why* at the query-pattern level. Pair it with /workload-performance-analysis for the root cause.
/search-optimization
That skill is about the Search Optimization Service for point lookups — not general query-pattern diagnosis.

Plug-and-Play Simplicity
Cortex AI functions work just like any other SQL function. You call them in a SELECT statement, pass in a text column, and get structured results—no model selection, prompt engineering, or configuration required.

This means you can start analyzing text data immediately, without any setup or machine learning background.

Built-in Security & Data Privacy
All processing happens inside Snowflake, so your data never leaves the platform. This ensures that your organization’s security and compliance standards are maintained at all times.

Standard RBAC (role-based access control) and audit trails apply, giving admins full visibility and control over who can use AI functions and what data they can access.

By default, the CORTEX_USER database role is granted to PUBLIC in most Snowflake accounts. This means that most users can start using Cortex AI functions right away, without needing to request additional access.

This default setup allows teams to quickly experiment with AI-powered analysis and integrate it into their workflows with minimal friction.

For organizations that require tighter access control, the AI_FUNCTIONS_USER role provides access only to scalar AI functions, such as AI_SENTIMENT and AI_CLASSIFY. This role does not grant access to broader Cortex services or aggregate functions.

Admins can assign this role to users who need to use AI functions but should not have access to the full range of Cortex features, helping maintain a least-privilege security model.

For organizations that require more granular control, USE AI FUNCTION <function-name>, can provide access on a per function basis.
Start by confirming that you have the CORTEX_USER role, which is granted to most users by default. This role allows you to use Cortex AI functions without any extra setup.

Some of the common functions used for text analysis are listed below.

AI Function

Purpose

Returns

AI_SENTIMENT

Detect mood/tone

Sentiment categories

AI_SUMMARIZE_AGG

Summarize text across rows

A synopsis

AI_EXTRACT

Pull answers from text

JSON of answers

AI_TRANSLATE

Translate between languages

Translated text

AI_FILTER

Filter rows with a natural-language predicate

Boolean

AI_AGG

Answer a free-text question aggregated across rows

Text answer

AI_COUNT_TOKENS

Estimate token cost before running

Token count

AI_SENTIMENT

AI_SENTIMENT makes it easy to analyze the mood of customer comments right inside your SQL queries. With a single function call, you can process an entire column of feedback and instantly see whether the tone is positive, negative, neutral, or mixed. This means you can quickly spot trends, identify problem areas, and focus your attention where it matters most—all without leaving the comfort of SQL or managing any external tools.

Expand each section below to learn how to call the function, interpret its output, and scale your analysis to multiple aspects of feedback.

To use AI_SENTIMENT, simply include it in your SELECT statement and pass in the text column you want to analyze. For example: SELECT AI_SENTIMENT(comment) FROM feedback. The function processes each row and returns a structured object with sentiment information.

This approach lets you analyze hundreds or thousands of comments in one go, making sentiment analysis fast and scalable.

The output from AI_SENTIMENT isn’t just a single word—it’s a structured object. The most important part is the categories array, where each entry contains a sentiment label and a score. To extract the main sentiment label, use path notation like :categories[0]:sentiment::STRING.

Be careful: forgetting the correct path or index is a common mistake. Always check your extraction syntax to ensure you’re getting the right value.

Example:

SELECT feedback_id,

 AI_SENTIMENT(comment):categories[0]:sentiment::STRING AS ai_sentiment,

 LEFT(comment, 80) AS comment_preview

FROM PLATPLUS_DB.ROASTERY_SALES.FEEDBACK

 WHERE comment IS NOT NULL

LIMIT 15;

AI_SENTIMENT can also analyze multiple aspects of feedback at once. By passing an array of categories (like ['cost', 'quality', 'service']), you’ll get sentiment scores for each aspect in the output object.

This lets you break down customer sentiment by different topics, helping you pinpoint exactly what customers love—and what needs improvement.

Example:

SELECT

  feedback_id,

  AI_SENTIMENT(comment, ['cost', 'quality', 'service']) AS s,

  s:categories[0]:sentiment::STRING AS overall_sentiment,

  s:categories[1]:sentiment::STRING AS cost_sentiment,

  s:categories[2]:sentiment::STRING AS quality_sentiment,

  s:categories[3]:sentiment::STRING AS service_sentiment,

  LEFT(comment, 80) AS comment_preview

FROM PLATPLUS_DB.ROASTERY_SALES.FEEDBACK

  WHERE comment IS NOT NULL

LIMIT 15;

AI_AGG

While sentiment analysis tells you how customers feel, sometimes you need to know what they’re actually saying. That’s where AI_AGG comes in. Unlike LISTAGG, which just combines text, or AI_SUMMARIZE_AGG which only summarizes text across rows, AI_AGG lets you do more.

AI_AGG allows you use a natural language prompt specifying the aggregation you are looking for across a set of rows. You could use it to simply summarize, or pose a question that looks for specific themes.

Use GROUP BY for Summaries
Apply GROUP BY to generate a separate summary for each group—like store, product, or region. This lets you see key themes for each segment of your data.
Filter Out NULL Comments
Always filter out NULL comments to prevent errors and ensure your summaries reflect real feedback. Use WHERE comment IS NOT NULL in your query.
Review and Refine Summaries
Check the generated summaries for clarity and accuracy. Make sure they capture the main points and are easy to read. Adjust your instructions if needed for better results.

Example
SELECT s.store_name,

      AI_AGG(

          f.comment,

          'Summarize the main themes in 2 sentences. Focus on what customers love and what needs improvement.'

      ) AS feedback_summary

FROM PLATPLUS_DB.ROASTERY_SALES.FEEDBACK f

JOIN PLATPLUS_DB.ROASTERY_SALES.STORES s ON s.store_id = f.store_id

WHERE f.comment IS NOT NULL

GROUP BY s.store_name;

When to Use AI Functions
AI functions shine when working with unstructured or free-text data. Use them for tasks like sentiment analysis, summarizing large volumes of comments, extracting structured fields from messy text, translating languages, or classifying open-ended responses. These are areas where traditional SQL can’t provide meaningful results.

Whenever you need to understand the tone, themes, or details hidden in text, reach for the specialized AI function that matches your goal.

When to Use Plain SQL
Plain SQL is your go-to for structured data tasks—think numbers, categories, and clearly defined fields. Use SQL for aggregations (SUM, COUNT, AVG), filtering, joining tables, and reporting on structured columns. SQL is fast, cost-effective, and easy to validate for these scenarios.

If your question can be answered with a simple calculation or filter, stick with SQL for speed and simplicity.

Hybrid Approaches
Often, the best solution combines both worlds. Use AI functions to generate new structured columns from unstructured text—like extracting complaint types or summarizing feedback. Then, apply SQL to analyze, filter, or report on those new columns.

This hybrid approach lets you unlock insights from text while leveraging SQL’s strengths for downstream analysis and business reporting.

With AI_EXTRACT, you can automatically pull out structured fields like product names, issue types, or customer requests from these tickets.

Tip: For large-scale AI analysis, always estimate token cost first with AI_COUNT_TOKENS, and use Cortex AI Guardrails for compliance—especially when handling sensitive or regulated data.

There are many of these functions. In this lab you'll chain five into an enrichment pipeline:

Function	What it does
AI_COMPLETE	Generates/rewrites text from a prompt (standardization)
AI_EXTRACT	Pulls named fields out of free text into a structured object
AI_TRANSLATE	Converts text between languages
AI_EMBED	Turns text into a vector for similarity search
AI_COUNT_TOKENS	Estimates token cost before you schedule a pipeline

📌 Why you can call these AI functions: access to Cortex AI functions is granted through the SNOWFLAKE.CORTEX_USER database role, already granted to your role during setup.

A database role is a role whose privileges are scoped to a single database — here, the built-in SNOWFLAKE database. Unlike an account role, a database role can't be activated directly in a session; it's granted to your account role ({{my_role}}), which then inherits its privileges. It's Snowflake's standard way to package up "the privileges needed to use feature X" and hand them to whoever should have them. More on database roles. Everything you build in this lab still lands in your own database.

2 · Standardize Descriptions With AI_COMPLETE
AI_COMPLETE is the general-purpose function in the family. The others are task-specific — AI_EXTRACT pulls fields, AI_TRANSLATE translates, AI_SENTIMENT scores tone — but AI_COMPLETE takes any prompt you write and returns generated text, so it can tackle anything you can describe in words. It's also the one where you choose the model to run on (its first argument), letting you trade cost, speed, and quality — the note below says more.

Here we use only its simplest form — one prompt string plus your data — to rewrite inconsistent supplier text into a consistent 2-sentence format. (AI_COMPLETE can also do multi-turn chat, structured JSON output, and even images; we won't need those today.)

SELECT product_name,
       AI_COMPLETE(
           'llama3.1-8b',
           'Rewrite this coffee-shop product description in exactly two sentences. '
           || 'Sentence 1: what it is. Sentence 2: a flavor or use recommendation. '
           || 'Do not include any preamble, introduction, or extra commentary. '
           || 'Respond with only the two sentences. '
           || 'Description: ' || description
       ) AS standardized_description
FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS
WHERE description IS NOT NULL
LIMIT 5;

 Note: Engineering insight: By pinning the model (llama3.1-8b) you control cost and latency. Use small models for formatting/standardization; reserve large models for nuanced work.

3 · Extract Structured Fields With AI_EXTRACT
AI_EXTRACT pulls named fields from text and returns a structured OBJECT under a response key.

📎 A quick note on the syntax. AI_EXTRACT returns a structured object with everything nested under a response key. You read into it with a colon path: in the query below, ):response::STRING steps into that response key and ::STRING renders the whole result as text so you can eyeball it. To pull a single field you'd go one level deeper — :response:origin_country::STRING — which is exactly what you'll do when you build the enrichment table in §6.

🧩 Your turn. AI_EXTRACT takes the text plus a list of the fields you want. The cell below is missing that list. From each description we want three fields — origin_country, roast_level, and flavor_notes. Write them as an array in the ______ blank, then run it. Stuck? Reveal the reference below the cell.

SELECT product_name,
       AI_EXTRACT(
           description,
           ['origin_country', 'roast_level', 'flavor_notes']
       ):response::STRING AS extract_result_response
FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS
WHERE description IS NOT NULL
LIMIT 5;

4 · Translate Multilingual Feedback With AI_TRANSLATE
AI_TRANSLATE converts text between languages so your pipeline works in a single language.

Here we demo English → Spanish — in production you'd detect the language first and only translate the rows that need it.
-- AI_TRANSLATE(source_text, source_lang, target_lang); '' source = auto-detect
SELECT feedback_id,
       LEFT(comment, 60) AS original_comment,
       AI_TRANSLATE(comment, '', 'es') AS spanish_translation
FROM PLATPLUS_DB.ROASTERY_SALES.FEEDBACK
WHERE comment IS NOT NULL
LIMIT 5;

📌 Note: Pipeline tip: add a detected_language column and only translate rows where it isn't already your target language — saves tokens and time.

5 · Generate Embeddings With AI_EMBED
AI_EMBED converts text into a numeric vector. These power similarity search, clustering, and recommendations.

We'll embed each product description so a future search service can find 'similar products.'

🔎 Review the output. Each embedding is a 768-dimensional vector. Vector distance functions (and Cortex Search) use it to find semantically similar items.

WITH base AS (
    SELECT AI_EMBED('snowflake-arctic-embed-m-v1.5', description)::VECTOR(FLOAT, 768) AS emb
    FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS
    WHERE product_id = 101
)
SELECT p.product_name, p.category,
       VECTOR_COSINE_SIMILARITY(
           AI_EMBED('snowflake-arctic-embed-m-v1.5', p.description)::VECTOR(FLOAT, 768),
           base.emb
       ) AS similarity
FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS p, base
WHERE p.product_id != 101 AND p.description IS NOT NULL
ORDER BY similarity DESC
LIMIT 5;

6 · Build the Enrichment Table
Combine standardize + extract + embed into a single CTAS in your database — the transformation step you'd schedule in a pipeline.

💡 Why a table, not a view? A view would re-run every AI function on each query — paying tokens again and again. A CREATE TABLE … AS computes the AI once and stores the results, so downstream reads are fast and cost nothing extra. The catch is freshness: a table is a point-in-time snapshot. Step 8 shows the Snowflake-native fix — a Dynamic Table that keeps it current automatically.

CREATE OR REPLACE TABLE {{my_db}}.RAW.PRODUCTS_ENRICHED AS
WITH extracted AS (
    SELECT
        p.product_id, p.product_name, p.category, p.unit_price, p.description,
        AI_EXTRACT(p.description, ['origin_country', 'roast_level', 'flavor_notes']) AS extract_result
    FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS p
    WHERE p.description IS NOT NULL
)
SELECT
    product_id, product_name, category, unit_price,
    description AS original_description,
    extract_result:response:origin_country::STRING AS origin_country,
    extract_result:response:roast_level::STRING   AS roast_level,
    extract_result:response:flavor_notes::STRING  AS flavor_notes,
    AI_EMBED('snowflake-arctic-embed-m-v1.5', description)::VECTOR(FLOAT, 768) AS description_embedding
FROM extracted;

7 · Cost Estimation With AI_COUNT_TOKENS
AI functions bill per token processed. A token is a chunk of text the model reads — very roughly ~4 characters of English. Every call turns your text into tokens; Snowflake meters them and converts them to credits at a per-model rate, and credits are Snowflake's billing unit (the same ones you costed out in Lab 4). More text → more tokens → more credits.

Before scheduling this as a recurring pipeline, estimate the token budget per refresh. The query below uses AI_COUNT_TOKENS to total the tokens your enrichment would consume across all products — separately for the AI_COMPLETE standardization and the AI_EMBED step, since they use different models (and bill at different rates). It only incurs a little compute, not AI tokens, so it's safe to run before you commit to the full job.

SELECT
    COUNT(*) AS total_products,
    SUM(AI_COUNT_TOKENS('ai_complete', 'llama3.1-8b', description))               AS llm_tokens_total,
    SUM(AI_COUNT_TOKENS('ai_embed', 'snowflake-arctic-embed-m-v1.5', description)) AS embed_tokens_total,
    ROUND(AVG(AI_COUNT_TOKENS('ai_complete', 'llama3.1-8b', description)), 1)      AS avg_llm_tokens
FROM PLATPLUS_DB.ROASTERY_SALES.PRODUCTS
WHERE description IS NOT NULL;

8 · Operationalize With a Dynamic Table
Your §6 CTAS was a one-time snapshot. New products keep arriving — and you don't want to re-run AI on the whole catalog every time. The last piece is keeping the enrichment fresh without re-paying AI cost on rows that haven't changed.

A Dynamic Table (you built one back in Lab 2) is the simplest way. You define what you want once — just the SELECT, with no column names or types to declare; it infers them — say how fresh to keep it with TARGET_LAG, and Snowflake does the rest: it re-runs your query on a schedule and applies your AI functions only to the new or changed rows.

💡 Why this matters here: incremental refresh means AI reprocesses deltas only — you pay tokens for what changed, not the whole table. That's the AI-cost payoff; the Dynamic Table is just the easy way to get it.

CREATE OR REPLACE DYNAMIC TABLE {{my_db}}.RAW.PRODUCTS_ENRICHED_LIVE
    TARGET_LAG = '1 hour'          -- how fresh to keep it; Snowflake schedules the refresh
    WAREHOUSE  = PLATPLUS_WH
AS
SELECT
    product_id, product_name, category, unit_price, description,
    AI_EXTRACT(description, ['origin_country', 'roast_level', 'flavor_notes']):response::STRING AS extracted_fields
FROM {{my_db}}.RAW.PRODUCTS_SOURCE
WHERE description IS NOT NULL;

-- TARGET_LAG would refresh this on its own; we trigger it now so we don't have to wait
ALTER DYNAMIC TABLE {{my_db}}.RAW.PRODUCTS_ENRICHED_LIVE REFRESH;

I have @PLATPLUS_DB.ROASTERY_SALES.FEEDBACK with a free-text COMMENT column. I need two things per row: the sentiment of the comment, and structured fields pulled from the text (which product it mentions, and the issue type). Which Snowflake Cortex AI functions should I use for each, and why? SQL-callable functions only. Use only functions from the current Snowflake Cortex AI Functions docs — no deprecated aliases.

Write a CREATE OR REPLACE TABLE in my user database not PLATPLUS_DB (write to schema RAW, table FEEDBACK_ENRICHED) that adds an AI_SENTIMENT column and an AI_EXTRACT column (extracting product_mentioned and issue_type) to @PLATPLUS_DB.ROASTERY_SALES.FEEDBACK. Only rows where comment IS NOT NULL. Provide me the SQL, do not run it.

My AI_EXTRACT is returning vague or null values for product_mentioned and issue_type. Suggest clearer field names or a short description per field to improve extraction accuracy from short customer comments.

AI_EXTRACT(description, ['origin_country', 'roast_level']) returns a result. How do you access the origin_country value from it?

result:response:origin_country::STRING
Correct! AI_EXTRACT wraps its output under a 'response' key. Navigate to it with semi-colon path notation: result:response:field_name::STRING.

result['origin_country']

result:origin_country::STRING

result::STRING

You run AI_EMBED('snowflake-arctic-embed-m-v1.5', description)::VECTOR(FLOAT, 768). What is the output and what is it used for?

A hash of the description for deduplication

A classification label chosen from 768 possible categories

A 768-character text summary of the description

A 768-dimensional numeric vector representing the semantic meaning of the text — used for similarity search and clustering
Correct! Embeddings convert text into a fixed-size numeric vector. Similar texts produce vectors that are close together, enabling VECTOR_COSINE_SIMILARITY and Cortex Search to find semantically related content.

What is the key advantage of using a Dynamic Table over a plain CTAS for an AI enrichment pipeline?

Dynamic Tables don't require a warehouse, so they eliminate compute costs

A Dynamic Table runs faster because it stores data in a compressed format

Dynamic Tables automatically translate the output into multiple languages

A Dynamic Table automatically refreshes and runs AI functions only on new or changed rows — avoiding the cost of re-processing the whole table
Correct! A CTAS is a one-time snapshot — every refresh re-processes every row and re-pays the AI token cost. A Dynamic Table tracks changes and only processes the delta, which saves tokens and time as the dataset grows.

Key takeaways. ❄️
AI_COMPLETE rewrites/standardizes inconsistent free text into a consistent format
AI_EXTRACT pulls named fields into a structured OBJECT (values under the response key)
AI_TRANSLATE normalizes multilingual data into a single language
AI_EMBED creates 768-dim vectors for similarity search and clustering
AI_COUNT_TOKENS lets you budget token usage before scheduling a pipeline
CTAS = compute AI once and persist; query the enriched table cheaply
Dynamic Tables operationalize it: define SQL + TARGET_LAG once, and AI runs incrementally on only new/changed rows
