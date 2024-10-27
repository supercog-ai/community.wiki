
# AI Image Recognition

The AI Image Recognition Tool provides functionality to analyze images using OpenAI's vision-enabled language models. 
## Key Features
- Analyze images based on user queries
- Support for both image URLs and local image files 
## Main Functions 
**Image Analysis**
- analyze_image: Uses LLM to analyze a given image to answer a specific query 
## Usage Notes
- The tool can process images from URLs or local file paths
- For local files, the tool automatically determines the MIME type and encodes the image data
- The analysis result includes a markdown-formatted image display and the LLM's response 
## Configuration
- This tool requires specifying an OpenAI API key.

# Admin

The AdminTool provides functionality to manage agent schedules and retrieve system information. 
## Key Features
- Retrieve statistics about running jobs and active triggers
- Cancel jobs and triggers
- Get system information
- Fetch current running jobs 
## Main Functions 
**Job and Trigger Management**
- get_running_job_stats: Retrieve statistics about running jobs
- get_active_triggers: Fetch information about active triggers
- cancel_job: Cancel a specific job running on the apscheduler
- cancel_trigger: Cancel a running trigger for a specific agent 

**System Information**
- wakeup: Return context information about the system environment 

**Current Jobs**
- get_current_jobs: Retrieve a list of currently running Agent jobs 
## Usage Notes
- This tool interacts with a trigger service to manage jobs and triggers
- System information includes details like current date/time, OS, Python version, and more 
## Configuration:
- This tool requires tenant ID for authentication and access to the trigger service.

# Amazon S3

The S3 Tool provides functionality to manage Amazon S3 buckets and objects using the AWS SDK for Python (Boto3). 
## Key Features
- List S3 buckets and objects
- Upload, download, copy, and delete files
- Retrieve file metadata
- Generate presigned URLs for temporary access 
## Main Functions 
**Bucket Operations**
- list_s3_buckets: List all S3 buckets available to the provided credentials
- list_files_in_bucket: List files in a specified bucket, with optional prefix filtering 

**File Operations**
- upload_file_to_s3: Upload a local file to an S3 bucket
- download_file_from_s3: Download a file from an S3 bucket to the local system
- copy_file_within_s3: Copy a file from one S3 location to another
- delete_file_from_s3: Delete a file from an S3 bucket 

**Metadata and Access**
- get_file_metadata: Retrieve metadata for a specific file in an S3 bucket
- create_presigned_url: Generate a presigned URL for temporary access to an S3 object 
## Usage Notes
- Ensure proper AWS credentials are provided for authentication
- Handle potential boto3.exceptions.ClientError when using these functions 
## Configuration
- This tool requires specifying AWS credentials (AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY) for authentication.

# Basic Data

The Basic Data Tool provides functionality to work with data objects, particularly pandas DataFrames, within an AI agent environment. 
## Key Features
- Access and preview contents of data objects 
## Main Functions 
**Data Preview**
- load_full_preview_content: Returns the full contents (max 1000 rows) of a given data object 
## Usage Notes
- The tool works with data objects stored in the agent's environment
- For DataFrames, the content is returned in CSV format
- For other data types, the content is converted to a string representation
- The preview is limited to a maximum of 1000 rows for DataFrames The tool does not require API keys or special authentication.

# CSV

The CSV Tool provides functionality to read and write CSV files. 
## Key Features
- Read data from CSV files
- Write data to CSV files 
## Main Functions 
**CSV File Operations**
- access_csv_file: Read from or write to a CSV file 
## Usage Notes
- The tool operates on local CSV files
- File paths should be provided as full paths
- For writing, data should be provided as a list of rows 
## Configuration:
- This tool does not require any special configuration or API keys

# Call Agent

The Agent Tool provides functionality to invoke other agents from within the current agent's execution context. 
## Key Features
- Dynamically create tool functions to call other agents
- Pass prompts to target agents and retrieve their results 
## Main Functions 
**Invoke Target Agent**
- invoke_[agent_name]_agent: Call the specified agent and return its results 
## Usage Notes
- The tool dynamically generates functions named after the target agents
- Each generated function takes a prompt as input and returns the target agent's response 
## Configuration
- This tool requires specifying a target agent ID and name when initializing The tool uses asynchronous execution to call target agents and handles callback management for proper event association in the Langchain framework.

# Charting

The Matplotlib Chart Tool provides functionality to create various types of charts using Matplotlib. 
## Key Features
- Create scatter plots, bar charts, line charts, pie charts, and histograms
- Generate charts from pandas DataFrames 
## Main Functions 
**Scatter Plot**
- create_scatter_plot: Create a customizable scatter plot 

**Bar Chart**
- create_bar_chart: Generate a configurable bar chart (vertical or horizontal) 

**Line Chart**
- create_line_chart: Produce a customizable line chart with multiple lines support 

**Pie Chart**
- create_pie_chart: Create a detailed pie chart with various customization options 

**Histogram**
- create_histogram: Generate a histogram with configurable bins and appearance 

