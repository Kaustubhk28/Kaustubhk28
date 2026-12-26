# Kaustubh Sunil Khedekar

I'm a data engineer in Philadelphia with 5+ years of experience in financial services, education and nonprofits. I build ETL pipelines, the monitoring and access controls around them, and AI tools that answer questions from real data. I mostly work in Python, SQL, Snowflake and AWS.

I'm a Data Specialist at Starmark Financial, and I'm studying for an Executive PhD in Information Technology, specializing in AI.

[Projects](#projects) · [Experience](#experience) · [Skills](#skills) · [Education](#education-and-certifications) · [Get in touch](#get-in-touch)

## Projects

Six of these are live. Pick a picture to try one.

<table>
<tr>
<td width="50%" valign="top"><a href="https://interviewtempo.com/example"><img src="images/interviewtempo.png" width="960" height="504" alt="InterviewTempo, showing an answer marked up with what worked and what was missing"></a><br><b>InterviewTempo:</b> an AI interviewer that explains every score</td>
<td width="50%" valign="top"><a href="https://kaustubhk28.github.io/where-did-the-stars-go/"><img src="images/where-did-the-stars-go.png" width="960" height="504" alt="The sky from Philadelphia, with about 65 stars, beside a truly dark sky with about 2,500"></a><br><b>Where did the stars go?</b> Your city's sky beside a truly dark one</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://kaustubhk28.github.io/gait-recovery/dashboard/"><img src="images/gait-recovery.png" width="960" height="504" alt="A chart of 1,164 patients, most with no clear change once walking pace is taken into account"></a><br><b>Gait recovery:</b> are patients walking better, or only faster?</td>
<td width="50%" valign="top"><a href="https://kaustubhk28.github.io/wearable-telemetry-pipeline/dashboard/"><img src="images/wearable-telemetry-pipeline.png" width="960" height="504" alt="A dashboard of 20 simulated fitness trackers and what they were doing each hour"></a><br><b>Wearable telemetry pipeline:</b> 20 simulated devices, from sensor to dashboard</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="https://kaustubhk28.github.io/every-ball-counts/"><img src="images/every-ball-counts.png" width="960" height="504" alt="A cricket match replay in which Punjab need 10 from 15 balls and go on to lose"></a><br><b>Every Ball Counts:</b> replay any IPL cricket match and watch the odds move</td>
<td width="50%" valign="top"><a href="https://kaustubhk28.github.io/stocks-from-scratch/"><img src="images/stocks-from-scratch.png" width="960" height="504" alt="NVIDIA's sales and profit by year, with each number explained in a sentence"></a><br><b>Stocks from Scratch:</b> real company numbers, explained for beginners</td>
</tr>
</table>

### [InterviewTempo](https://interviewtempo.com)
A website for practicing job interviews with an AI interviewer. Sign-up is by invite for now, and the code is private. I wrote about [how I built it](https://medium.com/@khedekarskaustubh/teaching-an-ai-interviewer-not-to-make-things-up-3c4bd4fd9734).
- Writes questions for your job, level, resume or a pasted job description, and asks a follow-up when an answer leaves something out
- Scores each answer with reasons quoted from what you said, and tracks which skills improve over time
- Takes typed or spoken answers, and runs live voice interviews over WebSockets
- Runs on Google Cloud behind Cloudflare, with automated tests on every change and daily limits on AI use

*Python, FastAPI, PostgreSQL, Redis, React, Docker, GitHub Actions, Claude API*

### [Where did the stars go?](https://github.com/Kaustubhk28/where-did-the-stars-go)
Compares the stars people see from 221 cities with a truly dark sky, using 15 years of reports from volunteers. [See your city's sky](https://kaustubhk28.github.io/where-did-the-stars-go/). I wrote about [the story behind it](https://medium.com/@khedekarskaustubh/the-stars-are-disappearing-unless-you-bring-a-light-meter-e2114cd53131).
- Cleans 267,971 reports with SQL in DuckDB. In 60% of them the universal time had been worked out backwards, which made night look like day
- Compares each place with itself. People report fewer stars than in 2011, but not where someone carried a light meter, so the reports alone can't show how much of the fall is the sky
- Draws tonight's sky for the city you pick, and checks clouds, moonlight and darkness to say if it's a good night for stars

*Python, SQL, DuckDB, NumPy, JavaScript, GitHub Actions*

### [Gait recovery](https://github.com/Kaustubhk28/gait-recovery)
Checks whether patients recovering from a leg injury are really walking better, and how close they are to normal, using 75,732 real force plate recordings. A second part measures squats, lunges and hurdle steps with a depth camera and no markers. [Open the dashboard](https://kaustubhk28.github.io/gait-recovery/dashboard/) or [the camera part](https://kaustubhk28.github.io/gait-recovery/dashboard/#camera).
- Compares each patient with healthy people walking at the same pace. That mattered: 40% of the patients who had looked clearly better no longer did, and a model that ignored pace called 68% of healthy slow walkers injured
- Works out a normal range and tests it in a second lab. It flagged 20% of healthy steps there instead of 5%, so it needs checking before anyone uses it somewhere new
- Turns Azure Kinect recordings into joint angles. Two cameras filming the same squat disagreed by more than a real change for 11 of 44 people
- Checks the recordings in Python, works out the results with dbt in PostgreSQL, and updates the dashboard only if every dbt test passes

*Python, SQL, dbt, PostgreSQL, scikit-learn, Docker, GitHub Actions*

### [Wearable telemetry pipeline](https://github.com/Kaustubhk28/wearable-telemetry-pipeline)
Simulates 20 fitness trackers and moves their readings through AWS to a dashboard. [Open the dashboard demo](https://kaustubhk28.github.io/wearable-telemetry-pipeline/dashboard/).
- A Lambda function writes new readings to DynamoDB and archives them to S3 by hour
- An API checks incoming readings, saves them and answers queries by device and time
- 154 automated tests run against simulated AWS services

*Python, FastAPI, Lambda, DynamoDB, S3, CloudWatch, CloudFormation, Docker*

### [Every Ball Counts](https://github.com/Kaustubhk28/every-ball-counts)
Replays any Indian Premier League cricket match since 2008 and shows each team's chance of winning after every ball. [Replay a match](https://kaustubhk28.github.io/every-ball-counts/).
- Works out the score, wickets and runs needed after nearly 300,000 real balls, using SQL in DuckDB
- Predicts the winner as a match unfolds. Halfway through a chase it was right 80% of the time, tested on 405 matches using only earlier seasons
- Fetches new matches every morning during the season with GitHub Actions, and only updates the page if every test passes

*Python, SQL, DuckDB, scikit-learn, JavaScript, GitHub Actions*

### [Stocks from Scratch](https://github.com/Kaustubhk28/stocks-from-scratch)
Shows beginners how stocks work, using real sales and profit from 20 large companies. Tap a tricky word to see what it means. [Open the page](https://kaustubhk28.github.io/stocks-from-scratch/).
- Cleans official company filings with SQL in DuckDB. Companies have used five different labels for sales, and some change old numbers years later
- Turns a price file you download into charts of moving averages, Bollinger Bands and RSI, without uploading it anywhere
- Replaces a daily email report I ran on five AWS services in 2024. The AWS version now needs two, Lambda and S3, and runs only when I start it

*Python, SQL, DuckDB, JavaScript, Lambda, S3, CloudFormation, GitHub Actions*

### Earlier projects
- **[Daily stock report](https://github.com/Kaustubhk28/Stock-Market-Analysis)** (2024): emailed subscribers a daily report on 20 large companies, from a Docker container on AWS Lambda that EventBridge started each morning. Stocks from Scratch replaced it. *Python, Lambda, ECR, EventBridge, SES, DynamoDB, Docker*
- **[OTT subscription database](https://github.com/Kaustubhk28/OTT-Subscription-Model)**: a SQL Server database for a streaming service, built by a team of five, with stored procedures, encrypted customer data and a [Tableau dashboard](https://public.tableau.com/app/profile/kaustubh.khedekar/viz/OTTSubscriptionBasedModel-Netflix/Netflix). *T-SQL, SQL Server, Tableau*
- **[IPL cricket chatbot](https://github.com/Kaustubhk28/SQL-GPT)** (2024, retired): turned questions in plain English into SQL. Every Ball Counts replaced it. *Python, Snowflake, LangChain, GPT-4, Streamlit*

## Experience

### Data Specialist, Starmark Financial
*February 2025 – present*
- **Pipelines:** own the ETL layer for 12+ vendor and API integrations, loading 10K+ payment records a month into PostgreSQL, 99% of them cleanly
- **AI assistant:** built an assistant on the Claude API that answers leadership's questions from live reports and documents. It replaced a self-hosted chatbot I'd built earlier and cut response time from over 60 seconds to 7. It checks permissions, leaves out personal data and records every answer
- **Monitoring:** standardized logging across 70 scheduled jobs, with email alerts and a dashboard, replacing 30 minutes a day of checking logs by hand
- **CI/CD:** set up version control and releases with GitHub Actions, with required tests and code review, cutting deployment errors by 95%
- **Data governance:** expanded access control from 3 roles to 7 levels with row-level filtering, and helped pass a SOC 2 audit
- **Reporting:** built 15+ self-service dashboards, and a letter tool that saves 20 hours a week of manual drafting

### Data Analyst, KeelWorks Foundation
*February 2024 – January 2025*
- Built an FAQ chatbot with FastAPI and SBERT that covers 150+ topics, cutting response times by 30%
- Built an API that finds personal details in 50+ applications a month, cutting manual review by 40%
- Drove 3 major releases over 8 two-week sprints, from API versioning to testing and deployment

### Data Analyst Intern, Bridge to Calculus
*June 2023 – December 2023*
- Moved a 30-year dataset of 28,000+ records into a Snowflake data warehouse with a star schema
- Built Tableau dashboards that forecast donations
- Mentored 25 students in data analytics and Excel; 90% earned their certificate

### Data Analyst and Trainer, Robokart
*December 2019 – August 2021*
- Ran Alteryx ETL workflows across 3 sources and 10,000+ student records, with 99.5% accuracy
- Built Power BI dashboards to track training results
- Taught Python, JavaScript and robotics to 30+ students

## Skills

- **Data engineering:** ETL and ELT, dbt, SFTP and REST integrations, data validation, pipeline monitoring, star schemas, access control
- **Languages:** Python (pandas, Flask, FastAPI, Streamlit), SQL, JavaScript
- **Databases:** PostgreSQL, Snowflake, DuckDB, SQL Server, MySQL, DynamoDB
- **Cloud:** AWS (Lambda, S3, EC2, RDS, DynamoDB, EventBridge, CloudWatch, SES), Azure
- **AI:** RAG, hybrid search, Claude API, GPT-4, LangChain, SBERT, ChromaDB, Ollama
- **Tools:** Docker, Git, GitHub Actions, pytest, Ruff, Airflow, Alteryx
- **Analysis and dashboards:** Tableau, Power BI, scikit-learn, SciPy, statsmodels, time series, A/B testing

## Education and certifications

- **Executive PhD in Information Technology (AI)**, University of the Cumberlands, started 2026
- **M.S. in Industrial Engineering**, Northeastern University, 2023, GPA 3.7
- **B.E. in Mechanical Engineering**, A. P. Shah Institute of Technology, 2019
- **AWS Certified:** Solutions Architect – Associate, and Cloud Practitioner

## Get in touch

[LinkedIn](https://www.linkedin.com/in/kaustubhsk) · [Portfolio](https://kaustubhk28.github.io) · [InterviewTempo](https://interviewtempo.com) · [Email](mailto:khedekarskaustubh@gmail.com) · [Tableau](https://public.tableau.com/app/profile/kaustubh.khedekar/vizzes) · [Medium](https://medium.com/@khedekarskaustubh)

Away from the keyboard, I'm usually stargazing, hiking, cycling, playing cricket, table tennis or badminton, or blundering at chess.
