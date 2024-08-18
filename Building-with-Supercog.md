Supercog helps you do work and automate tasks using the power of _agents_ - LLM-based programs connected to live systems and data.

[Demo videos](https://www.youtube.com/@supercog-ai)

[Basic product demo](https://www.loom.com/share/b830cfe88b964ecfa31dea1230808338?sid=9621bda0-2c6e-4b15-b8aa-66426f0b5f78)

## Prototyping new AI Applications

Supercog is great for experimenting and for prototyping new generative AI applications. Building applications with code takes a lot of work, while prototyping with ChatGPT is limited to writing prompts and document analysis.

With Supercog you can prototype a whole application as an Agent, including multi-step flows, testing different LLMs, and mixing lots of different actions including: 

- text generation and code generation
- document and image analysis
- pulling information from the web
- text to SQL
- file and data processing
- quickly accessing APIs

## Exploring and working with systems

Leverage Supercog's natural language skills and vast training data to help you explore systems at work:

- Ask questions in natural language about any data or schemas from your database or data warehouse.
- Ask for explanations of code. Supercog can understand (and write) even esoteric languges like Salesforce Apex.
- Ask Supercog to introspect schemas in your CRM system, like "please explain the custom fields on our Salesforce Opportunity object". Supercog can also easily synthesize system-specific queries like Salesforce SOQL and JIRA JQL. Quickly explore systems with queries like "show me how many JIRA issues were closed in the APP project this week".

## Processing data

Supercog has a smart "data processing" layer that allows the LLM to orchestrate functions that can query, transform, and insert thousands of records efficiently. Not only are basic data movement tasks easy:

    please download all the Leads from Salesforce and save them to a Snowflake table

but data transformation and synchronization are similarly easy:

    read the excel file new_leads.xlsx, then map the columns of the file to the columns from the Salesforce Lead object. 
    Include "LeadSource" field and set it to "Supercog". 
    Then upsert those records into Salesforce Lead objects matching on the "Email" field.

Data processing is enabled by using Pandas _DataFrames_ to efficiently move data through the system.

## Automating tasks

Beyond just interactive tasks, Agents can be configured to run autonomously in reaction to different events.

- Whenever a new user record appears in our app database, create an associated Contact record in Salesforce. Include web research results based on the domain of the email address.
- Every morning, summarize the updates to any JIRA tickets in a project and post the summary to Slack.
- Download new Load records from Salesforce, save them into a Google Sheet, and email the sheet to my SDR team.

Read about [triggers](./Triggers) and [tools](./Agent-Tools) for more information.