**DataFrame Chart**
- create_dataframe_chart: Create charts (bar, line, or area) from pandas DataFrames 
## Usage Notes
- All chart creation functions return a dictionary containing a markdown-formatted image link
- Charts are automatically saved and uploaded to S3 for easy sharing and embedding

# Code Interpreter

The Code Interpreter Tool provides functionality to execute code dynamically in a sandboxed environment using the E2B Code Interpreter. 
## Key Features
- Execute arbitrary code in a secure sandbox
- Set environment variables for the sandbox environment 
## Main Functions 
**Code Execution**
- execute_code: Run provided code in the sandboxed interpreter and return the execution results 

**Environment Configuration**
- set_env_var: Set an environment variable in the sandbox 
## Usage Notes
- The sandbox environment is created on-demand and persists for a short duration
- Environment variables can be set before code execution 
## Configuration
- This tool requires an E2B API key for authentication. Obtain your API key from https://e2b.dev/docs/getting-started/api-key

# Database

The DatabaseTool provides functionality to interact with various types of databases, primarily focusing on running SQL queries and retrieving database information. 
## Key Features
- Execute SQL queries on the configured database
- Identify the type of the connected database 
## Main Functions 
**Database Querying**
- run_database_query: Executes a SQL query against the configured database and returns a preview of the results as a DataFrame 

**Database Information**
- get_database_type: Returns the type and SQL dialect of the connected database 
## Usage Notes
- The tool supports various database types including PostgreSQL, MySQL, SQLite, and MS SQL Server
- Query results are returned as a preview of a DataFrame 
## Configuration
- This tool requires specifying a database configuration. Configure it with a connection string in the format: `postgresql://user:pass@host/database`.

# DuckDB

The DuckDB Tool provides functionality to work with tabular data using DuckDB, allowing for data loading, manipulation, and querying. 
## Key Features
- Read and write data from various file formats
- Perform SQL queries on dataframes and tables
- Manage DuckDB tables 
## Main Functions 
**File Operations**
- read_file_as_dataframe: Read data from CSV, Parquet, JSON, or Excel files
- write_dataframe_to_file: Write dataframe to CSV, Parquet, or Excel files
- convert_text_to_dataframe: Convert text to a dataframe 

**Dataframe Manipulation**
- add_column_to_dataframe: Add a new column to an existing dataframe
- query_dataframe: Execute SQL queries on dataframes 

**DuckDB Table Operations**
- save_duckdb_table: Store dataframe as a DuckDB table
- load_duckdb_table: Load DuckDB table as a dataframe
- alter_duckdb_table: Modify DuckDB table structure
- query_duckdb_tables: Execute SQL queries on DuckDB tables
- list_duckdb_tables: List all tables in the DuckDB database
- delete_duckdb_table: Remove a table from the DuckDB database 
## Usage Notes
- Column names in SQL queries should be double-quoted
- File formats are inferred from file extensions when not specified 
## Configuration
- This tool requires specifying a database file location in the configuration.

# Dynamic Agent Functions

The Dynamic Agent Tool provides functionality for AI agents to dynamically manage their capabilities and memory. 
## Key Features
- Save important information to long-term memory
- Search for and enable new tools
- Retrieve available system tools 
## Main Functions 
**Memory Management**
- save_memory: Adds a new fact to the agent's long-term memory 

**Tool Management**
- get_available_system_tools: Returns a list of tools that can be enabled for the agent
- search_for_tool: Searches for tools related to a specified purpose
- enable_agent_tool: Enables a specific tool for the AI agent to use 
## Usage Notes
- The save_memory function should only be called for facts that are deemed important to remember
- When enabling a new tool, confirm with the user before using it

# Dynamic Tool Builder

The Dynamic Tool Builder provides functionality to create and manage dynamic tools within the system. 
## Key Features
- Create new tools dynamically
- View details of created tools 
## Main Functions 
**Tool Creation**
- create_dynamic_tool: Dynamically creates and registers a new tool with specified attributes and methods 

**Tool Inspection**
- view_created_tool: Retrieves and displays the source code and documentation for a tool identified by its unique ID 
## Usage Notes
- The Dynamic Tool Builder allows for runtime creation and modification of tools
- Created tools are registered in the system and can be used immediately 
## Configuration
- This tool requires an OpenAI API key for certain operations

# Emotion Logic

The Emotion Logic Tool provides functionality to analyze sentiment in speech files using the Emotion Logic API. 
## Key Features
- Analyze sentiment in speech audio files 
## Main Functions 
**Speech Sentiment Analysis**
- analyze_file: Analyze sentiment in a speech file using the Emotion Logic API 
## Usage Notes
- The tool uses the Emotion Logic cloud service for speech-to-text conversion and sentiment analysis 
## Configuration
- This tool requires API key authentication. Configure it with an API key and API key password for the Emotion Logic service.

# Excel

The Excel Tool provides functionality to read, write, and manipulate Excel files. 
## Key Features
- Read data from Excel files
- Create Excel files from CSV data
- Insert and delete rows and columns
- Manage worksheets 
## Main Functions 
**File Operations**
- read_excel_file: Read data from an Excel file
- create_excel_from_csv: Create a new Excel file from a CSV file 

