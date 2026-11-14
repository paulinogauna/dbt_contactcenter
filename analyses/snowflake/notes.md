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

Structured Data in Snowflake
Structured data is stored in traditional tables with defined columns and data types. You can query this data using standard SQL, making it ideal for transactional records like orders or customer lists.

Common use cases include sales transactions, inventory management, and customer analytics—just like the ORDERS and CUSTOMERS tables at Roastery & Co.
Semi-structured Data with VARIANT
Snowflake allows you to load JSON, XML and other flexible formats directly into a VARIANT column, preserving their structure.  This flexibility means you don’t have to redesign your schema every time the data structure changes—perfect for evolving sources like loyalty app events.

To extract a value, use path syntax like raw:event_type::STRING. This makes it easy to analyze new data types without reworking your tables.
Unstructured data—like PDFs, images, audio, or video files—is stored on Snowflake stages, which can be internal or external storage locations. You don’t query these files directly with SQL.

Instead, you process them with AI functions to extract content or insights, enabling analytics on documents and media without needing a separate system. For example, Roastery & Co. might upload supplier invoice PDFs or product images to a stage, then use AI functions for analysis.

Stages serve as the landing zone for files. Internal stages are managed by Snowflake, while external stages connect to your own S3, Azure, or GCS storage.
marketplace: A catalog of live datasets, apps, and functions published by trusted 
zero-copy sharing
organizations—ready to query instantly in Snowflake.
Query external data where it lives—no data movement, always current, and no storage costs for you.

Start by searching the Marketplace for a dataset that fits your needs—like weather or foot-traffic data. When you click "Get," the dataset is mounted to your account, but no data is copied. Behind the scenes, Snowflake sets up a secure reference so you can access the provider’s live data instantly.

Most free datasets are available immediately, while some may require provider approval. Once acquired, the dataset appears as a new database in your Snowflake environment, ready to use.

You must use the ACCOUNTADMIN role or another role with the CREATE DATABASE and IMPORT SHARE privileges to access and install a listing.

Querying and Joining Data Instantly
With the dataset mounted, it shows up alongside your own databases in the Explorer. You can write SQL queries that join Marketplace data to your internal tables—just like any other database.

For example, Roastery & Co. can join external foot-traffic data to its sales tables to see if busier locations drive more revenue, all without copying or transforming data.

Zero-Copy in Practice
Zero-copy means you never have to build or maintain a data pipeline for external datasets. The provider keeps the data up to date, so every query uses the latest information.

This approach saves storage costs and ensures your analytics are always current—no more waiting for nightly loads or worrying about stale data.

Before worrying about shape, there's a more fundamental question: do you need to bring it in at all?

Load it in	Query in place (Marketplace / Sharing)
You manage	A pipeline + storage	Nothing — the provider maintains it
Freshness	As fresh as your last load	Always provider-current
Best for	Your own source files	Third-party / partner / reference data

A publisher's book catalog is a good "query in place" case: the publisher maintains it, you just need to read it. The Snowflake Marketplace and Private Listings let you access that data as a live, zero-copy share — it appears as a database in your account, but no data is copied and you pay no storage for it.
The mindset shift: loading (Lab 7) is one option, not the only one. For data a partner already maintains — a publisher's catalog, a supplier's price list, a vendor's reference feed — mounting a share is far less work than building and babysitting a pipeline.

⚙️ Why this matters for engineers: Zero-copy sharing eliminates an entire class of pipeline work. No ingestion jobs, no scheduling refreshes, no schema drift to manage. When a provider updates their data, your downstream tables and dynamic tables see it on the next refresh — automatically. That's fewer moving parts in your architecture and fewer 3 AM alerts.

2 · Public Marketplace vs. Private Listing
Snowflake offers two flavors of zero-copy data sharing:

Public Marketplace	Private Listing
Who can see it	Anyone on Snowflake	A curated list of invited accounts
How to find it	Marketplace (top-level)	Data sharing → External sharing → Shared with you
Typical use	Weather, demographics, financial data	Partner catalogs, internal divisions, supplier feeds
Access	Click Get in the UI	Provider shares directly; you grant access via SQL

/marketplace-search Are there any coffee-related listings available?

/get-marketplace-listing-details All Coffee Shop Locations in the Top 5 US Cities


What each learner needs is read access to it: a non-owner role can't query a shared database until it's granted privileges on the objects inside.

A stored procedure owned by a privileged role handles this in one call, so you don't need ACCOUNTADMIN:

What just happened. The procedure granted your role IMPORTED PRIVILEGES on the shared database — the standard consumer-side way to open a database created from a share. When you inspect your grants you'll see them surface as targeted rows — USAGE on the database, USAGE on the BOOKS schema, SELECT on the FORTHCOMING_RELEASES table — because that's exactly what the provider chose to put in the share. You can read that one table, nothing more.

How you open a share — IMPORTED PRIVILEGES. A consumer can't hand out object-level grants on a shared database — Snowflake blocks GRANT SELECT on shared objects. The one lever is GRANT IMPORTED PRIVILEGES ON DATABASE … TO ROLE, which passes through exactly the objects the provider placed in the share (here, one table). Want finer control? The provider can define database roles to segment the share (Alpine Peaks hasn't), or you can build a view over the shared table in your own database and grant on that. The provider controls what's in the share; you control who in your account can reach it.

⚙️ Under the hood: This procedure runs with owner's rights (ACCOUNTADMIN) — it grants your role access to the shared database on your behalf. You'll see this pattern often in managed environments: a privileged procedure self-serves access so engineers don't need to file tickets or wait for an admin.

7 · Operationalize With a Dynamic Table
Your view is a live query — but what if you need a materialized, always-fresh subset for downstream models? A Dynamic Table does exactly that: you define the SQL once, set a freshness target, and Snowflake handles the rest.

This is the engineering pattern: shared data arrives via zero-copy, you curate it into a Dynamic Table with a TARGET_LAG, and consumers query your table — never touching the share directly.

⚠️ Requires Section 6: This cell uses the MARKETPLACE_LAB schema you created above — complete and run Section 6 first, or this will fail with "schema does not exist."

CREATE OR REPLACE DYNAMIC TABLE {{my_db}}.MARKETPLACE_LAB.CAFE_COOKING_LIVE
    TARGET_LAG = '1 hour'
    WAREHOUSE  = {{my_wh}}
AS
SELECT
    TITLE,
    AUTHOR,
    CATEGORY,
    RELEASE_DATE,
    DATEDIFF('day', CURRENT_DATE(), RELEASE_DATE) AS days_until_release
FROM ALPINE_PEAKS_PUBLISHIN

FULL vs. incremental refresh. Because this query uses CURRENT_DATE() (a non-deterministic function) and reads from a shared source, the Dynamic Table runs in FULL refresh mode — it recomputes the whole result each cycle rather than tracking incremental changes. That's expected and fine for a small catalog; you'll see the mode called out in the CREATE output message. For large, append-only sources you'd design the query to qualify for incremental refresh.

A shared database called ALPINE_PEAKS_PUBLISHING already exists in your account. What single privilege does your role need to query tables inside it?

SELECT granted on each table individually

OWNERSHIP on the shared database

ACCOUNTADMIN role — only admins can query shared databases

IMPORTED PRIVILEGES on the database
Correct! One GRANT IMPORTED PRIVILEGES on the shared database unlocks all objects inside it for your role — no per-table grants needed.

Key takeaways. ❄️
Zero copy means no data moves — a shared database is a live window onto the provider's data, no storage cost on your side
The public Marketplace is self-serve — search it in Snowsight, or drive it with CoCo's /marketplace-search (find listings) and /get-marketplace-listing-details (inspect one)
Private Listings are for curated, account-specific data sharing — not visible on the public Marketplace
Getting access = IMPORTED PRIVILEGES on the shared database — the one consumer-side lever; it surfaces exactly the objects the provider shared (here, one table). Finer control comes from the provider (database roles) or from a view you build over the share
A view over a shared table stores no rows — it's a zero-copy, stable interface you give downstream consumers, and it insulates them from provider schema changes
A Dynamic Table is a materialized, auto-refreshing version of a view — set TARGET_LAG and Snowflake handles the rest; shared sources + non-deterministic functions like CURRENT_DATE() trigger FULL refresh mode instead of incremental
Decide per dataset: load it in (your own source files) vs. query in place (partner / reference data)

Data Loading Approaches

There are several ways to get data into Snowflake, including COPY INTO, Snowpipe, direct insert, and Openflow. (hay q ver todos los metodos), cuando leas esto por favor detallar todos los metodos
These methods fall into two main categories: batch and continuous loading.

Once the files have been staged.  Always use the LIST command to check that your file has arrived, and preview the file’s contents with SELECT $1 to spot issues like unexpected delimiters or missing headers before loading.

The field $1 returns each row of the file as one column, so you can view the delimiter and structure. Previewing your data at this stage helps prevent frustrating errors later in the process.

The file format tells Snowflake how to interpret your data. Supported format types are CSV, JSON, Parquet, Avro, ORC, and XML. For each format type you can specify more settings.

For CSVs, you’ll specify the delimiter (such as a comma or pipe), whether to skip header rows, and how to handle compression.  Choosing the right settings is crucial—using the wrong delimiter or missing a header can cause your load to fail or produce incorrect results.

Let Snowflake auto-detect compression when possible to avoid unnecessary errors.

COPY INTO is the command that actually loads your data into a table. You specify the target table, the staged file, and the file format. Snowflake automatically parallelizes the load for speed, especially with large files or multiple files. After running COPY INTO, review the results to see how many rows were loaded and if any errors occurred.

If something goes wrong, options like ON_ERROR let you control how errors are handled during the load.

Once your data is loaded, use SELECT queries to quickly check that everything looks right. Start with a simple SELECT * LIMIT 10 to review a sample of your data. This helps confirm that columns are mapped correctly and that the data matches your expectations.

Verifying your load immediately saves time and ensures your data is ready for analysis or further processing.

The universal loading pattern works for all the supported file types in Snowflake—CSV, JSON, Avro, ORC, Parquet, or XML. The main difference between them is how you define the file format.

Snowflake provides options to help you identify and manage errors when loading data from files. Understanding these features can save time and ensure data quality by catching issues early in the process. View the tabs to learn about these features.

VALIDATION_MODE is a powerful option that lets you check for errors before loading any data into your table. By running COPY INTO with VALIDATION_MODE set to RETURN_ALL_ERRORS, Snowflake scans your file and reports every row that would fail—without actually loading anything.

This is especially useful for large files or new data sources, as it helps you catch issues like type mismatches or missing columns early. The error messages returned will point you directly to the problematic rows and reasons for failure.

The ON_ERROR parameter controls what Snowflake does when it encounters bad data during a load. ABORT_STATEMENT (the default) stops the entire load if any row fails, ensuring data quality but requiring you to fix issues first.

CONTINUE lets Snowflake load all valid rows and skip the bad ones, logging errors for review. SKIP_FILE is useful when loading multiple files—if one file has errors, it’s skipped, but others are loaded.

Option

Description

ABORT_STATEMENT

Default

Stop and roll back if any error is encountered.

CONTINUE

Attempt to load every record, no matter how many errors are found.

SKIP_FILE

Skip a file when an error is found.  Buffers the file contents until the entire file is read, slower than CONTINUE.

SKIP_FILE_<num>

Skip a file when the number of error rows found in the file is equal to or greater than the specified number.  Buffers file contents while loading.

SKIP_FILE<num>%

Skip a file when the percentage of error rows found in the file exceeds the specified percentage.  Buffers file contents while loading.