**Data Manipulation**
- insert_rows: Insert new rows into an Excel worksheet
- insert_cols: Insert new columns into an Excel worksheet
- delete_rows: Delete rows from an Excel worksheet 

**Worksheet Management**
- sheetnames: Get a list of worksheet names in an Excel file
- create_sheet: Create a new worksheet in an Excel file 
## Usage Notes
- Functions accept file paths and worksheet names as parameters
- Row and column operations allow specifying start indices and data to be inserted 
## Configuration:
- This tool does not require any specific configuration or API keys.

# FTP

The FTP Tool provides functionality to interact with FTP servers, allowing file and directory operations. 
## Key Features
- Connect to and disconnect from FTP servers
- Upload and download files
- Manage directories and file permissions 
## Main Functions 
**Connection Management**
- connect: Establish a connection to an FTP server
- disconnect: Close the connection to the FTP server 

**File Operations**
- get_ftp_file: Download a file from the FTP server
- put_ftp_file: Upload a file to the FTP server
- delete_file: Remove a file from the FTP server
- rename_file: Rename a file on the FTP server 

**Directory Operations**
- ls: List files and directories in a specified directory
- mkdir: Create a new directory on the FTP server
- rmdir: Remove a directory from the FTP server 

**Permissions**
- change_permissions: Modify file permissions on the FTP server 
## Usage Notes
- Most functions require an active FTP connection
- File paths are relative to the current working directory on the FTP server 
## Configuration:
- This tool requires FTP server credentials for authentication.

# File Access

The Read File Tool provides functionality to read, save, list, and extract content from various file types. 
## Key Features
- Read contents of different file types
- Save text content to files
- Create directories
- List files in the filesystem 
## Main Functions 

**File Reading**
- read_file: Read and return the contents of a given file, supporting various formats including HTTP URLs, Excel, COBOL, PDF, and more 

**File Saving**
- save_file: Save text content to a file
- save_pdf_file: Convert and save content as a PDF file 

**File System Operations**
- mkdir: Create a new directory
- list_filesystem_files: List available files in a specified directory 
## Usage Notes
- The tool can handle various file types and formats, including remote files via HTTP
- PDF creation supports markdown as input format 
## Configuration:
- This tool does not require any specific API keys or authentication

# File Download

The File Download Tool provides functionality to download files and content from the web. 
## Key Features
- Download files from URLs and save them locally
- Retrieve content directly from web pages, with HTML to text conversion 
## Main Functions 
**File Download**
- download_url_as_file: Downloads a file from a given URL and saves it locally 

**Content Retrieval**
- download_file_content: Fetches content from a URL and returns it as text, with HTML conversion if necessary 
## Usage Notes
- For HTML content, the tool automatically converts it to plain text
- Content retrieval has a default limit of 4000 characters

# Github

The GitTool provides functionality to interact with GitHub repositories and perform various Git operations using the GitHub API. 
## Key Features
- Search GitHub repositories
- Manage issues and pull requests
- Retrieve repository contents
- Create and delete repositories
- Get user information 
## Main Functions 
**Repository Management**
- search_repositories: Search for GitHub repositories based on various criteria
- create_repository: Create a new GitHub repository
- delete_repository: Delete an existing GitHub repository
- get_repository_contents: Retrieve contents of a repository 

**Issues and Pull Requests**
- create_github_issue: Create a new issue in a GitHub repository
- get_github_issues: Retrieve issues from a GitHub repository
- create_pull_request: Create a new pull request
- get_pull_requests: Retrieve pull requests from a repository
- add_comment_to_issue: Add a comment to an existing issue 

**User Information**
- get_user_info: Retrieve information about a GitHub user
- list_user_repositories: List repositories for a specific user 

**Repository-specific Operations**
- list_repository_pull_requests: List pull requests for a specific repository 
## Usage Notes
- All functions interact with the GitHub API and require appropriate permissions 
## Configuration
- This tool requires a GitHub Personal Access Token for authentication. Configure it by setting the 'git_api_key' in the tool's credentials.

# Gmail via IMAP/SMTP

The IMAPTool provides functionality to send and retrieve Gmail messages using IMAP/SMTP protocols. 
## Key Features
- Send email messages via SMTP
- Retrieve emails from Gmail inbox using IMAP 
## Main Functions 
**Email Operations**
- send_email: Send an email message to a specified recipient
- retrieve_emails: Fetch recent emails from the Gmail inbox based on search criteria 
## Usage Notes
- This tool interacts with Gmail using IMAP for retrieving emails and SMTP for sending emails
- Email retrieval supports custom search criteria and limits on the number of emails fetched 
## Configuration
- This tool requires Gmail credentials (email address and app password) for authentication
- Users need to generate an app password for their Gmail account to use this tool

# GmailAPI

The GmailAPI Tool provides functionality to interact with Gmail, allowing users to search for emails, retrieve email details, and send emails. 
## Key Features
- Search for emails using Gmail's advanced search syntax
- Retrieve detailed information about specific emails
- Send emails with plain text or markdown content, including image attachments 
## Main Functions 
**Email Search**
- search_for_emails: Search for email messages using Gmail API's advanced search syntax 

**Email Retrieval**
- get_email_details: Fetch detailed information about a specific email, including converted HTML to plain text 

**Email Sending**
- send_email: Compose and send an email with options for plain text or markdown content, and image attachment 
## Usage Notes
- The tool uses OAuth 2.0 for authentication with Gmail API
- Credentials are automatically refreshed when expired 
## Configuration
- This tool requires OAuth 2.0 credentials for Gmail API access. Configure it with GMAIL_CLIENT_ID and GMAIL_CLIENT_SECRET in the global configuration.

# Google Calendar

The Google Calendar tools enables your Agent to interact with your Google Calendar. Primary functions are to read calendar events, or to create a calendar event. Use Oauth to connect your Calendar to Supercog.

## Main functions
**Reading calendar events**
- get_attendee_status - Get the attendance status for all attendees of a specific event.
- get_calendar_list - Get a list of available calendars.
- get_event_details - Get detailed information about a specific event.
- get_events_by_date_range - Get events within a specific date range.
- list_upcoming_events - List upcoming events from the specified calendar.

**Creating events** 
- create_event - Create a new calendar event.


# Google Docs

The Google Docs Tool provides functionality to interact with Google Drive and Google Docs services. 
## Key Features
- List available Google Drives
- Search for documents in Google Drive
- Download content from Google Docs, Sheets, and Slides 
## Main Functions 
**Drive Management**
- list_drives: List all available Google Drives 

**Document Operations**
- search_for_docs: Search for documents in Google Drive based on a name query
- download_doc: Download the content of a Google Doc, Sheet, or Slide 
## Usage Notes
- Supports downloading various Google document types (Docs, Sheets, Slides) as plain text or CSV
- File identification can be done using document ID, name, or web link 
## Configuration
- This tool requires setting up Google OAuth 2.0 credentials.
- You must provide your own Google OAuth client ID and client secret as environment variables: GDOCS_CLIENT_ID and GDOCS_CLIENT_SECRET.
- The tool uses specific OAuth scopes for accessing Google services, including Documents, Drive, and user information.

# Google News

The Google News Tool provides functionality to retrieve news articles and analyze trending topics using the Google News RSS feed. 
## Key Features
- Fetch top headlines and topic-specific news
- Search news with advanced query options
- Get category-specific and location-based news
- Analyze local and trending topics 
## Main Functions 
**Headlines and Topics**
- get_top_headlines: Retrieve top headlines for a specified language and country
- query_topic: Get news articles related to a specific topic 

**Advanced Search**
- query_news: Search for news articles with advanced filtering options 

**Categorized and Location-based News**
- get_category_news: Retrieve news from specific categories
- get_location_news: Get news articles related to a specific location 

**Topic Analysis**
- get_local_topics: Analyze and extract trending topics for a specific location
- get_trending_topics: Retrieve a list of currently trending topics on Google News 

**Search Assistance**
- explain_search_syntax: Provide an explanation of the advanced search syntax 
## Usage Notes
- No API key is required for basic usage
- The tool utilizes the Google News RSS feed, which may have usage limitations

# Hubspot

The HubSpot CRM Tool provides functionality to interact with HubSpot's CRM system, allowing users to retrieve email engagement statistics, manage companies and contacts, and perform various search and upsert operations. 
## Key Features
- Retrieve email engagement statistics
- Manage companies and contacts
- Search for companies, contacts, deals, and tickets
- Create or update companies, contacts, tickets, and deals 
## Main Functions 
**Email Engagements**
- get_recent_email_engagements: Retrieve recent email-related engagements
- get_email_engagement_stats: Obtain email engagement statistics for a specified period 

**Company Management**
- get_all_companies: Retrieve all companies from the HubSpot account
- search_companies: Search for companies using flexible criteria
- upsert_company: Create a new company or update an existing one 

**Contact Management**
- get_all_contacts: Retrieve all contacts from HubSpot
- search_contacts: Search for contacts using flexible criteria
- upsert_contact: Create a new contact or update an existing one 

**Deal Management**
- search_deals: Search for deals based on provided criteria
- upsert_deal: Create a new deal or update an existing one 

**Ticket Management**
- search_tickets: Search for tickets based on provided criteria
- upsert_ticket: Create a new ticket or update an existing one 
## Usage Notes
- All functions return JSON-formatted strings containing the requested data or operation results
- Some functions allow specifying properties to retrieve or filter criteria for more targeted results 
## Configuration
- This tool requires specifying a HubSpot Private App Access Token in the auth_config.

# Image Generator

The Image Generator Tool provides functionality to generate images from text descriptions using OpenAI's DALL-E model. 
## Key Features
- Generate images based on text descriptions 
## Main Functions 
**Image Generation**
- generate_image: Creates an image from a provided text description and returns the image URL in Markdown syntax 
## Usage Notes
- The generated image is resized to 512x512 pixels before being uploaded to S3
- The tool returns the image URL embedded in Markdown syntax for easy display 
## Configuration
- This tool requires an OpenAI API key to be set in the global configuration as "OPENAI_API_KEY"
- Access to an S3 bucket is necessary for image storage