ERROR_ON_COLUMN_COUNT_MISMATCH Allows loading even if some rows have a different number of columns than expected; set to FALSE to skip over mismatches.
FIELD_DELIMITER importance It tells Snowflake what character separates columns—if it’s wrong, the data won’t load correctly.
Auto-detecting compression Avoids errors when files are a mix of compressed and uncompressed.

Handling Semi-Structured JSON Data

Semi-structured data, like JSON, is becoming increasingly important in analytics and data engineering. Unlike traditional CSV files, JSON allows for flexible, nested data structures that can capture richer and more complex information. This flexibility unlocks new insights but also introduces challenges in loading and querying the data effectively.

Snowflake makes working with JSON easy. By understanding how to load, store, and query JSON data, you’ll be able to handle a wider range of real-world data scenarios and make the most of Snowflake’s powerful features.
In addition to JSON, Snowflake also supports Avro, ORC, Parquet, and XML formats(opens in a new tab). View the documentation for details on the other formats.

Stage: List and preview JSON Files
Place your JSON files in a Snowflake stage. Use the LIST command to confirm your files are present and SELECT $1 to preview its raw content. This preview step helps you understand the structure and catch issues before loading.

Previewing is especially important for JSON, as files may contain nested or unexpected structures that affect how you query them later.

Defining JSON File Format
When loading JSON, set TYPE = JSON in your file format. Unlike CSV, you don’t need to specify delimiters or headers—Snowflake automatically handles the structure. This makes JSON loading simpler and reduces the risk of format-related errors.

Sometimes the entire JSON data may be enclosed in an outer array. In such cases, you can specify STRIP_OUTER_ARRAY = TRUE in the file format. This instructs the JSON parser to remove the outer square brackets. When you strip the outer array, each array element that was in the outer array is loaded in as a separate row.

Letting Snowflake manage the parsing ensures your data lands in the VARIANT column exactly as it appears in the file.

Creating VARIANT Tables
Design your target table with a VARIANT column. VARIANT is a flexible container that can hold any semi-structured data, including JSON, Avro, or Parquet. This approach is called schema-on-read, meaning you don’t have to define every field in advance.

Schema-on-read lets you load data quickly and adapt as your data structure evolves, making it ideal for agile analytics and exploration.

Loading with COPY INTO
Use the COPY INTO command to load your staged JSON file into the VARIANT column. The syntax is similar to loading CSV, but you only need to specify the file format as JSON.

After loading, all the JSON data is stored in a single column, ready for flexible querying and transformation.



Verifying Data Load
Once loaded used SELECT * with LIMIT to confirm that the JSON data was loaded into the table.

Techniques for Querying and Transforming JSON Data
Learn the primary methods for extracting and manipulating JSON data after it has been loaded, including path syntax, the FLATTEN function, and best practices for efficient querying.

Path syntax allows you to navigate into nested JSON structures using Dot Notation(opens in a new tab) or Bracket Notation.(opens in a new tab)

For example, raw:customer_id extracts the customer_id field from the JSON object stored in the VARIANT column. This approach makes it easy to pull out exactly the data you need, no matter how deeply it’s nested.

To ensure your results are in the correct format, use type casting. For instance, raw:customer_id::NUMBER converts the extracted value to a Snowflake number type, making it ready for analysis or joins with other tables.

The FLATTEN function is essential when your JSON contains arrays. FLATTEN takes each element of a JSON array and turns it into its own row, making it possible to analyze and aggregate array data just like a regular table.

For example, if your JSON has a basket array of items, you can use LATERAL FLATTEN to explode each item into a separate row. This is especially useful for reporting on purchases, events, or any scenario where you need to work with individual elements inside an array.

When working with new JSON data, always start by exploring the structure using SELECT and path syntax. This helps you identify field names, data types, and any nested arrays or objects you’ll need to handle.

Build views with typed paths for a clean, tabular interface once you understand the structure. Avoid common mistakes like missing type casts or using incorrect paths, which can lead to NULL results or errors in your queries.

What does the FLATTEN function do when working with semi-structured JSON data in Snowflake?

Turns each element of a JSON array into its own row for easier querying

1 · Inspect Before You Load
Good loading practice: always look at the raw file before writing a single line of SQL. You need to know the column count, delimiter, whether there's a header row, and any obvious data issues.

Reading from a stage without loading. The SELECT below doesn't move any data into Snowflake — it streams the raw file from the stage and returns each row as text. Nothing is written anywhere.

The $1, $2, $3 notation is positional: Snowflake maps each delimited field in the file to a numbered column — $1 is the first field, $2 the second, and so on. Because no FILE FORMAT has been applied yet, every field comes back as a raw string. Adding $4 shows the boundary: an empty $4 means field 4 doesn't exist, confirming exactly 3 columns. Use this to answer the three questions you need: How many columns are there? Does the file have a header row? What's the delimiter?

💡 What's a FILE FORMAT? A FILE FORMAT is the small set of instructions that tells Snowflake how to interpret the shape of a file: its delimiter, whether it has a header row, how nulls are written. You'll create one in the next step.

Snowflake uses FILE FORMAT objects to describe how a staged file is structured. You define it once and reuse it across COPY INTO statements.

If you don't define a file format, Snowflake assumes CSV — comma-delimited fields and newline-delimited rows. That default is fine for a simple comma-separated file, but the moment your file has a header row, a different delimiter, or a different type (like JSON), you have to spell it out.

Why this matters for engineers: A wrong FILE FORMAT — missing SKIP_HEADER, wrong delimiter, incorrect encoding — is the most common cause of pipeline load failures. Understanding the format object means you can diagnose any load error in under a minute.

The cell below is wrong on purpose. It declares the format as TYPE = JSON with SKIP_HEADER = 0. Run it anyway — Snowflake will reject it. Read the error: it tells you an option isn't valid for JSON, which is your clue that this isn't a JSON file at all. It's a CSV with a header row. Fix the two settings to what you learned from the peek:

TYPE — the kind of file you're loading. The file extension and peek confirmed it's a comma-separated-values file, so this is CSV (not JSON).
SKIP_HEADER — how many rows at the top are labels rather than data. The peek showed a single header row, so this is 1 (not 0).
The rest is already correct for you: FIELD_DELIMITER=',' (fields split on commas), TRIM_SPACE=TRUE (strip stray spaces), NULL_IF=('','NULL') (treat blanks and the literal text NULL as null), and EMPTY_FIELD_AS_NULL=TRUE. Reference solution is just below the cell.

Now create the table to load into
The FILE FORMAT describes how to read the file. Next you need somewhere to put the data: a table whose columns line up with the file's fields. COPY INTO maps them by position — field 1 → column 1, field 2 → column 2, and so on — so the column order below must match the order you saw in the peek (customer_id, signup_date, channel), and each column needs a type that fits its values.

The types are already filled in for you, but you should understand why: customer_id is INT because the peek showed numeric IDs; signup_date is DATE so you can do date math on it later; channel is VARCHAR(30) because it holds short text values.

This is your first COPY INTO — the command that actually loads staged data into a table. It has a lot of optional parameters (error handling, file selection, transformations, validation). You don't need to memorise them; you need to know they exist and how to look them up.

Conceptually, what's the difference between an internal stage and an external stage in Snowflake? If a supplier dropped these files in their own S3/Azure/GCS bucket instead, what would a Snowflake external stage need in order to read from it (URL, credentials/authorization)? Keep it high-level — I just want to understand what changes, not set up cloud IAM.

4 · Handle Load Errors
The supplier also sent a file with two rows where cost_per_unit contains text (N/A, PENDING) instead of a number. Here's the full error-handling toolkit:

Strategy	What it does	When to use
VALIDATION_MODE=RETURN_ALL_ERRORS	Dry-run: finds all bad rows, writes nothing	When you need a complete error report before loading
ON_ERROR=ABORT_STATEMENT	Default. Fails the whole load on the first bad row; nothing loads	Trusted/controlled feeds where any error means something is genuinely wrong — fail fast
ON_ERROR=SKIP_FILE	Skips the entire file if it has any error	Multi-file loads where one bad file shouldn't taint the batch
ON_ERROR=SKIP_FILE_<n> / SKIP_FILE_<n>%	Skips a file once errors exceed a count or percentage	Tolerate a little noise, but reject a mostly-broken file (e.g. SKIP_FILE_5%)
ON_ERROR=CONTINUE	Loads clean rows, skips bad ones	When partial data is better than no data and you'll backfill

How to choose. Default to fail-fast (ABORT_STATEMENT) for sources you control. Dry-run with VALIDATION_MODE when onboarding an unknown feed. Use SKIP_FILE_n% for tolerant multi-file loads. Reach for CONTINUE only when partial data beats no data — and always pair it with a capture step (you'll use VALIDATE and COPY_HISTORY next). The golden rule: a partial load is only safe if the rejected rows are captured and reprocessed.

Why this matters for engineers: Choosing the wrong strategy means either blocking a pipeline on a fixable error (ABORT_STATEMENT) or silently loading incomplete data with no error report (CONTINUE without monitoring). Know both tools.
Why check this yourself? The COPY INTO result did show rows_parsed and rows_loaded — but that message is transient and session-scoped; it's gone once you move on. Deriving the source total straight from the file and comparing it to what landed gives you a reusable, auditable assertion you can bake into a pipeline — one that still works next quarter when the supplier sends a bigger file, without hard-coding any number.

Your turn. The COPY INTO below is missing its format TYPE. This file isn't CSV — look at the extension. Fill in the correct TYPE for a .json file before running (hint: it's the extension, uppercased). The STRIP_OUTER_ARRAY = TRUE option tells Snowflake the file is one big array and each element should become its own row.

COPY INTO {{my_db}}.RAW.LOYALTY_EVENTS_RAW
FROM @PLATPLUS_DB.ROASTERY_RAW.SUPPLIER_STAGE/roastery_loyalty_events.json
FILE_FORMAT = (TYPE = JSON STRIP_OUTER_ARRAY = TRUE);

-- Flatten the JSON once into a reusable view, then query it — both in one cell
CREATE OR REPLACE VIEW {{my_db}}.RAW.LOYALTY_EVENTS_VW AS
SELECT
    v:event_id::STRING          AS event_id,
    v:customer_id::INT          AS customer_id,
    v:event_type::STRING        AS event_type,
    v:event_ts::TIMESTAMP       AS event_ts,
    v:metadata.product_id::INT  AS product_id,
    v:metadata.score::INT       AS score,
    v:metadata.channel::STRING  AS channel
FROM {{my_db}}.RAW.LOYALTY_EVENTS_RAW;

SELECT event_type, channel, COUNT(*) AS event_count
FROM {{my_db}}.RAW.LOYALTY_EVENTS_VW
GROUP BY event_type, channel

 Schedule COPY INTO with a task
Right now you run COPY INTO manually. In a real pipeline you'd want it to run automatically on a schedule. Snowflake tasks let you schedule any single SQL statement.