# JIRA

The JIRA Tool provides functionality to interact with JIRA issues and projects using the JIRA API. 
## Key Features
- Create JIRA tickets in specified projects
- Search for JIRA issues using JQL queries 
## Main Functions 
**JIRA Ticket Creation**
- create_jira_ticket: Creates a new JIRA ticket in the specified project 

**JIRA Issue Search**
- search_jira_issues: Searches for JIRA issues based on a JQL query and returns results as a dataframe preview 
## Usage Notes
- Requires JIRA username, personal access token, and JIRA instance URL
- Supports different issue types (e.g., Task, Bug, Story)
- Search results can be customized by specifying fields and preview result count 
## Configuration
- This tool requires authentication using a JIRA username, personal access token, and JIRA instance URL.

# Mapping

The Mapping Tool provides functionality to move and transform data between multiple systems using CSV files and mapping configurations. 
## Key Features
- Integrate data from a source CSV to a target CSV using custom mappings 
## Main Functions 
**Data Integration**
- integrate: Move data between systems using source CSV, target CSV, and mapping definitions 
## Usage Notes
- The tool expects CSV files for both source and target data
- Mappings are provided as a dictionary defining the relationship between source and target fields
- The source CSV should have column names that match the keys in the mappings dictionary
- The tool currently supports renaming fields but can be extended for more complex transformations 
## Configuration
- This tool does not require any specific API keys or authentication

# Memory Compression

The Memory Compression Tool provides functionality to manage and retrieve compressed memory data stored in a database. 
## Key Features
- Retrieve full data for compressed messages 
## Main Functions 
**Data Retrieval**
- retreive_full_data_for_compressed_message: Fetch the original content of a compressed message using its unique identifier 
## Usage Notes
- This tool interacts with a database to store and retrieve compressed memory data
- Compressed messages are identified by a unique compressed_id 
## Configuration:
- This tool requires specifying a database configuration.

# Pandas

The Pandas Tool provides functionality to manipulate dataframes and convert file formats into dataframes. 
## Key Features
- Read various file formats as dataframes
- Manipulate dataframe columns
- Convert dataframes to text
- Write dataframes to files 
## Main Functions 
**File Operations**
- read_file_as_dataframe: Read a file (CSV, Parquet, Excel) and return its contents as a DataFrame preview
- read_file_as_text: Read a file and return its contents as text
- write_dataframe_to_file: Write a DataFrame to a file in various formats (CSV, Parquet, Excel) 

**DataFrame Manipulation**
- add_column_to_dataframe: Add a new column to an existing DataFrame
- get_dataframe_as_text: Convert a DataFrame to a string representation 
## Usage Notes
- File formats are automatically inferred from file extensions when possible
- Supports CSV, Parquet, and Excel file formats
- DataFrame operations use variable handles to reference dataframes

# Playwright

The Playwright Tool provides functionality to manipulate and test websites using Playwright, a powerful browser automation library. 
## Key Features
- Execute custom Playwright scripts for web automation
- Read and write Playwright scripts from/to files 
## Main Functions 
**Script Execution**
- run_script: Executes a Playwright script, either provided as text or from a file 

**Script Management**
- write_script: Saves a Playwright script to a file in the designated directory
- read_script: Retrieves the content of a saved Playwright script file 
## Usage Notes
- Scripts are managed in a 'playwright' directory within the current working directory
- The tool supports both direct script execution and file-based script management 
## Configuration
- This tool does not require any specific API keys or authentication

# RAG Tool

The RAG Tool provides functionality for Retrieval-Augmented Generation tasks using pgvector for storage and embedding. 
## Key Features
- Add content to the index from various sources including local files, URLs, and dataframe-like content
- Retrieve relevant content from the index based on a query
- Add content from single webpages or entire websites to the index
- List sources stored in the index with metadata 
## Main Functions 
**Adding Content**
- add_to_index: Add content to the index from various sources
- add_single_webpage_to_index: Add content from a single webpage to the index
- add_website_to_index: Add content from a website and its subpages to the index 

**Retrieving Content**
- retrieve_from_index: Search and retrieve content from the index based on a query 

**Listing Sources**
- list_sources: List all unique sources stored in the index with additional metadata 
## Usage Notes
- Supports various file formats including CSV, Excel, JSON, Parquet, text, and PDF
- Automatically infers file format when possible
- Handles text cleaning and chunking for optimal storage and retrieval 
## Configuration:
- This tool requires specifying a database configuration. Configure it with a connection string in the format: `postgresql://user:pass@host/database`.
- An OpenAI API key is required for embedding generation.
- A Firecrawl API key is needed for web scraping capabilities.

# REST API

The REST API Tool provides functionality to make HTTP requests to any REST API endpoint. 
## Key Features
- Support for GET and POST methods
- Handling of JSON data and form data with file uploads
- Basic Authentication and API parameter authentication
- Environment variable resolution in parameters and headers
- Customizable request delay
- Automatic processing of various response content types 
## Main Functions 
**REST API Call**
- call_rest_endpoint: Make a request to a specified REST API endpoint 
## Usage Notes
- Supports JSON data, form data, and file uploads
- Can handle various response types including JSON, images, HTML, plain text, CSV, and XML
- Option to return pandas DataFrame for JSON responses
- Automatic S3 upload and markdown formatting for image responses 
## Configuration
- This tool uses environment variables. Ensure necessary environment variables are set for any secret values referenced in the requests.

# REST API

The REST API Tool V2 provides functionality to interact with various REST API endpoints, supporting different authentication methods and HTTP operations. 
## Key Features
- Flexible authentication configuration
- Support for GET, POST, PUT, PATCH, and DELETE HTTP methods
- Handling of various response types (JSON, image, HTML, plain text, CSV, XML) 
## Main Functions 
**Authentication**
- prepare_auth_config: Set up authentication configuration for API requests
- add_request_header: Add custom headers to the authentication configuration 

**HTTP Operations**
- get_resource: Perform GET requests to retrieve resources
- post_resource: Submit POST requests with JSON or form data
- put_resource: Send PUT requests to update resources
- patch_resource: Execute PATCH requests for partial updates
- delete_resource: Perform DELETE requests to remove resources 

**Debugging**
- debug_request: Retrieve debug information about a specific request object 
## Usage Notes
- Authentication configuration must be prepared before making authenticated requests
- Response handling is automated based on the content type of the API response
- Images are processed and uploaded to S3, returning a markdown-formatted image link 
## Configuration
- This tool uses environment variables for sensitive information. Ensure required environment variables are set before use.

# Reflection

The Reflection Tool provides functionality for an AI agent to reflect on its actions and learn from them. 
## Key Features
- Reflect on previous actions and outputs
- Learn from reflections and errors 
## Main Functions 
**Reflection**
- reflect: Instructs the LLM to reflect on the last run and fix any errors based on the current context 

**Learning**
- learn: Processes the result of a reflection or an error message for potential learning 
## Usage Notes
- The reflect function uses the current context from previous runs and outputs
- The learn function currently adds reflections to the context, with plans for future implementation of a RAG database for more sophisticated learning 
## Configuration
- This tool does not require any specific API keys or authentication

# SMS

The SMS Tool provides functionality to send SMS messages via email to recipients on various mobile carriers. 
## Key Features
- Send SMS messages to phone numbers on supported carriers 
## Main Functions 
**SMS Sending**
- send_sms_via_email: Send an SMS message to a specified phone number through email gateways 
## Usage Notes
- Supports multiple carriers including T-Mobile, AT&T, Verizon, Claro, Sprint, and SprintPCS
- Carrier must be specified when sending a message
- Messages are sent via email-to-SMS gateways provided by carriers 
## Configuration
- This tool requires specifying email credentials for the sender account.

# Salesforce

The SalesforceTool provides functionality to interact with Salesforce, allowing users to read and write records, access metadata, and execute Apex code. 
## Key Features
- Query and search Salesforce objects
- Create, update, and upsert records
- Execute anonymous Apex code
- Describe Salesforce objects and their fields
- Insert and update records from external data sources 
## Main Functions 
**Object Information**
- list_sobjects: List SObjects matching a given string
- list_custom_objects: List all custom SObjects
- describe_sobject: Get metadata description of a Salesforce object 

**Data Retrieval**
- salesforce_search_by_SOQL: Execute SOQL queries
- salesforce_SOSQL_search: Perform SOSL searches
- get_object_by_id: Retrieve object details by ID 

**Data Manipulation**
- create_salesforce_record: Create a new record
- update_salesforce_record: Update an existing record
- insert_list_of_objects: Insert multiple records from a dataframe
- upsert_list_of_objects: Upsert records from a dataframe
- insert_mapped_objects: Insert records from an Excel file using mappings 

**Code Execution**
- salesforce_execute_anonymous: Execute arbitrary Apex code 
## Usage Notes
- The tool uses OAuth for authentication
- Batch operations are supported for inserting and upserting records
- Custom object creation is available through the Metadata API 
## Configuration
- This tool requires OAuth credentials for authentication. Configure it with your Salesforce instance URL and OAuth tokens.

# Sample Data

The Sample Data Tool provides functionality to create and generate sample CSV data for testing purposes. 
## Key Features
- Create CSV files with custom column names and data
- Generate sample CSV files based on specified data types 
## Main Functions 
**CSV Creation**
- create_sample_csv: Creates a CSV file with specified column names and rows of data 

**Sample Data Generation**
- generate_sample_csv: Generates a CSV file with random contents based on a specified data type 
## Usage Notes
- The tool uses OpenAI's API to intelligently generate realistic sample data
- Generated CSV files are saved locally 
## Configuration
- This tool requires an OpenAI API key to be set in the global configuration as OPENAI_API_KEY

# Send Email (built-in)