Every task has the same anatomy (this is pseudo-code — don't run it):

CREATE OR REPLACE TASK <task_name>
  WAREHOUSE = <warehouse>      -- compute the task runs on
  SCHEDULE  = '<n> MINUTE'     -- how often (interval) — or USING CRON <expr> for calendar times
AS
  <any single SQL statement>;  -- what runs on each scheduled run
WAREHOUSE — the compute it uses (omit it entirely for a serverless task).
SCHEDULE — use an interval like '15 MINUTE' for "every N minutes"; use USING CRON ... only when you need a specific time of day or day of week.
AS <statement> — the work itself. For us, a COPY INTO.
A newly created task is suspended by default — you start it with ALTER TASK ... RESUME and stop it with ALTER TASK ... SUSPEND.

This is just a taster. Tasks are Snowflake's built-in engine for schedule-based (and event-driven) execution — no external scheduler like cron or Airflow is required to run SQL on a cadence. There's a lot more to them than we'll cover here: chaining tasks into graphs (Directed Acyclic Graphs, or DAGs), triggering on new data with streams, serverless compute, error notifications, and CRON schedules. For now we're just proving the basic loop works.

/snowflake-tasks — create a task named LOAD_SIGNUPS_TASK on warehouse {{my_wh}} that runs every 15 minutes and executes this statement:

COPY INTO {{my_db}}.RAW.LOYALTY_SIGNUPS FROM @PLATPLUS_DB.ROASTERY_RAW.LOAD_STAGE/loyalty_signups.csv FILE_FORMAT = (FORMAT_NAME = {{my_db}}.RAW.CSV_FMT) ON_ERROR = CONTINUE;

Give me two statements: (1) the CREATE OR REPLACE TASK, and (2) immediately after it, an ALTER TASK that SUSPENDs it so it does not run or consume credits. Return just the SQL.

Your task is scheduled but suspended, so it won't fire on its own. You don't have to wait 15 minutes to prove it works: EXECUTE TASK triggers a single run right now — the exact same run the schedule would have kicked off.

SELECT NAME, STATE, SCHEDULED_TIME, COMPLETED_TIME, ERROR_MESSAGE
FROM TABLE({{my_db}}.INFORMATION_SCHEMA.TASK_HISTORY(TASK_NAME => 'LOAD_SIGNUPS_TASK'))
ORDER BY SCHEDULED_TIME DESC
LIMIT 5;

Review the output. The most recent row should reach STATE = SUCCEEDED within a few seconds (it may briefly show EXECUTING). If it shows FAILED, ERROR_MESSAGE tells you why. Once it's SUCCEEDED, poll for the rows below.

You use ON_ERROR=CONTINUE to load a file with 3 bad rows out of 100. After the load, your table has 97 rows. What should you do next in a production pipeline?

Check COPY_HISTORY or query the row count, log the 3 skipped rows, and alert the data source owner to fix them
Correct! ON_ERROR=CONTINUE is not set-and-forget — silent skips create data quality debt. Always log and alert on skipped rows.

You have JSON stored in a VARIANT column with this structure: {"event_type": "purchase", "metadata": {"score": 4}}. Which expression extracts the score as an integer?

v:metadata.score::INT
Correct! The colon-dot path notation traverses nested JSON fields. The ::INT cast converts the extracted value to an integer.
You created a task with SCHEDULE = '15 MINUTE', but it never seems to run on its own. What's the most likely reason?

You need to grant EXECUTE TASK to your role before it will run automatically

The warehouse assigned to the task is offline

A new task is created SUSPENDED — it won't run on its schedule until you ALTER TASK ... RESUME
Correct! Every task starts suspended so it can't fire before you're ready. RESUME activates the schedule; SUSPEND pauses it. (In this lab we left it suspended on purpose and used EXECUTE TASK to fire a single run on demand.)
Key Takeaways
If you don't define a file format, Snowflake assumes CSV (comma-delimited fields, newline-delimited rows) — spell out TYPE and SKIP_HEADER when your file differs
VALIDATION_MODE=RETURN_ALL_ERRORS is a dry-run — finds all bad rows before anything is written
ON_ERROR=CONTINUE loads clean rows and skips bad ones — use VALIDATE(..., JOB_ID => '_last') to recover the rejected rows and COPY_HISTORY to audit the load
VARIANT columns store semi-structured data natively — no schema required at write time
Use colon-dot path (v:field.nested_field::TYPE) to extract and cast JSON values relationally
A task schedules any single SQL statement on an interval (or CRON); new tasks start suspended, are resumed with ALTER TASK ... RESUME, and can be fired on demand with EXECUTE TASK
Internal stages hold files inside Snowflake; external stages point at S3/GCS/Azure — same COPY INTO syntax
The Other Personas:

The Data Analyst notebook covers using SIGNUPS_BY_CHANNEL and joining to the product catalog
The Platform Admin notebook covers SHOW STAGES, COPY_HISTORY, grants, and the storage integration admin walkthrough

Time Travel provides a built-in way to look back in time at an earlier state of the data.

A Built-In History of Data Changes
Snowflake Time Travel automatically retains historical versions of data for a configured retention period. Within that retention window, you can access the data as it existed at an earlier time or immediately before a particular statement.

This is continuous data protection built into Snowflake. There is no separate backup job to schedule before an accident occurs, and recent history is already available when investigation begins.

Retention is one day by default and can extend to 90 days with Enterprise Edition. Actual availability depends on the Snowflake edition and the retention setting applied to the object.

The retention window is set via the  DATA_RETENTION_TIME_IN_DAYS(opens in a new tab) parameter.

The passage of time changes which recovery options are available:

Within retention
Self-service history remains
Authorized users can inspect a historical state and use it for recovery. This is the operating window for Time Travel.

After retention
Time Travel expires
The historical state is no longer available through self-service Time Travel. This is why the recovery point and retention setting matter.

Next 7 days
Fail-safe may apply
Snowflake-managed Fail-safe(opens in a new tab) may provide an additional seven days after Time Travel retention expires. It is not user-accessible or a substitute for a planned recovery strategy; recovery requires Snowflake Support.

The Accidents Time Travel Can Address
The exact recovery method depends on what happened, but the first question stays the same: Was the known-good state within the retention window?

Common incidents differ in scope and effect:
Common incidents differ in scope and effect:


Rows deleted accidentally
A command removes valid rows because its WHERE clause is missing or too broad. Historical data can reveal the rows present before that statement and provide a source for recovery.


Values updated incorrectly
An update changes more records than intended or writes the wrong values. Comparing earlier and current states helps identify both the affected records and the last known-good point.


Good data overwritten
A load or pipeline replaces correct data with incomplete, duplicated, or malformed data. A retained earlier state supports investigation and recovery without waiting for an external backup restore.


Object dropped unintentionally
A table, schema, or database is dropped by mistake. Snowflake can restore the dropped object; the recovery command is covered later in the course.

Time Travel and Traditional Backups Serve Different Needs
Traditional backups usually capture data on a schedule and require a restore operation before the recovered contents can be used. Time Travel continuously retains changes inside Snowflake for its configured window, making recent historical states directly queryable.

The practical differences affect how quickly you can investigate and what each approach is best suited to protect:

capture
Time Travel: history is retained automatically as data changes.

Traditional backup: recovery coverage depends on backup frequency and successful completion of scheduled jobs.

investigation
Time Travel: query a recent historical state in place to inspect what changed.

Traditional backup: the backup may need to be located and restored elsewhere before inspection.

recovery range
Time Travel: addresses recent incidents within the configured retention window.

Traditional backup or archive: can support longer retention, independent copies, or policy requirements beyond that window.

operations
Time Travel: reduces the need for a separate backup-and-restore workflow for recent changes.

Traditional backup: requires planning for schedules, storage, testing, access, and restore procedures.

Use Time Travel to address recent mistakes within retention. Use an appropriate archival or backup strategy when policy requires durable history beyond that window.

We use AT and BEFORE to investigate accidental deletes and updates. You’ll learn to choose a timestamp, offset, or query ID; inspect the result; and identify a reliable recovery point before taking any recovery action.

AT and BEFORE attach to a table reference in a SELECT query. Both provide read-only access to retained history: they let you investigate a past state without rolling back or modifying the current table.

Use AT(TIMESTAMP => ...) when you know when the table was correct. It returns the state at that point in time.

SELECT * FROM ORDERS
AT(TIMESTAMP => '2025-06-15 14:30:00');

Use AT(OFFSET => ...) for a relative lookback. The offset is measured in seconds and is negative for a past state.

SELECT * FROM ORDERS
AT(OFFSET => -3600);

This queries the table as it existed one hour ago.

Use BEFORE(STATEMENT => ...) when you know which query caused the problem. It returns the state immediately before that statement ran.

SELECT * FROM ORDERS
BEFORE(STATEMENT => '01abcd...');

Find the statement ID
When a specific DELETE or UPDATE caused the incident, obtain its query ID from query history. If you just executed the statement and captured it immediately, LAST_QUERY_ID() can also supply the ID.

Inspect immediately before
Query with BEFORE(STATEMENT => '<query_id>'). Check that the missing or altered records are correct in that state.

Compare row counts
Run COUNT(*) against the current table and a candidate historical state. A difference can confirm loss, though matching counts alone cannot prove that every row and value matches.

SELECT COUNT(*) FROM ORDERS;
SELECT COUNT(*) FROM ORDERS AT(OFFSET => -3600);

Inspect affected records
Apply the same targeted filter to current and historical queries. Check expected order IDs, status values, amounts, or dates to determine whether the candidate state contains the correct data.

Check the exact boundary
If the DELETE ran at 14:32:05, a timestamp at that same moment can represent the state after the DELETE. BEFORE tied to the DELETE query ID explicitly selects the state immediately before it.

Confirm history is available
The requested point must remain inside the Time Travel retention window. If it has aged out, AT or BEFORE cannot provide that historical state for self-service investigation.

We will restore a recently dropped object with UNDROP, build an inspectable point-in-time copy with CLONE, verify it against the expected state, and use SWAP WITH for an atomic cutover. These practices reduce recovery risk and downtime.

Match the Recovery Method to the Incident
The incident determines the recovery command. A dropped object has a direct restoration path; a table that still exists but contains bad data needs a separate recovery copy.

Use these two patterns for different outcomes:
Object was dropped

Use UNDROP to restore the most recently dropped table, schema, or database of that name within its retention window.

UNDROP TABLE LEARNER_DB.TT_LAB.ORDERS;

The restored object includes its data, metadata, and grants.

Table has bad data
Create a point-in-time CLONE of the table. This leaves the current table in place while you inspect a copy of the known-good state. 

You can use the AT or BEFORE clauses to specify the point-in-time of the CLONE.

CREATE TABLE LEARNER_DB.TT_LAB.ORDERS_RECOVERED
CLONE LEARNER_DB.TT_LAB.ORDERS
BEFORE(STATEMENT => '01abcd...');

Important: UNDROP restores only the most recently dropped version by name; it does not select an arbitrary older version. Restore the latest dropped object first, then use a point-in-time CLONE when an earlier retained state is required.

Decision rule: use UNDROP for the latest dropped object; use a point-in-time CLONE when you need to inspect and recover a selected historical state.

Recover a Known-Good State with CLONE
For the Roastery & Co. incident, ORDERS still exists after a bad DELETE. You captured the delete’s query ID and confirmed that the state immediately before it contains the missing rows.

A point-in-time clone turns that verified historical state into a separate table, allowing you to inspect recovered data without changing the current table. The clone is zero-copy at creation: Snowflake does not duplicate existing storage until data in the clone or source diverges.

Verify Before You Replace Anything
Verification answers three questions: what differs between the recovered and current tables, whether the clone reproduced the selected historical state, and whether that state is suitable to become current. Counts offer a quick signal, while row-level comparisons catch missing or altered records.

Use several checks together so that a matching count does not conceal different rows or values:
Compare current and recovered
Compare ORDERS_RECOVERED directly with current ORDERS. For a bad delete, recovered-minus-current should identify the rows that will return; current-minus-recovered reveals rows that would disappear during cutover.

SELECT * FROM ORDERS_RECOVERED
MINUS
SELECT * FROM ORDERS;

Reverse the two SELECT statements as a separate check. Investigate every difference and confirm it matches the incident’s expected scope.
Compare row counts
Compare current, recovered, and known-good historical counts:

SELECT COUNT(*) FROM ORDERS;
SELECT COUNT(*) FROM ORDERS_RECOVERED;
SELECT COUNT(*) FROM ORDERS
BEFORE(STATEMENT => '01abcd...');

Counts quantify the impact, but they do not prove row-level equality.

Check known-good equality
Run MINUS in both directions between the recovered table and the verified historical state.

SELECT * FROM ORDERS_RECOVERED
MINUS
SELECT * FROM ORDERS BEFORE(STATEMENT => '01abcd...');

Then reverse the two SELECT statements. Both should return no surprising rows.

Test critical records
Check the order IDs, dates, amounts, statuses, or aggregates affected by the incident. These business checks confirm that the recovered state is suitable for its intended use.

Cut Over Atomically, Then Validate Again
Once the recovered table passes verification, SWAP WITH exchanges the names of the current and recovered tables in one atomic metadata operation. Applications continue to resolve the production name without the gap created by a separate drop-and-rename sequence.

The cutover is short, but it is still consequential. Follow a controlled sequence:

Perform the atomic swap
Run

ALTER TABLE LEARNER_DB.TT_LAB.ORDERS SWAP WITH LEARNER_DB.TT_LAB.ORDERS_RECOVERED;

The verified historical state now has the production name ORDERS.

Validate the live name
Query ORDERS again. Recheck row count, critical records, aggregates, and any application-facing expectations used before the swap.

Retain the displaced table
After the swap, the former current table is named ORDERS_RECOVERED. Keep it temporarily if rollback or audit needs require it.

Remove it deliberately
When validation and retention requirements are satisfied, drop the displaced table.

DROP TABLE LEARNER_DB.TT_LAB.ORDERS_RECOVERED;

What Time Travel Gives You
Time Travel is Snowflake's built-in history for your data. For a set retention period, Snowflake keeps the historical versions of every table, schema, and database — so a bad load, a wrong overwrite, or an accidental drop is recoverable without a backup restore. For a pipeline, it's the safety net that turns "we clobbered production" into a one-minute rollback.

Within the retention window you can:

Do this	With
Query a table as it was just before a specific statement (e.g. your reload job)	BEFORE(statement => '<query_id>')
Query a table as it was at a point in time	AT(timestamp => ...) / AT(offset => -seconds)
Recover an older state without duplicating storage	CREATE TABLE ... CLONE ... AT/BEFORE(...)
Bring back a dropped table, schema, or database	UNDROP
The retention window:

Edition	Default	Maximum
Standard	1 day	1 day
Enterprise and above	1 day	90 days (per object, via DATA_RETENTION_TIME_IN_DAYS)
Why engineers care. INSERT OVERWRITE, TRUNCATE-and-reload, and MERGE are everyday pipeline operations — and every one of them can go wrong when the source is bad. Time Travel means the previous version of the table is still queryable, so you can roll back to the last good load instead of re-running an entire pipeline from scratch.

You never test reload logic against shared source data — you stage it in your own schema first. The cell below copies ORDERS from the read-only PLATPLUS_DB.ROASTERY_SALES schema into a staging table you own, TT_LAB.ORDERS_STAGING. This stands in for the last good nightly load.

Where the retention window is set. 🕳️
Rollback only works because your staging table sits inside a Time Travel retention window, controlled by one object parameter: DATA_RETENTION_TIME_IN_DAYS. It can be set at four levels — account → database → schema → table — and the lowest (most specific) level wins. A table with no value of its own inherits from its schema; the schema from its database; the database from the account default.

Two quick looks tell the whole story. First, SHOW PARAMETERS on the account reports the default value and, in the level column, where it's set — a blank level means it's inherited, not pinned. Then a single query against INFORMATION_SCHEMA reads the effective retention on your database, schema, and staging table side by side:

SHOW PARAMETERS LIKE 'DATA_RETENTION_TIME_IN_DAYS' IN ACCOUNT;

-- SHOW PARAMETERS tells you WHERE a value is pinned; INFORMATION_SCHEMA tells you the effective days per object.
SELECT * FROM (
  SELECT 1 AS lvl, 'DATABASE' AS scope, DATABASE_NAME AS object_name, RETENTION_TIME AS retention_days
  FROM {{my_db}}.INFORMATION_SCHEMA.DATABASES
  WHERE DATABASE_NAME = CURRENT_DATABASE()
  UNION ALL
  SELECT 2, 'SCHEMA', SCHEMA_NAME, RETENTION_TIME
  FROM {{my_db}}.INFORMATION_SCHEMA.SCHEMATA
  WHERE SCHEMA_NAME = 'TT_LAB'
  UNION ALL
  SELECT 3, 'TABLE', TABLE_NAME, RETENTION_TIME
  FROM {{my_db}}.INFORMATION_SCHEMA.TABLES
  WHERE TABLE_SCHEMA = 'TT_LAB' AND TABLE_NAME = 'ORDERS_STAGING'
) ORDER BY lvl;
--no entiendo esta query y que me dice

Review both outputs. The account SHOW PARAMETERS reports 1 with a blank level — the account is running on the default, with nothing pinned above it. The INFORMATION_SCHEMA query then confirms the same 1-day window is effective at the database, schema, and table levels — each inherits from the account because nothing is pinned lower down. (Reading the level column: when it names a higher scope than the object you asked about, that object is inheriting from that scope; when it names the object's own scope, the value is pinned there.) Pin DATA_RETENTION_TIME_IN_DAYS on the schema or table and its retention_days here would rise — the lowest (most specific) setting wins.

Why two tools? SHOW PARAMETERS tells you where a value is set (the level column — inherited vs. pinned); INFORMATION_SCHEMA tells you the effective number of days per object and lets you list many objects at once. Reach for whichever answers the question in front of you.

📌 Clock note. "1 day" is a rolling 24-hour window measured from each change — not a calendar-day boundary. A bad load at 3 PM is recoverable until 3 PM tomorrow. Reference a point more than 24 hours back and the query fails — the history has aged out.

-- The reload job: source was misconfigured and returned only one store's rows
INSERT OVERWRITE INTO {{my_db}}.TT_LAB.ORDERS_STAGING
SELECT * FROM PLATPLUS_DB.ROASTERY_SALES.ORDERS WHERE store_id = 3;
SET bad_overwrite = LAST_QUERY_ID();   -- capture the id of the query that just ran

SET bad_overwrite = (
  SELECT QUERY_ID FROM TABLE(INFORMATION_SCHEMA.QUERY_HISTORY())
  WHERE QUERY_TEXT ILIKE 'INSERT OVERWRITE%ORDERS_STAGING%'
    AND QUERY_TYPE = 'INSERT'
    AND ROWS_PRODUCED > 0
  ORDER BY START_TIME DESC LIMIT 1
);
SELECT $bad_overwrite AS captured_query_id;

📌 Lab shortcut vs. real life. You captured $bad_overwrite in the very cell that caused it — tidy for a lab, but not how it happens in a pipeline. In production the damage surfaces when a downstream model breaks or a dashboard goes flat, and you'd trace the offending job in Query History (filter by warehouse, time window, and target table). CoCo can run that search for you:

4 · Look Back With BEFORE
BEFORE(statement => ...) gives you a read-only view of the table immediately before a specific statement ran. Because you captured the overwrite's query id, you can point straight at the last good state — no guessing at timestamps.
Your turn — fill in the blank. You know which statement clobbered the table ($bad_overwrite). Complete the Time Travel clause that shows the staging table's state immediately before that job ran.

-- The state right before the bad overwrite — fill in the Time Travel clause
SELECT COUNT(*) AS rows_before_overwrite
FROM {{my_db}}.TT_LAB.ORDERS_STAGING BEFORE(statement => $bad_overwrite);

CoCo Assist
When a load goes wrong, CoCo is your recovery partner — it can find the offending job, explain which Time Travel clause to use, and draft the rollback SQL. Here's how you'd use it in the moment.

How to get the most from this section:

Read CoCo's response carefully — the explanation is where the learning happens.
CoCo is interactive — ask follow-ups until it clicks ("What if the overwrite ran inside a stored procedure?").
The prompts below are starting points — your real learning comes from trying your own.

Example 1: Choose the right recovery clause

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

My pipeline ran an INSERT OVERWRITE that replaced good rows with bad data. Explain how to recover the prior state with Time Travel, and when to use BEFORE(statement) vs AT(timestamp) vs AT(offset).
Example 2: Find the job that clobbered the table

🤖 CoCo Prompt — click to copy, then paste into the CoCo panel:

Search my query history in INFORMATION_SCHEMA for INSERT OVERWRITE or TRUNCATE statements against ORDERS_STAGING in the last 24 hours. Show the query id, timestamp, and rows affected, then write the CLONE ... BEFORE statement to roll it back.
These are just examples. CoCo can help with any recovery question: "Is my retention window long enough to recover this?", "How do I make INSERT OVERWRITE safer next time?", "Clone yesterday's state into a backfill table for me." Ask in plain English and follow up until you're confident.

Recover With a Point-in-Time Clone
The safe rollback is: clone the good state into a new table, verify it, then swap it in. You never overwrite the live staging table until you're sure — and downstream models keep reading the current object name once you rename the good copy into place.

A CLONE is zero-copy — near-instant, no extra storage until the clone and source diverge. Cloning BEFORE(statement => $bad_overwrite) gives you the full pre-overwrite state.

-- Zero-copy clone of the pre-overwrite state into a new table you can inspect
CREATE OR REPLACE TABLE {{my_db}}.TT_LAB.ORDERS_STAGING_RECOVERED
CLONE {{my_db}}.TT_LAB.ORDERS_STAGING BEFORE(statement => $bad_overwrite);   -- zero-copy copy keyword

SELECT COUNT(*) AS recovered_rows FROM {{my_db}}.TT_LAB.ORDERS_STAGING_RECOVERED;

Review the output. recovered_rows matches good_load_rows. The live staging table is still in its damaged state — you've lost nothing by inspecting the clone first.

Another use: clone a past state for a backfill 📸
Recovery isn't the only use of Time Travel. Because a clone is zero-copy, you can cheaply materialise any past state as its own table — perfect for a backfill or a "what did the data look like before last night's run?" investigation, without touching the live table or duplicating storage. Do this now, before the swap — while ORDERS_STAGING still carries the history that $bad_overwrite points to.

Here you'll clone the pre-overwrite state into a dated backfill table — the kind of artifact you'd hand to a downstream job to re-derive a day's metrics.

Your turn — write this one yourself. You just cloned the pre-overwrite state to recover it. Now use the same move for a backfill: write a zero-copy CLONE ... BEFORE(statement => $bad_overwrite) that materialises that state into a new table ORDERS_BACKFILL, then return its row count. It should match good_load_rows.

Review the output. You now have an independent ORDERS_BACKFILL table holding the historical state — created instantly, consuming no extra storage until it diverges from its source. That's the zero-copy clone earning its keep.

Swap the recovered table in — atomically. 🔁
You've verified the clone. Now make it the live staging table. Snowflake's ALTER TABLE … SWAP WITH exchanges two tables — names, data, and metadata — in a single atomic transaction. There's never an instant where ORDERS_STAGING doesn't exist, so downstream models reading it mid-swap are never disrupted. After the swap the good load is ORDERS_STAGING; the thin bad slice lands in ORDERS_STAGING_RECOVERED, which you drop.

-- Atomic swap: ORDERS_STAGING and the recovered clone trade places in ONE transaction,
-- so downstream jobs reading ORDERS_STAGING are never disrupted mid-swap.
ALTER TABLE {{my_db}}.TT_LAB.ORDERS_STAGING
  SWAP WITH {{my_db}}.TT_LAB.ORDERS_STAGING_RECOVERED;

-- After the swap, the bad slice now sits in ORDERS_STAGING_RECOVERED — drop that leftover.
DROP TABLE {{my_db}}.TT_LAB.ORDERS_STAGING_RECOVERED;

SELECT COUNT(*) AS final_rows FROM {{my_db}}.TT_LAB.ORDERS_STAGING;

Review the output. final_rows matches good_load_rows — staging is rolled back to the last good load. Investigate → look back → recover → verify → swap. That's the pipeline rollback loop.

Why SWAP WITH and not DROP + RENAME? Dropping then renaming leaves a window where ORDERS_STAGING doesn't exist — and a downstream job hitting it in that instant fails. ALTER TABLE … SWAP WITH … swaps the two tables in a single atomic transaction, so the name always resolves. That matters most in a pipeline, where other jobs read the table continuously.

One more tool: UNDROP. ↩️
CLONE … BEFORE recovers row-level damage from a bad load. But if a cleanup job drops the whole staging table, there's a simpler rescue within the retention window: UNDROP.

First, drop the table and try to query it — you'll see the failure. Then, in the next cell, recover it with a single command.
UNDROP TABLE {{my_db}}.TT_LAB.ORDERS_STAGING;   -- one-statement recovery of a dropped table

SELECT COUNT(*) AS rows_after_undrop FROM {{my_db}}.TT_LAB.ORDERS_STAGING;

-- The audit trail: every recent statement that touched ORDERS_STAGING, newest first.
-- INFORMATION_SCHEMA.QUERY_HISTORY is a table function — wrap it in TABLE(...).
SELECT QUERY_ID, QUERY_TYPE, EXECUTION_STATUS, START_TIME, QUERY_TEXT
FROM TABLE({{my_db}}.INFORMATION_SCHEMA.QUERY_HISTORY(RESULT_LIMIT => 200))
WHERE QUERY_TEXT ILIKE '%ORDERS_STAGING%'
ORDER BY START_TIME DESC;

Review the output. Read top-to-bottom (newest first) and you can retrace the whole incident. Your DROP shows as QUERY_TYPE = DROP — and here's the neat part: your UNDROP shows as RESTORE, Snowflake's internal name for the operation. The clone and load statements are all here too. Reconstructing what happened is the first move in any recovery, and QUERY_HISTORY is where you do it.

QUERY_HISTORY is scoped to you. INFORMATION_SCHEMA.QUERY_HISTORY returns your recent queries (last 7 days). Admins use the account-wide SNOWFLAKE.ACCOUNT_USAGE.QUERY_HISTORY view to see across all users — same idea, wider lens.

Snowflake enables you to make unstructured data—like PDFs, images, and audio—fully queryable. This process involves staging, processing with AI functions, extracting structured information, and then analyzing the results, all within Snowflake’s secure environment.

Stage Unstructured Files in Snowflake
Begin by uploading your unstructured files—such as PDFs, images, or audio—into a secure Snowflake stage. This centralizes your data and keeps it within Snowflake’s governance and security model.
Use AI Functions to Process Files
Apply Snowflake’s AI functions directly from SQL to process your files. For example, use AI_PARSE_DOCUMENT to extract text and structure from a PDF, or AI_COMPLETE to analyze images or video frames.
Extract and Structure Content
Once the raw content is parsed, use additional AI functions like AI_EXTRACT to pull out specific fields or details—such as invoice totals or vendor names—turning unstructured data into structured, queryable output.

All the other AI Functions the we covered in the AI Functions module can also be used to process the parsed text.
Query, Join, and Visualize Results
With your data now structured, you can run SQL queries, join it with other datasets, and visualize insights—all within Snowflake. This enables seamless analysis and reporting without moving data between systems.

AI_PARSE_DOCUMENT reads documents like PDFs and returns their text and layout as structured output. It supports two modes: LAYOUT, which preserves headings and tables, and OCR, which extracts text from scanned images.

AI_EXTRACT takes the parsed text from a document and extracts specific fields you define, such as totals or vendor names. It’s the step that turns raw content into structured, actionable data.

By chaining AI_PARSE_DOCUMENT and AI_EXTRACT, you can quickly move from unstructured files to query-ready tables.

AI_COMPLETE is a versatile function that can analyze content, summarize information, or generate insights from parsed data. It’s especially useful for more advanced or multi-modal use cases, such as analyzing images or video frames.

This function helps you go beyond extraction, enabling richer analysis and automation within Snowflake.

AI_TRANSCRIBE transcribes audio and video files stored in a stage, extracting text, timestamps, and speaker information.

AI_PARSE_DOCUMENT

AI_PARSE_DOCUMENT extracts text, data, layout elements, and images from documents, enabling end-to-end, multimodal document processing pipelines at enterprise scale.

AI_PARSE_DOCUMENT offers two extraction modes. Explore their differences below:
LAYOUT mode is designed to preserve the original structure of your document, including headings, tables, and columns. This is especially useful for PDFs that contain organized information, such as invoices or reports, where the layout provides important context.

When you use LAYOUT mode, the output retains the visual hierarchy and relationships between elements, making it easier to extract structured data later. Choose this mode when you need to maintain the document’s formatting for downstream analysis.

LAYOUT mode is required for image extraction.

OCR mode is ideal for scanned text-heavy documents, where the content is not natively digital. It uses optical character recognition to convert images of text into machine-readable content, enabling analysis of documents that would otherwise be inaccessible.

The output from OCR mode is plain text, without the original layout or formatting. Use this mode when working with scanned contracts, receipts, or handwritten notes that need to be digitized for further processing.

Start by running AI_PARSE_DOCUMENT on your file to pull out all the text and layout information.

Use the TO_FILE() function to point to your staged document. This tells Snowflake which file you want to analyze. The LAYOUT mode is the preferred choice for most use cases.

For example:

SELECT AI_PARSE_DOCUMENT(TO_FILE('@stage/invoice.pdf'), {'mode': 'LAYOUT'});

This step gives you the raw content, ready for further analysis in a structured JSON format.

This output can be queried or passed to other AI functions.

Take the output from AI_PARSE_DOCUMENT and feed it into AI_EXTRACT to pull out specific fields, such as invoice totals or vendor names.

For example:

SELECT AI_EXTRACT(text => parsed_text, responseFormat => {'total':'What is the invoice total?', 'vendor':'Who is the supplier?'});

This turns unstructured text into structured, queryable data fields.

Once you have the extracted fields, use a CREATE TABLE AS SELECT (CTAS) statement to save the results for future queries. This ensures you don’t need to re-parse documents each time you analyze them.

Persisting results makes your workflow efficient and scalable for ongoing analysis.

You can process an entire folder of staged documents in one query - no manual repetition required.

To batch-process multiple documents, use the DIRECTORY() function to list all files in a stage and combine it with AI_PARSE_DOCUMENT in your query. For example:


CREATE OR REPLACE TABLE EXTRACTED_CONTENT AS
SELECT
 RELATIVE_PATH,
 AI_PARSE_DOCUMENT(
 TO_FILE('@DOCS_STAGE', RELATIVE_PATH),
 {'mode': 'LAYOUT'}
 ):content::STRING AS content
FROM DIRECTORY('@DOCS_STAGE')
WHERE RELATIVE_PATH LIKE 'coffee_kb/%.pdf';
This parses every file in the folder at once.

For best results, persist your parsed data using CREATE TABLE AS SELECT (CTAS) so you don’t have to re-parse files, saving both time and compute costs. Always be mindful of token usage and scope your batch jobs to only the files you need.

File Not Found Errors
Always double-check your stage path and TO_FILE arguments. Incorrect paths or file names are a frequent source of errors.

Confirm that your files are uploaded and accessible in the correct stage before running queries.

Empty Extracts
If AI_EXTRACT returns empty results, your extract questions may be too vague. Be specific about the fields you want to pull from the document.

Try rephrasing your questions or providing more context to improve extraction accuracy.

Cost Considerations
Parsing large numbers of documents can consume significant compute and tokens. Batch only what you need and persist results to avoid unnecessary reprocessing.

Monitor your usage and plan batch jobs carefully to manage costs effectively.

How Cortex Search Works
Cortex Search indexes your documents, breaking them into manageable chunks. When you ask a question, it retrieves only the most relevant sections, not the entire document.

This approach is efficient and ensures you get focused, meaningful results from large collections of files.

Retrieval augmented generation (RAG) is a technique for retrieving data from a knowledge base to enhance the generated response of a large language model.

RAG applications leverage Cortex Search with AI_COMPLETE. Cortex Search finds the best content, and then AI_COMPLETE generates a grounded, accurate response based on that content.

This pattern enables you to get precise answers to complex questions, even across thousands of documents.

By indexing and retrieving only what’s relevant, Cortex Search allows you to query massive document sets securely and efficiently. There’s no need to send all your data to an external system.

This makes it practical to analyze enterprise-scale unstructured data directly in Snowflake.

User Submits a Question
The user types a natural language question, such as 'What are the top five suppliers by spend?' into the interface.
Cortex Search Retrieves Chunks
Cortex Search scans the indexed documents and pulls out the most relevant sections that could answer the question. For example, it might find supplier details across thousands of invoices.
AI_COMPLETE Generates an Answer
The AI model reads the retrieved content and generates a clear, grounded answer. This could be a summary, a list, or a direct response based on the actual document data.
CoWork Visualizes the Result
Optionally, CoWork can take the answer and present it as a chart or visual summary, making it easy to interpret and share insights with others.

CoWork is Snowflake’s natural-language front end, designed for business users and analysts. CoWork is powered by Cortex Agents, which orchestrate an LLM to interpret user intent, select the right tools (Cortex Analyst for querying semantic views, Cortex Search for unstructured data, and custom tools for user-defined functions/procedures), and synthesize trustworthy, traceable answers with built-in visualizations, tables, or generated documents.

You simply type your question in plain English, and CoWork interprets it, retrieves relevant data, and presents the answer as a chart or summary. For example, an analyst might ask, 'Show total spend by supplier from our contracts.' CoWork uses Cortex Search to find the right document chunks, then AI_COMPLETE to generate the answer, and finally displays the result as a visual chart—no SQL required.

Cortex Search is the engine that powers semantic retrieval across large document sets. It indexes all your parsed documents and, when queried, returns only the most relevant passages based on meaning, not just keywords.

In a business scenario, a user might need to find warranty terms across hundreds of contracts. Cortex Search quickly locates the right sections, enabling fast, accurate answers and supporting downstream tools like CoWork for visualization.

Classify or Describe Images
Automatically identify and tag products or store photos using AI_COMPLETE with TO_FILE(). For example, you can quickly sort images by product type or store layout.

This streamlines inventory management and marketing analysis at scale.

Extract Text from Images
Use AI to read labels, signs, or handwritten notes from images. This is especially useful for digitizing receipts, extracting serial numbers, or processing inspection photos.

All of this can be done securely within Snowflake, without exporting data.

Summarize Video or Audio Clips
AI can watch a training video or listen to a customer call, then generate a summary or extract key points. For example, summarizing a 'how to water the plants' video for employee training.

This helps organizations quickly understand and catalog large volumes of multimedia content.

Combine Text and Visual Sentiment/Analysis
Bring together insights from both text and images for a full-picture view. For example, analyze customer feedback forms with attached photos to assess sentiment and product quality.

This enables richer, more actionable insights for operational and strategic decisions.

Media Type

Primary AI Functions

Common Tasks

Documents

AI_COMPLETE, AI_PARSE_DOCUMENT, AI_EXTRACT

Q&A, summarization, extraction, comparison, chart understanding

Images

AI_COMPLETE, AI_CLASSIFY, AI_EMBED, AI_EXTRACT, AI_SIMILARITY, AI_FILTER

Caption, compare, classify, extract entities, image search

Audio

AI_COMPLETE, AI_TRANSCRIBE

Caption, compare, classify, extract entities, transcribe, identify speakers

Video

AI_COMPLETE, AI_TRANSCRIBE

Summarize, classify, extract metadata, search scenes, transcribe video or audio tracks


1 · Parse all documents at scale
The first step in any unstructured data pipeline: convert raw files into queryable text. We'll use DIRECTORY tables + AI_PARSE_DOCUMENT to process all 8 coffee PDFs in a single statement.

What is a DIRECTORY table? A stage stores files, but a stage is not queryable on its own. Enabling a directory on a stage adds an implicit metadata layer — one queryable row per file, exposing RELATIVE_PATH, SIZE, and LAST_MODIFIED. Querying DIRECTORY('@stage') (a table function) is what lets you drive a set-based INSERT across every file, rather than looping one file at a time. It is the file inventory your pipeline reads from.

About AI_PARSE_DOCUMENT:

This Cortex AI function extracts text, layout, and images from documents on a stage. It supports two modes:

Mode	Best for	What it returns
LAYOUT	Most use cases — PDFs with headings, tables, paragraphs	Preserves reading order, headers, tables, and structural elements. Returns a content field with full extracted text.
OCR	Scanned images, photos of documents, handwritten text	Optical character recognition — extracts text from image-based documents where text isn't embedded.
Key output fields (VARIANT object):

content — the full extracted text in reading order
images — extracted embedded images (base64-encoded), useful for multimodal RAG
layout — structural metadata (headers, paragraphs, tables)
We use LAYOUT mode here since our PDFs have embedded text with structured headings and paragraphs.

Now the core step: parse every PDF the directory query just listed, in a single set-based INSERT. For each file we derive a drink_id from the filename, keep the source path for lineage, and store the extracted text in content. One statement fans out across all 8 documents — no per-file loop — which is the whole point of pairing a DIRECTORY table with AI_PARSE_DOCUMENT.

📌 Timing varies. AI function execution depends on current inference capacity — the same cell might complete in seconds or take several minutes depending on demand. If it's slow, let it run; it will complete.

Your parse results may differ slightly from your neighbour's — that's normal.

AI_PARSE_DOCUMENT is primarily an extraction function (not generation), so output is mostly stable. However, minor differences in paragraph breaks, whitespace, or heading detection can occur between runs. As long as the drink names, topics, and key facts are present, your results are correct.

Pipeline pattern: In production, you'd wrap this INSERT in a Task or Stream that fires when new PDFs land in the stage. The DIRECTORY table acts as your file inventory.

Use AI_CLASSIFY to automatically categorize each drink into serving types.

If you have worked through the earlier labs, this family of AISQL functions should feel familiar — they all follow the same shape: hand the function your text plus a bit of configuration, and it returns a structured result you navigate with :field and cast. AI_CLASSIFY is one of the simplest: give it the content and a fixed list of candidate labels, and it returns the best-fit label. No prior setup, no model to train.

Why this matters (data engineering perspective):

Filtered search & partitioning — A category column lets downstream consumers filter queries (e.g. "show me only hot drinks") without scanning all rows. In larger datasets, this becomes a clustering key candidate (a clustering key controls how Snowflake physically organizes data on disk, making filtered queries dramatically faster).
Data quality gate — Classification acts as a validation step: if a document can't be classified into your known categories, it may be malformed or off-topic. Flag those for review.
Decoupling enrichment from ingestion — By storing categories as a column (not embedded in the content), you can re-classify later with a better model or updated category list without re-parsing the source PDFs.
Best practice: Define your category list explicitly (don't let the model invent categories). This keeps values consistent and queryable — like a controlled list that prevents typos or unexpected values from creeping into your data.

Verify. Cold brew should come back as "Cold Drink". The rest will vary — several may land on "Hot Drink" and others on "Both Hot and Cold" depending on how each PDF reads, and that variation is expected rather than an error. In production, a document that lands in the wrong bucket is a signal — usually that your label list needs tuning (labels too broad, too narrow, or overlapping), or that the source document itself is off-topic and should be flagged for review. You would not hand-fix individual rows; you would fix the labels or the upstream data and re-run.

3 · Embeddings: the primitive behind semantic search
Before we let Snowflake build a search service for us, let's look at the primitive it runs on: vector embeddings. An embedding is a list of numbers (a vector) that captures the meaning of a piece of text. Text with similar meaning produces vectors that point in similar directions, so you can measure similarity with simple vector math — no LLM call, no keyword overlap required.

We'll use AI_EMBED with Snowflake's snowflake-arctic-embed-m-v1.5 model (768 dimensions, runs natively in Cortex — no data leaves your account) and VECTOR_COSINE_SIMILARITY, which scores two vectors from 0 (unrelated) to 1 (identical).

The cell below embeds each drink's text on the fly and ranks every drink by similarity to espresso. Nothing is stored — this is a one-cell demonstration of the idea.

What to notice. The drinks most similar in preparation and description to espresso — the other espresso-based drinks (americano, flat white, latte, cappuccino) — should cluster near the top, while drinks made very differently (cold brew, pour over) tend to sit lower. The exact ordering will vary between runs: embedding similarity is approximate and depends on the parsed text, so read the result as a rough grouping, not a fixed leaderboard. This is pure vector math — no LLM was called to "reason" about the drinks.

Where this goes next: embedding-and-comparing every row by hand doesn't scale, and it only covers doc-to-doc similarity. In the next section you'll create a Cortex Search Service — and the key insight is that it does this embedding step for you, automatically, then adds keyword matching and reranking on top so you can query with natural language. You rarely embed by hand in production; you reach for embeddings directly only for capabilities Search doesn't expose, like the "find similar drinks" recommendation above.

Create a Cortex Search Service
A Cortex Search Service indexes your text data and provides semantic search (understanding meaning, not just matching keywords). This is what powers the Coffee Kiosk app's natural-language lookup.

Why this matters (data engineering perspective):

Decouples retrieval from application logic — The search service handles indexing, ranking, and relevance scoring. Your app just sends a query string and gets results back. No need to build and maintain your own search infrastructure.
Automatic index refresh — The TARGET_LAG parameter controls how quickly new/updated rows become searchable. You don't need to manually rebuild indexes when data changes.
Filterable attributes — The ATTRIBUTES clause lets consumers filter results by metadata columns (like category) without building separate filtered indexes.
Use cases for data engineers:

Use Case	What's indexed	Why semantic search beats keyword
Customer-facing Q&A (this lab)	Product descriptions, menus	Customers ask natural questions ("something sweet") not exact terms
Internal knowledge base	Policy docs, runbooks, SOPs	Engineers search by intent ("how to handle timeout errors") not doc titles
Support ticket routing	Historical tickets + resolutions	Match new tickets to similar past issues even when phrased differently
Compliance & audit	Contracts, regulatory filings	Find relevant clauses without knowing the exact legal terminology
Statement breakdown:

Clause	What it does
ON content	The text column to index for semantic search
ATTRIBUTES category	Metadata columns available for filtering at query time
WAREHOUSE = {{my_wh}}	Compute used to build and refresh the index
TARGET_LAG = '1 hour'	Maximum delay before new rows become searchable
AS (SELECT ...)	The source query — defines what data feeds the index
Incremental by design: When new documents are added to your knowledge base table, the search service automatically picks them up on the next refresh cycle (controlled by TARGET_LAG). You don't rebuild the index or recreate the service — just INSERT new rows and they become searchable within the lag window. This is why the search service is a managed object, not a one-off query.

Best practice: Set TARGET_LAG based on your freshness requirements vs. cost. A 1-hour lag is good for content that changes infrequently (like menu PDFs). For real-time inventory, you'd use a shorter lag — but shorter lag = more frequent compute = higher cost.
Test the search service
Query it with natural language — it returns the most relevant documents.

SEARCH_PREVIEW is for testing only — not for production use.

The function we use below (SNOWFLAKE.CORTEX.SEARCH_PREVIEW) is a convenience function designed for ad-hoc testing in worksheets and notebooks. It is not performant at scale and should never be called from an application or automated pipeline.

In production, you would:

Call the search service via the REST API or Python SDK from your application layer
Use a Cortex Agent (which we build in Section 5) that handles retrieval internally
Query from a Streamlit app using the snowflake.cortex Python package
Think of SEARCH_PREVIEW like a SELECT * with no WHERE clause — fine for a quick sanity check, not something you'd put behind a customer-facing endpoint.

Let's ask the service a real question: "Which drink is lowest in caffeine?" The query below sends that natural-language question to the service and formats the top 3 matches as a table. Read the results with the caveat in mind that follows.

-- Search for drinks that match a question (formatted as a table)
SELECT
    f.value:"drink_id"::STRING AS drink_id,
    LEFT(f.value:"content"::STRING, 200) AS content_preview
FROM TABLE(FLATTEN(
    PARSE_JSON(SNOWFLAKE.CORTEX.SEARCH_PREVIEW(
        '{{my_db}}.RAW.COFFEE_SEARCH_SVC',
        '{
            "query": "Which drink is lowest in caffeine?",
            "columns": ["drink_id", "content"],
            "limit": 3
        }'
    )):results
)) f;

How it works — hybrid retrieval, not question-answering. Cortex Search is not pure semantic search and it is not pure keyword search — it runs both: vector search for semantically similar text, keyword search for lexically matching terms, and a semantic reranking step to order the final results. That is why "lowest caffeine" surfaces caffeine-related drinks even when the PDFs never use that exact phrase. The TARGET_LAG of 1 hour means new documents become searchable within an hour of landing in the table.

Retrieval ≠ reasoning. Notice that cold brew may appear in the results even though it is high in caffeine. This is a common point of confusion: Cortex Search is a retrieval system, not a question-answering system. It finds documents semantically and lexically related to your query terms — here, anything that talks about caffeine — it does not reason about which drink is actually lowest. Getting a reasoned answer ("the lowest-caffeine drink is X") is the job of the Agent you build next, which sends these retrieved documents to an LLM to reason over.

About LLM non-determinism — important from this point forward.

Starting with the Agent and AI_COMPLETE cells below, you'll see free-form text generation. Unlike the extraction and search steps above, generative AI is non-deterministic — even with the same model, prompt, and data, each run produces slightly different output.

Why? Models use temperature and top-k sampling during generation. These introduce controlled randomness so responses sound natural rather than robotic. The same input can follow different valid paths through the model's probability space.

How much variation to expect by function:

How much variation to expect by function:

Function	Variability	Why
AI_PARSE_DOCUMENT	Low	Extraction — reads what's in the PDF. You already ran this above.
AI_CLASSIFY	Low–Medium	Constrained to your category list, but confidence scores may shift slightly.
Cortex Search Service	Low	Retrieval is mostly deterministic — same query returns same ranked results.
AI_COMPLETE	High	Free-form generation — wording, structure, and detail vary each run.
Cortex Agent	High	Combines retrieval + generation — both context selection and answer text can differ.
AI_EMBED	None	Deterministic — same input always produces the same vector.
What "correct" looks like from here: Your Agent and AI_COMPLETE answers should cover the same facts from the knowledge base, but may be worded completely differently from a neighbour's output. That's expected — focus on whether the answer is grounded in the source data, not on matching exact phrasing.

5 · Create a Cortex Agent
A Cortex Agent combines a search service with an LLM to provide conversational answers. This is the brain behind the Coffee Kiosk app.

Why this matters (data engineering perspective):

Centralizes the RAG pattern — Without an Agent, every application that wants Q&A over your data must implement its own retrieve-then-generate logic. An Agent encapsulates this: one object, one endpoint, consistent behaviour.
Grounded answers — The Agent is designed to answer from your indexed data (the search service), which reduces hallucination (it does not eliminate it). When the answer isn't in your knowledge base, a well-instructed agent should say so rather than guess — which is exactly why the response guardrail matters.
No prompt engineering in the app — The application just sends a user question. The Agent handles retrieval, context assembly, and generation internally. This separates data infrastructure (your job) from UI (the app developer's job).
Statement breakdown:

Part	What it does
CREATE OR REPLACE AGENT	Creates a managed Agent object in your schema (like a table or view — it's a first-class Snowflake object)
COMMENT = '...'	Describes the agent's purpose — useful for discoverability and governance
FROM SPECIFICATION $$ ... $$	YAML block that defines the agent's configuration (tools, resources, behaviour)

tools: section	Lists what the agent can use — here, a cortex_search tool that queries your search service
tool_spec.type	The tool type — cortex_search connects to a Cortex Search Service
tool_spec.name	A reference name (used to link the tool to its resource below)
tool_spec.description	Tells the LLM when to use this tool — important for agents with multiple tools
tool_resources: section	Configures each tool — points the search tool to a specific service and sets parameters like max_results
Key features:

Multi-tool support — An agent can have multiple tools and the LLM decides which to call based on the question. The common ones: a Cortex Search tool (retrieves from unstructured text — what we use here), a Cortex Analyst tool (generates SQL over structured data from a semantic view, for "what were sales last quarter" style questions), and custom tools (stored procedures or UDFs that run your own business logic or call an external system). One agent can combine all three and route each question to the right one.
Versioned specifications — The YAML spec can be updated with ALTER AGENT without rebuilding downstream apps
Callable via REST API or SQL — Applications call the agent through the agent:run REST API (Snowflake's recommended path for apps). From SQL you can call it with SNOWFLAKE.CORTEX.DATA_AGENT_RUN — a utility wrapper around that same API — which is exactly what the cell below uses
Best practice: Keep your Agent pointed at a single, well-scoped search service. If you need multiple knowledge domains (e.g. menu + store policies + allergens), create separate search services and list them all as separate tools in the specification — the Agent will retrieve from the most relevant one per query.
Test the agent — the serving layer of your pipeline
The agent is the culmination of the pipeline you just built: Parse → Classify → Index → Agent. As the data engineer, you own this entire chain. Building and validating the agent is your responsibility — you're ensuring the serving layer works before handing it to the app team or the platform admin.

Why this is your job (not the app developer's or admin's):

You know what data went into the search service and what quality it has
You can validate that the agent returns grounded answers (not hallucinations)
When something breaks downstream, you need to isolate whether it's a data problem, an indexing problem, or a generation problem
The cell below calls the agent via SQL using SNOWFLAKE.CORTEX.DATA_AGENT_RUN:

Sends a natural-language question as a JSON message
The agent retrieves relevant documents from the search service
Generates a grounded answer using an LLM
We parse the JSON response and extract just the readable text using LATERAL FLATTEN
Pipeline use case — automated validation after refresh:

In production, after your Task refreshes the knowledge base with new PDFs, you'd call the agent with a known test question and verify the answer still mentions expected keywords. This is a serving-layer smoke test — the same way you'd validate a table has rows after a load, you validate the agent still returns sensible answers after a data change. See the "Agent Smoke Test" cell further below for a working example of this pattern.
Pipeline validation — smoke test the serving layer
Here's the pattern a data engineer would use in production. After new PDFs are parsed and classified into the knowledge-base table, the Cortex Search Service refreshes itself automatically within its TARGET_LAG window — you do not rebuild or "re-index" anything by hand. Once that refresh window has passed and the new content is searchable, run a known test question through the agent and verify the answer contains the keywords you expect. The point of the smoke test is to catch the case where the pipeline ran but the answer quality silently regressed.

This is the same concept as asserting row counts after a table load — but for the AI serving layer. If the agent suddenly stops mentioning "espresso" when asked about espresso, something broke upstream (bad parse, missing doc, index lag).

In production, this would run inside a Task that fires after the knowledge base refresh, logging results to an audit table. Here we run it manually to demonstrate the pattern.

This is just one example. The same pattern — calling an agent as a validation or automation step within a pipeline — applies to many workflows in your organization: verifying documentation agents after wiki updates, testing support-ticket routing after model retraining, or confirming compliance agents still flag the right clauses after policy changes. The point is to see that agents aren't just customer-facing endpoints — they can be integrated into data engineering workflows wherever you need natural-language validation or automated reasoning over unstructured content.

Going further than a keyword check: the CONTAINS(...) smoke test here is deliberately simple. For systematic quality measurement, Snowflake provides Cortex Agent Evaluations and AI Observability — you define a set of test questions with expected answers and Snowflake scores the agent's responses (relevance, groundedness, and more) so you can track quality over time and across model or data changes. The keyword smoke test is the quick in-pipeline guardrail; formal evaluations are the deeper, offline complement.

Compare: The agent’s answers should be grounded in your PDF content. It shouldn’t hallucinate information not in the knowledge base. If it does, that’s a signal to improve your document coverage.

🧑‍💻 Your job stops here. As the data engineer, you built the full pipeline (parse → classify → index → agent) and validated it returns grounded answers. Deploying the agent to end-users via CoWork, controlling who can access it, and monitoring its cost — that's the Platform Admin's responsibility. See the Platform Admin notebook for that side of the story.

Multimodal: Analyze a coffee video
Multimodal AI can process video, images, and audio — not just text. Here we use AI_COMPLETE with gemini-3.1-pro (a model that understands both visual and text input) to analyze a barista making a latte.

Why this matters (data engineering perspective):

Unstructured data isn't just PDFs — Production pipelines increasingly need to handle images (product photos, receipts), video (training footage, security cameras), and audio (call recordings). The same stage-based pattern you used for PDFs works for all media types.
Metadata extraction at scale — Instead of humans manually tagging videos, AI can extract structured metadata (what drink is being made, what equipment is used, quality scores) and write it to a table for downstream analytics.
Quality control & compliance — Analyze barista training videos to verify procedures are followed correctly, or scan product images to detect labelling errors — all automated within your existing Snowflake pipeline.
Use cases for data engineers:

Use Case	Input	What AI extracts
Training compliance	Barista videos on stage	Steps followed, technique quality score
Product catalog enrichment	Product photos	Colour, size, ingredients visible on label
Customer feedback	Audio recordings	Sentiment, topics mentioned, complaints
Document digitization	Scanned receipts/forms	Line items, totals, dates (beyond what OCR alone provides)
Best practice: Process media files asynchronously (via Tasks) since video/image analysis is slower and more expensive than text. Store the AI-extracted insights as structured columns alongside a reference to the source file — never discard the original.

What the SQL below does:
The cell calls AI_COMPLETE with a multimodal model (gemini-3.1-pro) and passes it a video file from a Snowflake stage.

Statement breakdown:

Part	What it does
AI_COMPLETE('gemini-3.1-pro', ...)	Calls the LLM — but with a model that can understand both text and visual/video input
TO_FILE('@...DOCS_STAGE', 'coffee_videos/...')	Converts a staged file into a FILE object the model can process
The text prompt	Tells the model what to extract from the video (drink identification, steps, quality rating)
Why gemini-3.1-pro?

It's one of the few models available in Snowflake Cortex that supports multimodal input (text + images + video)
Text-only models (like llama3.1-70b) cannot process files — they'd ignore the video entirely
For video analysis, you need a model specifically designed to understand visual frames over time
What to expect: The model watches the video, identifies the drink being prepared, describes the barista's steps, and rates the overall drink presentation. Output will be a text description — not structured data — because video analysis is generative.

Pipeline pattern — store video insights for downstream use
The query above is an ad-hoc analysis. In a real pipeline, you'd process video files and store the extracted insights as structured data in a table — making them queryable, joinable, and available to downstream processes.

This is just one use case. The same pattern — process media, extract structured metadata, store in a table — applies to many workflows: analyzing barista training videos for compliance, scanning product photos for label accuracy, processing customer video reviews for sentiment. The point is that unstructured media becomes structured, queryable data in your pipeline.

The cell below shows what this looks like: create a table, analyze the video, and INSERT the results as structured columns that any downstream process can consume.

Taking it further — the full composable architecture:

Once video insights are in a table, you can layer the same services you built earlier in this lab on top of it:

Raw Video → AI_COMPLETE (extract) → VIDEO_INSIGHTS table → Cortex Search Service → Cortex Agent
This is the exact same pattern as the PDF pipeline:

Raw PDFs → AI_PARSE_DOCUMENT (extract) → COFFEE_KNOWLEDGE_BASE table → Cortex Search Service → Cortex Agent
The building blocks are interchangeable. You could create a search service over VIDEO_INSIGHTS, add it as a second tool in your agent's specification, and suddenly the Coffee Kiosk app can answer questions from both document knowledge and video-extracted insights — all through the same conversational interface. Every section of this lab is a composable piece of infrastructure, not an isolated exercise.

Why AI_COMPLETE here, and not AI_TRANSCRIBE + AI_EXTRACT? Those are the right tools when the information lives in speech — the Data Analyst lab transcribes a spoken review (AI_TRANSCRIBE turns the audio track into text) and then structures that text with AI_EXTRACT. But AI_TRANSCRIBE only listens; it cannot see. Our question here is visual — what drink is being made, what steps are visible, how it's presented — so we need a multimodal model that watches the video frames. That is AI_COMPLETE with gemini-3.1-pro. Rule of thumb: speech → AI_TRANSCRIBE; pixels/frames → AI_COMPLETE (multimodal).

7 · Cost estimation
Before promoting this pipeline to production, estimate the token budget.

Why this matters (data engineering perspective):

Budget forecasting — Cortex AI functions are billed by tokens consumed. Before deploying, you need to estimate costs so finance and management aren't surprised by the bill.
Pipeline sizing — Token counts determine whether you can process everything in one batch or need to break it into chunks (models have context window limits).
Incremental vs. full refresh trade-off — If re-processing 8 docs costs pennies but re-processing 8,000 costs dollars, that's the justification for incremental processing — only touch files that are actually new. The pipeline Task you build next does exactly this with a NOT IN check on source_file, so each run parses only PDFs that aren't already in the table.
What the SQL below does:

Column	What it measures
total_docs	Number of documents in the knowledge base
embed_tokens	Total tokens consumed if you embed all documents (one-time ingestion cost)
llm_tokens	Total tokens if all documents were passed to an LLM (e.g., for summarization or classification)
avg_tokens_per_doc	Average tokens per document — useful for estimating costs as the collection grows

How AI_COUNT_TOKENS works:

First argument: the function name (e.g., 'ai_embed', 'ai_complete') — different functions tokenize differently
Second argument: the model name — different models have different tokenizers
Third argument: the text to count
It returns an integer token count without actually calling the model — so it's cheap to run
Best practice: Run cost estimation before and after scaling. A pipeline that costs $0.02 for 8 documents might cost $200 for 80,000. Use these numbers to justify incremental processing, choose smaller/cheaper models where quality allows, and set alerts on token consumption.

What this estimate does and does not cover. AI_COUNT_TOKENS gives you the text-token cost of the token-billed functions — here, embedding text and passing text to an LLM (e.g. classification). Two costs in this lab are billed differently and are not captured by the query below: AI_PARSE_DOCUMENT is billed per page, and the multimodal video AI_COMPLETE (gemini-3.1-pro) is billed on multimodal input, not simple text tokens. Treat the number below as the text-processing slice of the bill, and size the per-page and video costs separately from their own usage.


Use Case	What you're estimating
New pipeline deployment	Total cost of initial backfill (embed all existing docs)
Scaling assessment	Cost if document count grows 10x or 100x
Model selection	Compare token costs between different models for the same task
Refresh frequency planning	Daily vs. hourly refresh — how many tokens per cycle?

How to read these results:

Note: The numbers below are approximate examples. Your results may differ slightly if AI_PARSE_DOCUMENT extracted slightly different text in Section 1. Token counting itself is deterministic (same text = same count), but the source text can vary between runs. Focus on the magnitude and pattern, not exact values.

Column	Example result	What it means
TOTAL_DOCS	8	You have 8 documents in the knowledge base
EMBED_TOKENS	~3,900	Embedding all 8 docs consumed about 3,900 tokens — this is a one-time cost at ingestion
LLM_TOKENS	~3,960	If you passed all content to an LLM (e.g., for classification or summarization), it would consume about 3,960 tokens
AVG_TOKENS_PER_DOC	~495	Each document averages about 495 tokens — well within a single model context window
Putting it in perspective:

Most Cortex models have context windows of 4,000–128,000 tokens, so ~495 tokens/doc is small
At ~
0.001
–
0.001–0.003 per 1K tokens (depending on model), 8 docs costs fractions of a cent
But multiply by 10,000 docs and daily refreshes — now you're at dollars per day
The AVG_TOKENS_PER_DOC number is your key multiplier: new_docs_per_day × avg_tokens × cost_per_token = daily_cost
Rule of thumb: If avg_tokens_per_doc is high (>2,000), consider chunking documents before embedding. If total_tokens for a full refresh exceeds your budget, that's your signal to implement incremental processing.

Scale planning: 8 docs is small. But if this were a chain with 500 menu items, 50 locations, and daily updates, those tokens add up. Use
incremental logic (only process new/changed documents) and monitor token consumption over time. The numbers from this query are your baseline — multiply by your expected growth rate to forecast monthly costs.
Building the automated pipeline — setup: a stage and a simulated new file
With the manual pieces built and costed, the rest of this section assembles them into one automated pipeline that processes new files on its own. First we need a new file for it to find. We'll:

To prove the pipeline Task actually processes new files, we need a new PDF that isn't already in the knowledge base. We'll:

Create a stage in your database to hold new uploads
Generate a simple PDF for a new drink (matcha_latte) using Python
Upload it to your stage
When the Task runs, it reads from both the shared stage (existing drinks) and your stage (new uploads). This simulates what happens in production when new content arrives.

Why upload before creating the Task? We upload the file first so the Task has something to find on its very first run — saving you an extra 2-minute wait. In production, the order is reversed: the automation is deployed first, then new files arrive over time. The end result is the same — the Task's incremental logic processes whatever is new regardless of when it was uploaded.
Why ENCRYPTION = (TYPE = 'SNOWFLAKE_SSE')? Cortex AI file functions — AI_PARSE_DOCUMENT, and the multimodal AI_COMPLETE over TO_FILE, and AI_TRANSCRIBE — require the stage holding the media to use server-side encryption. SNOWFLAKE_SSE means Snowflake manages the encryption keys and encrypts the files at rest, and it's what makes the staged files readable by these functions. A stage created without SSE will fail when an AI function tries to read from it. (The shared DOCS_STAGE you parsed from earlier is already SSE-encrypted; here you set it explicitly because you own this stage.)

The cell below generates a small PDF for a brand-new drink (matcha_latte) entirely in Python — no external libraries — and uploads it to the stage you just created. The PDF-building code is verbose and not the point of this lab, so it's collapsed to show only its output. Just run it: you should see a confirmation that matcha_latte.pdf was uploaded. This is the "new file" your automated pipeline will discover.
CoCo Assist — Build the Full Automated Pipeline
This is where everything comes together. You've manually built each piece of the pipeline:

Parse PDFs into text (Section 1)
Classify content by category (Section 2)
Index via Cortex Search Service (Section 3 — auto-refreshes)
And you just created a stage with a new test PDF (matcha_latte.pdf) that hasn't been processed yet.

Now your team lead asks: "Can you automate this so the pipeline runs end-to-end whenever new PDFs arrive — from either the shared stage or our upload stage?"

Instead of writing this yourself, let's use CoCo to generate the SQL. This is the real-world workflow: you describe the WHAT, CoCo handles the HOW.

Set Claude Opus 4.8 (or later) as the selected model.
In the Cortex Code chat panel select Claude Opus 4.8 (or later) as the model to use for generation.
🔴 ACTION REQUIRED: Change Your Model
Select Claude Opus 4.8 (or later) in the Cortex Code panel now.

Note that this model family is described in the selector as Most capable for ambitious work and that is exactly what we are undertaking in the following example.

CoCo model selector

What this prompt asks CoCo to build (in plain language):

A scheduled job (Task) that runs every 2 minutes and performs the complete pipeline, reading from two stages:

The shared stage (@PLATPLUS_DB.ROASTERY_RAW.DOCS_STAGE/coffee_kb/) — existing menu PDFs
Your upload stage (@{{my_db}}.RAW.COFFEE_DOCS_STAGE) — new PDFs you add
For each new file found on either stage, it:

Parses them into text using AI_PARSE_DOCUMENT
Classifies each new document using AI_CLASSIFY
The Cortex Search Service automatically picks up the new rows on its next refresh — no embedding step needed on your side. Cortex Search embeds the indexed column for you; that's the whole point of using it instead of managing vectors yourself.
On-demand vs. scheduled: We create this Task with no schedule and trigger it once with EXECUTE TASK — perfect for a lab, and for pipelines you run manually. In production you'd typically add a SCHEDULE (hourly, daily) or make it stream-triggered so it fires automatically when new files land. Because it has no schedule, this Task will never run on its own — there's nothing to suspend afterward.
Jargon decoder:

Term in the prompt	What it means
Snowflake Task	A scheduled job that runs SQL on a timer (like a cron job)
(no SCHEDULE)	The Task has no timer — it runs only when you explicitly trigger it with EXECUTE TASK
Two INSERT blocks	One per stage — each checks for new files independently
AI_PARSE_DOCUMENT	Extracts text from PDF files
WHERE ... NOT IN (SELECT source_file ...)	The incremental pattern — only parse files that aren't already in the table
EXECUTE TASK	Triggers a single, on-demand run of the Task right now

What to do with the result:

Copy CoCo's generated SQL
Paste it into the empty cell below
Run it
If it errors, paste the error message back to CoCo — it will fix it
The EXECUTE TASK line runs the pipeline once, immediately
Run the verification cells to confirm 9 rows (including the new drink)
A note on prompting: Prompts are iterative. You may not get perfect output on the first try — that's normal and expected. If CoCo generates something that doesn't quite work, refine your prompt, add more detail, or paste the error back. This back-and-forth is how real engineering with AI assistants works. If you get stuck or want to see what a working solution looks like, expand the "Resolution — Pipeline Task" cell below (it's collapsed by default).

Why this is the culmination: This single Task ties the pipeline together — parse and classify across multiple data sources with an incremental NOT IN guard — and creates a production-ready ingestion flow. The Cortex Search Service and Agent you built earlier automatically benefit from the new rows (Search re-embeds and re-indexes on its own refresh), so there is no additional work on that side.

This iterate-with-CoCo workflow is how engineers build automation without memorizing Task syntax.

Verify the pipeline ran
The EXECUTE TASK line runs the pipeline once, right away — you don't need to wait for a schedule. Give it a few seconds, then run the cells below to confirm it executed.

How to tell if the pipeline processed anything:

Check Task History cell — Look for state = SUCCEEDED. This confirms the Task ran without errors.
If you see EXECUTING — the Task is still running. Give it a few seconds and re-run the Check Task History cell.
If you see no rows at all — the EXECUTE TASK hasn't registered yet. Wait a few seconds and re-run.
Once you see SUCCEEDED, move on to the verification cells below.
Verify Pipeline Results cell — Shows every row with is_classified and parsed_at.
If new files were processed, you'll see rows with recent PARSED_AT timestamps (within the last few minutes)
If all files were already processed earlier in the lab (which is expected!), the Task still ran successfully — it just found nothing new to do. That's the incremental pattern working correctly: no new PDFs on stage = no new rows inserted.
Timing note: The Task's steps (insert → classify → embed) run sequentially within a single execution — they are NOT asynchronous. However, if you run the verification cells while the Task is still executing (state = EXECUTING), you may see a new row without its classification or embedding yet. This doesn't mean embedding failed — it means the Task was mid-execution when you checked. Always wait for SUCCEEDED in the Task History before verifying results.

"The Task succeeded but didn't insert anything" is a valid outcome. It means the NOT IN check correctly detected that all PDFs are already in the table. In production, this is what most runs look like — the Task only does work when new files actually arrive.

Because the Task has no schedule, there's nothing to clean up — it only ran the one time you triggered it and will stay idle until you EXECUTE TASK again.

Make the new drink searchable — force a refresh
The row is in the knowledge base, but it isn't in the Cortex Search Service yet. The service re-indexes on its own within its TARGET_LAG window (you set it to 1 hour), so in normal operation matcha_latte would become searchable within the hour — no action needed.

When you need new content available immediately — a demo, a smoke test, or a document you just added — trigger a manual refresh with ALTER CORTEX SEARCH SERVICE ... REFRESH. It reindexes on the spot instead of waiting for the lag window. Run the refresh cell, then query the service and confirm matcha_latte now comes back.

You created a Cortex Search Service with TARGET_LAG = '1 hour'. What happens when you INSERT new rows into the source table?

You must DROP and recreate the search service to index new data

New rows are immediately searchable with zero delay

The search service automatically picks up the new rows within the TARGET_LAG window — no rebuild or recreation needed
Correct! Cortex Search is incremental by design. New rows become searchable within the TARGET_LAG window. You just INSERT and the service handles re-indexing automatically.

New rows require a manual REFRESH command on the search service

Why store embeddings in the same table as the source content rather than a separate vector store?

It preserves lineage (you always know which content produced which vector) and keeps updates atomic — one INSERT handles both text and embedding together
Correct! Co-location means lineage is implicit, updates are atomic (no sync issues between two stores), and your incremental pattern is simple: WHERE content_embedding IS NULL.

Separate tables would make embeddings take longer to compute

Embeddings must be in the same table for VECTOR_COSINE_SIMILARITY to work

Snowflake doesn't support storing vectors in separate tables

Your pipeline Task uses WHERE content_embedding IS NULL when generating embeddings. What pattern does this implement?

Data validation — it filters out rows with bad content that can't be embedded

Cost optimization — it limits the number of embeddings generated per run to stay under budget

Incremental processing — only compute embeddings for newly inserted rows that haven't been processed yet, avoiding re-work on existing data
Correct! This is the incremental pattern. Each Task run only processes new/unprocessed rows. Without it, you'd re-embed all rows every run — wasting compute on work already done.

Error handling — it retries rows where embedding failed by checking for NULL

What is the advantage of a Cortex Agent over building your own retrieve-then-generate logic with AI_COMPLETE?

Cortex Agents are faster because they skip the search step entirely

Agents are free while AI_COMPLETE consumes credits

Agents can access data outside Snowflake while AI_COMPLETE cannot

The Agent encapsulates the full RAG pattern in one managed object — retrieval, context assembly, and generation happen internally without your app needing to implement any of it
Correct! The Agent is a centralised abstraction. Your app just sends a question; the Agent handles searching, ranking, context assembly, and answer generation. Multiple apps can share the same Agent without duplicating logic.

Key Takeaways
DIRECTORY + AI_PARSE_DOCUMENT = scalable document ingestion pipeline
AI_CLASSIFY enriches parsed data with categorical metadata
Cortex Search Service provides semantic search over your document collection
Cortex Agent combines search + LLM for conversational Q&A
AI_EMBED is the embedding primitive — useful directly for "find similar" (Section 3), and used under the hood by Cortex Search
Multimodal AI (gemini) can analyze video content in the same pipeline
Production pattern: Parse → Classify → Index (Search, which embeds for you) → Serve (Agent)
What's Next — The Other Personas:

The Data Analyst notebook shows the Streamlit prototype kiosk that proves this concept to stakeholders
The Platform Admin notebook covers governance (PII redaction, content moderation, cost monitoring) and deploys the production kiosk via CoWork
Together, all three personas create a complete, governed, customer-facing AI system