The Basic Emailer Tool provides functionality to send emails using a built-in email system. 
## Key Features
- Send emails to specified recipients
- Send emails to the current user
- Support for plain text and Markdown formatting 
## Main Functions 
**Email Sending**
- send_email: Send an email to a specified recipient
- send_mail_to_current_user: Send an email to the current user 
## Usage Notes
- The 'to' address can be 'current_user' or a natural email address
- Message body can be formatted as 'text' or 'markdown'
- Markdown is converted to email-friendly HTML with inline CSS 
## Configuration
- This tool requires setting the EMAIL_WHITELIST environment variable to a comma-separated list of allowed recipient email addresses
- The tool uses environment variables for configuration

# Slack

The Slack Tool provides functionality to interact with Slack channels, send messages, and retrieve channel information. 
## Key Features
- Send messages to Slack channels
- List available Slack channels
- Fetch recent messages from a specified channel 
## Main Functions 
**Sending Messages**
- send_slack_message: Send a message to a specified Slack channel 

**Channel Management**
- list_channels: Retrieve a list of available Slack channels, with optional name filtering 

**Message Retrieval**
- fetch_recent_messages: Fetch the most recent messages from a specified Slack channel 
## Usage Notes
- Channel names should be provided without the '#' prefix
- The tool automatically adds a "from Supercog" signature to sent messages 
## Configuration:
- This tool requires Slack Bot Token and Signing Secret for authentication.

# Snowflake

The Snowflake Tool provides functionality to interact with Snowflake databases, execute SQL queries, and manage data using the Snowflake Connector. 
## Key Features
- Execute SQL queries on Snowflake databases
- List available databases in the Snowflake warehouse
- Upload pandas DataFrames to Snowflake tables 
## Main Functions 
**SQL Execution**
- run_snowflake_sql: Execute SQL commands on a specified Snowflake database and schema 

**Database Management**
- list_databases: Retrieve a list of all databases in the Snowflake warehouse 

**Data Upload**
- upload_dataframe_to_snowflake: Upload a pandas DataFrame to a Snowflake table, with options to create or replace the table 
## Usage Notes
- Ensure proper database, schema, and table names are provided when executing queries or uploading data
- When uploading data, you can choose to create a new table or use an existing one 
## Configuration
- This tool requires Snowflake account credentials for authentication, including account name, username, password, and warehouse name.

# Speech to Text

The Speech to Text Tool provides functionality to convert speech to text using OpenAI's Whisper API. 
## Key Features
- Convert speech from audio files to text
- Generate text from microphone input
- Playback audio from files
- Extract audio segments from files 
## Main Functions 
**Speech to Text Conversion**
- generate_text_from_file: Transcribe audio from a file to text
- generate_text_from_microphone: Record audio from microphone and transcribe to text 

**Audio Playback and Extraction**
- local_playback_from_file: Play audio segment from a file locally
- playback_from_file_to_file: Extract audio segment and save to S3
- extract_from_file_to_file: Extract audio segment and save to S3, returning audio URL 
## Usage Notes
- Supports various audio file formats
- Can specify start and end positions for audio processing
- Offers options for language selection and response formatting 
## Configuration:
- This tool requires specifying an OpenAI API key.

# Swagger API Tool

The Swagger Tool provides functionality to retrieve and process Swagger API documentation for constructing network requests. 
## Key Features
- Load and process Swagger API documentation from a given URL
- Find relevant API endpoints based on search queries
- List available API endpoints
- Retrieve detailed request data for specific API endpoints 
## Main Functions 
**Swagger Documentation Loading**
- load_swagger_documentation: Loads and processes Swagger API documentation from a specified URL 

**API Endpoint Search**
- find_swagger_documentation_for_request: Finds the most relevant API endpoint for a given search query 

**API Endpoints Listing**
- list_api_endpoints: Lists all available API endpoints from the loaded Swagger documentation 

**Request Data Retrieval**
- get_api_request_data: Retrieves detailed request data for a specific API endpoint 
## Usage Notes
- Swagger documentation must be loaded before using other functions
- The tool uses OpenAI's GPT model to find relevant endpoints based on search queries 
## Configuration:
- This tool requires specifying an OpenAI API key.

# Tavily Web Search

The Tavily Search Tool provides functionality to search the web using the Tavily Search API. 
## Key Features
- Perform web searches with customizable parameters
- Option to include images in search results 
## Main Functions 
**Web Search**
- tavily_search_tool: Execute a web search query and retrieve results 
## Usage Notes
- The tool allows customization of search parameters such as max results, search depth, and domain inclusion/exclusion
- Search results are returned as a DataFrame preview 
## Configuration
- This tool requires a Tavily API key. Set it as an environment variable named "TAVILY_API_KEY" or configure it in the application settings.

# Text to Speech

The Text to Speech Tool provides functionality to convert text into speech using OpenAI's API and other services. 
## Key Features
- Generate speech audio from text
- Save generated speech to a file
- Pause execution for a specified duration 
## Main Functions 
**Text to Speech Conversion**
- generate_speech_file_from_text: Convert text to speech and save it as an audio file
- bark_generate_speech_from_text: Generate speech using the Replicate API (Bark model) 

**Utility**
- sleep_for: Pause execution for a specified number of seconds 
## Usage Notes
- The tool uses OpenAI's Text-to-Speech API for speech generation
- Generated audio files are saved and can be accessed via a URL 
## Configuration
- This tool requires an OpenAI API key for authentication.
- A Replicate API token is needed for the Bark text-to-speech model.

# Weather

The Weather Tool provides functionality to retrieve current weather data and weather forecasts using the Open-Meteo API. 
## Key Features
- Get current weather conditions for a specified location
- Retrieve hourly or daily weather forecasts 
## Main Functions 
**Current Weather**
- get_current_weather(longitude: str, latitude: str) -> str: Fetches current weather data for a given location, including temperature, wind speed, wind direction, and weather code. 

**Weather Forecast**
- get_forecast_weather(longitude: str, latitude: str, forecast_type: str) -> str: Obtains hourly or daily weather forecast for a specified location. The forecast_type parameter can be set to 'hourly' or 'daily' to determine the return type. 
## Usage Notes
- No API key is required for basic usage
- Longitude and latitude should be provided as strings
- The tool automatically detects and uses the system's timezone for datetime information

# Web Browsing (Scale SERP)

The Web Browsing Tool provides functionality to search the web and retrieve content from web pages using the Scale SERP API. 
## Key Features
- Perform web searches
- Retrieve content from specific web pages 
## Main Functions 
**Web Browsing**
- browse_web_tool: Search the web or fetch content from a specific URL 
## Usage Notes
- The tool can perform web searches or retrieve content from a specific URL
- It supports fallback to ScrapingBee API if Scale SERP fails
- Results are limited to maintain a reasonable token count 
## Configuration
- This tool requires a Scale SERP API key.
- Optionally, a ScrapingBee API key can be configured for fallback functionality.

# YouTube Transcription

The YouTube Transcription Tool provides functionality to transcribe YouTube videos and search through transcriptions using OpenAI's Whisper model and vector similarity search. 
## Key Features
- Transcribe YouTube videos and store them in a vector database
- Search through stored transcriptions using semantic similarity 
## Main Functions 
**Transcription**
- transcribe_youtube_video: Download audio from a YouTube video, transcribe it, and store the transcription in the database 

**Search**
- search_transcriptions: Search through stored transcriptions using semantic similarity 
## Usage Notes
- Requires a PostgreSQL database with pgvector extension
- Uses OpenAI's API for transcription and embedding generation 
## Configuration
- This tool requires specifying a database configuration and an OpenAI API key.

# Zyte Web Scraping

The Zyte Web Scraping Tool provides functionality to scrape web pages using the Zyte.com API. 
## Key Features
- Scrape web pages and retrieve their content
- Option to return content as HTML or plain text 
## Main Functions 
**Web Scraping**
- scrape_web_page: Fetch the browser-rendered content of a web page 
## Usage Notes
- The tool uses Zyte's API to render web pages, which can handle JavaScript and dynamic content 
## Configuration
- This tool requires a Zyte API key. Set the ZYTE_API_KEY environment variable with your API key.

# Zyte Web Screenshots

The Zyte Screenshot Tool provides functionality to capture web page screenshots using the Zyte.com service. 
## Key Features
- Capture screenshots of web pages 
## Main Functions 
**Web Screenshot**
- get_page_screenshot: Returns an image of the browser rendering content of a specified web page 
## Usage Notes
- This tool utilizes Zyte.com's web scraping and data extraction services 
## Configuration:
- This tool requires environment variables to be set for authentication with Zyte.com services.

# nmap

The Nmap Tool provides functionality to perform advanced network scans using the Nmap (Network Mapper) security scanner. 
## Key Features
- Conduct customizable port scans on specified targets
- Perform OS detection and version scanning
- Execute Nmap scripts for vulnerability assessment 
## Main Functions 
**Network Scanning**
- nmap_scan: Perform an advanced network scan on a specified target using Nmap 
## Usage Notes
- This tool allows for flexible configuration of scan parameters, including port range, scan type, and timing options
- Results can be returned in various formats, including structured data, XML, or JSON
- Use caution when scanning networks or systems you do not own or have explicit permission to test

# zap

The ZAP Tool provides functionality to perform security scans on web applications using OWASP ZAP (Zed Attack Proxy). 
## Key Features
- Perform security scans on specified target URLs
- Retrieve high and medium risk security alerts 
## Main Functions 
**Security Scanning**
- zap_scan: Initiates a security scan on a specified target URL, performing both spidering and passive scanning processes 

**Alert Retrieval**
- get_high_risk_alerts: Fetches and returns high-risk security alerts as a JSON-formatted string
- get_medium_risk_alerts: Retrieves and returns medium-risk security alerts as a JSON-formatted string 
## Usage Notes
- Ensure ZAP is running and properly configured before using this tool
- The tool generates a JSON report file with detailed alert information after scanning 
## Configuration:
- This tool requires specifying an API key and ZAP port.
- Configure the API key in the ZAP application under Tools -> Options -> API
- Set the ZAP port to match the local proxy configuration in ZAP under Options -> Network -> Local Proxy