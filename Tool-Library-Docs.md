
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

# Auto Dynamic Tools

Auto Dynamic Tools The Auto Dynamic Tools provides functionality for enabling and managing tools autonomously within the AI agent system. 
## Key Features
- Retrieve available tools and system connections
- Search for appropriate tools based on purpose
- Enable tools for the AI agent
- Universal file reading capabilities 
## Main Functions 
**Tool Management**
- get_tools_and_connections: Returns a list of available tools and system connections
- search_for_tool: Searches for tools related to a specified purpose
- enable_agent_tool: Enables a specified tool for the AI agent 

**File Handling**
- universal_read_file: Reads and extracts content from various file types 
## Usage Notes
- The tool uses OpenAI's API for searching and suggesting appropriate tools
- File reading supports various formats including CSV, PDF, Excel, and plain text 
## Configuration
- This tool requires an OpenAI API key for certain functionalities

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

# CaldavCalendar

The CalDAV Tool provides functionality to interact with CalDAV-compatible calendar servers, including special support for iCloud Calendar integration. 
## Key Features
- List and manage calendars
- Create, update, and delete calendar events
- Search for events within calendars
- Special iCloud calendar features (create, share, set color) 
## Main Functions 
**Calendar Management**
- list_calendars: Retrieve a list of available calendars
- create_icloud_calendar: Create a new calendar in iCloud (iCloud only) 

**Event Management**
- list_events: Fetch events from a specific calendar within a given date range
- create_event: Add a new event to a calendar
- update_event: Modify an existing calendar event
- delete_event: Remove an event from a calendar
- search_events: Find events in a calendar based on a query string 

**iCloud-Specific Features**
- share_icloud_calendar: Share an iCloud calendar with another user
- get_icloud_calendar_sharing: Retrieve sharing information for an iCloud calendar
- set_icloud_calendar_color: Change the color of an iCloud calendar
- get_icloud_free_busy: Obtain free/busy information for an iCloud calendar 
## Usage Notes
- The tool supports both generic CalDAV servers and iCloud calendars
- iCloud-specific functions are only available when using iCloud credentials 
## Configuration
- This tool requires specifying CalDAV server credentials, including the server URL, username, and password.
- For iCloud calendars, an app-specific password must be used instead of the regular Apple ID password.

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

# coda

The Coda Tool provides functionality to interact with Coda documents, tables, and manage permissions using the Coda API. 
## Key Features
- List and retrieve Coda documents
- Manage tables and rows within documents
- Retrieve document contents and analytics 
## Main Functions 
**Document Management**
- list_docs: List available Coda documents
- get_doc_details: Get details about a specific Coda document
- get_doc_contents: Retrieve full contents of a Coda document 

**Table Operations**
- list_tables: List tables in a Coda document
- get_table: Get details about a specific table
- list_rows: List rows in a table with optional filtering
- get_row: Get details about a specific row
- insert_rows: Insert or upsert rows into a table
- update_row: Update a specific row in a table
- delete_row: Delete a specific row from a table 

**Analytics**
- get_doc_analytics: Retrieve analytics data for documents
- get_page_analytics: Get analytics data for pages within a document
- get_doc_analytics_summary: Get summarized analytics data for documents 
## Usage Notes
- This tool interacts with the Coda API v1
- Rate limiting is handled automatically with retries 
## Configuration
- This tool requires a Coda API key for authentication. Generate an API key at https://coda.io/account under 'API Settings'.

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

# CodeIntrospection

The Code Introspection Tool provides functionality to interact with and manipulate source code within the supercog internal codebase. 
## Key Features
- Read source directory contents
- Write to source files 
## Main Functions 
**Source Code Access**
- read_source_directory: Returns the contents of a source directory in supercog in a format optimized for LLM consumption 

**Source Code Modification**
- write_source_file: Allows writing to source files within the supercog codebase 
## Usage Notes
- This tool is designed for internal code introspection and modification within the supercog system
- Exercise caution when modifying source files to maintain system integrity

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

# Discord

The Discord Tool provides functionality to send messages and rich embeds to a Discord channel using webhooks. 
## Key Features
- Send simple messages to a Discord channel
- Send messages with customizable embeds to a Discord channel 
## Main Functions 
**Messaging**
- send_message: Send a message with a basic embed to a Discord channel
- send_message_with_embed: Send a message with a customizable embed to a Discord channel 
## Usage Notes
- Messages are sent with a "From: [agent_name]" title and a "from Supercog" footer
- Embed colors can be customized using hexadecimal color codes 
## Configuration
- This tool requires specifying a Discord webhook URL for authentication.

# Docs from Google Drive

The Google Drive Document Source Tool provides functionality to load documents from Google Drive using the Ragie API. 
## Key Features
- Authorize access to Google Drive documents through OAuth
- Load documents from connected Google Drive accounts 
## Main Functions 
**Authorization**
- get_authorize_url: Initialize the OAuth flow and return the authorization URL for Google Drive access 
## Usage Notes
- This tool requires a connection to be established through Ragie before use
- The tool is designed to work within the context of a larger document indexing system 
## Configuration
- This tool requires a Ragie API key to be set in the global configuration
- OAuth credentials for Google Drive access are managed through the Ragie platform

# Docs from Local Files

Local Folder Document Source The Local Folder Document Source tool provides functionality to retrieve and process documents from a specified local folder. 
## Key Features
- Access and read documents from a local directory 
## Main Functions 
**Document Retrieval**
- get_documents: Yields the content of documents found in the specified local folder 
## Usage Notes
- The tool reads all files in the given folder, regardless of file type
- Ensure the specified folder contains only readable document files 
## Configuration
- This tool requires specifying a local folder path in the authentication configuration

# Docs from Notion

The Notion Doc Source Tool provides functionality to load documents from Notion using the Ragie API. 
## Key Features
- Initialize OAuth flow to connect Notion accounts
- Load documents from connected Notion accounts 
## Main Functions 
**OAuth Initialization**
- get_authorize_url: Initialize Ragie OAuth flow and return the redirect URL for Notion connection 
## Usage Notes
- This tool requires an established connection through Ragie to access Notion documents
- The tool uses OAuth for authentication 
## Configuration:
- This tool requires a Ragie API key to be set in the global configuration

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

# Gmail Connector (IMAP)

The IMAP Tool provides functionality to interact with Gmail accounts using the IMAP protocol. 
## Key Features
- Send emails
- Retrieve and list emails from the inbox
- Filter emails based on various criteria 
## Main Functions 
**Email Operations**
- send_email: Send an email message to a specified recipient
- retrieve_emails: Fetch emails from the inbox based on specified criteria
- retrieve_emails_once: Retrieve new emails, tracking which have been previously processed
- list_emails: List emails in the inbox, optionally filtering by subject words 
## Usage Notes
- This tool uses IMAP to connect to Gmail accounts
- Efficient handling of large mailboxes is implemented
- Email retrieval can be filtered by date, recipient, and subject words 
## Configuration
- This tool requires Gmail account credentials (email address and app password)
- Users need to create an App Password for their Gmail account to use this tool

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

# Image Analysis & Recognition

The Image Analysis Tool provides functionality to analyze images using advanced AI vision models (Claude or GPT-4V). 
## Key Features
- Analyze images using either Claude or GPT-4V models
- Automatic model selection based on image content and cost optimization
- Image preprocessing including resizing and chunking for optimal analysis
- Detailed cost estimation and reporting 
## Main Function 
**Image Analysis**
- analyze_image: Analyze an image using AI vision, with options for model selection, compression settings, and detailed statistics 
## Usage Notes
- Supports both local file paths and image URLs
- Automatically handles image preprocessing for optimal model input
- Provides options for minimal compression or no compression of images
- Can return detailed statistics on processing and costs 
## Configuration
- This tool requires API keys for OpenAI (GPT-4V) and Anthropic (Claude).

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

# Knowledge Index Search and Saving

The Ragie Tool provides functionality to search and manage knowledge indexes using the Ragie API. 
## Key Features
- Search knowledge indexes for relevant content
- Save text to knowledge indexes
- List documents in knowledge indexes 
## Main Functions 
**Knowledge Index Search**
- search_knowledge_index: Search for documents relevant to a query across specified indexes 

**Document Management**
- save_text_to_knowledge_index: Save text content to a specified knowledge index
- list_documents: List documents in a specified index 
## Usage Notes
- The tool uses a personal index by default if no specific index is provided
- Search results are sorted by relevance and can be filtered using a threshold value 
## Configuration:
- This tool requires specifying a Ragie API key.

# LinkedIn Data Tool

The LinkedIn Data Tool provides functionality to retrieve LinkedIn profile information, company data, and perform people searches using the RapidAPI LinkedIn Data API. 
## Key Features
- Retrieve LinkedIn profile information
- Get company data from LinkedIn
- Search for LinkedIn profiles based on various criteria 
## Main Functions 
**Profile Information**
- get_linkedin_profile_info: Fetch LinkedIn profile data for a given profile URL 

**Company Information**
- get_company_linkedin_info: Retrieve LinkedIn company information by username or domain 

**People Search**
- linkedin_people_search: Search for LinkedIn profiles based on name, location, job title, and company 
## Usage Notes
- All functions return data in a DataFrame format for consistent output 
## Configuration
- This tool requires a RapidAPI key for authentication. Set the RAPIDAPI_KEY environment variable or configure it through the config module.

# list_manager

The List Manager Tool provides functionality to create, manage, and manipulate lists with multiple columns using DuckDB as a backend. 
## Key Features
- Create and manage lists with custom columns
- Add, update, search, and remove items from lists
- Merge lists and perform bulk operations
- Import and export list data 
## Main Functions 
**List Management**
- create_list: Create a new list with specified columns and an optional primary key
- add_items: Add multiple items to an existing list
- search_list: Search for items in a list using SQL WHERE clauses
- update_items: Update items in a list matching specified conditions
- remove_items: Remove items from a list based on a WHERE clause
- add_column: Add a new column to an existing list 

**List Operations**
- merge_lists: Merge items from a source list into a target list
- export_list: Export a list to a file in CSV, JSON, or Excel format
- import_list: Import items from a file into a new or existing list 

**List Information**
- get_list_summary: Get summary statistics about a list
- get_list_schema: Retrieve schema information for a list
- list_all_lists: Get information about all lists in the database 

**List Deletion**
- delete_list: Delete a list and its metadata completely from the database 
## Usage Notes
- The tool uses DuckDB as a backend for storing list data
- System columns (system_id, created_at, modified_at, is_completed, is_archived, notes) are automatically added to each list 
## Configuration:
- This tool requires specifying a database configuration.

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

# MeetingBot

The Meeting Tool provides functionality to join, record, and retrieve transcripts from Google Meet meetings using the Transkriptor API. 
## Key Features
- Join and record Google Meet meetings
- Retrieve transcripts from recorded meetings
- List recent meetings
- Get meeting information 
## Main Functions 
**Meeting Management**
- join_and_record_meeting: Joins and records a Google Meet meeting
- retrieve_meeting: Retrieves the transcription result of a recorded meeting
- list_recent_meetings: Lists recent meetings
- get_meeting_info: Gets information about a specific meeting 
## Usage Notes
- Meetings can be joined using either a meeting code or a full meeting link
- Transcripts are available after the meeting has been processed 
## Configuration
- This tool requires a Transkriptor API key.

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

# Native Interpreter

Native Interpreter Tool The Native Interpreter Tool provides functionality to execute Python code and system commands in a sandboxed environment. 
## Key Features
- Execute Python code in a sandboxed interpreter
- Run system commands within the container
- Set environment variables in the sandbox 
## Main Functions 
**Python Code Execution**
- execute_python_code: Execute the given Python code in a sandboxed interpreter 

**System Command Execution**
- execute_system_commands: Execute system commands on the underlying Linux system inside the container 

**Environment Variable Management**
- set_env_var: Set an environment variable in the sandbox 
## Usage Notes
- The tool provides a sandboxed environment for code execution, enhancing security
- System commands are executed within the container, not on the host system
- Environment variables set using this tool are confined to the sandbox 
## Configuration
- This tool does not require any specific API keys or authentication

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

# PDF Tool

The PDF Tool provides functionality to interact with PDF files, including reading content, saving PDFs, and converting PDFs to images. 
## Key Features
- Read content from PDF files
- Save content as PDF files
- Convert PDF files to images 
## Main Functions 
**PDF Reading**
- read_pdf: Extracts text content from a PDF file stored in S3 

**PDF Creation**
- save_pdf_file: Converts markdown or text content to a PDF file and saves it to S3 

**PDF to Image Conversion**
- convert_pdf_to_images: Converts each page of a PDF file to an image and uploads them to S3 

## Usage Notes
- PDF files are stored and retrieved from S3
- Markdown content can be converted to PDF format
- PDF pages can be converted to individual image files 
## Configuration
- This tool requires specifying a database configuration.
- OpenAI API key is required for certain operations.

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

# REST API (Authorized)

The Authorized REST API Tool provides functionality to make authenticated HTTP requests to REST API endpoints. 
## Key Features
- Support for various authentication methods including Bearer token, Basic auth, and custom headers
- Ability to perform GET, POST, PUT, PATCH, and DELETE requests 
## Main Functions 
**HTTP Requests**
- get_resource: Perform a GET request to the specified URL
- post_resource: Send a POST request with JSON or form data to the specified URL
- put_resource: Execute a PUT request with JSON data to the specified URL
- patch_resource: Perform a PATCH request with JSON data to the specified URL
- delete_resource: Send a DELETE request to the specified URL 

**Utility Functions**
- add_request_header: Add a custom header to the request
- debug_request: Utility function for debugging request details 
## Usage Notes
- Authentication is configured via a Connection object
- Supports Bearer token, Basic auth, custom request arguments, and custom headers for authentication 
## Configuration
- This tool requires specifying authentication credentials in the Connection configuration.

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

# Salesforce Developer

The Salesforce Developer Tool provides advanced functionality for interacting with Salesforce, particularly for development and administrative tasks. 
## Key Features
- Execute anonymous Apex code
- Create and manage custom objects
- Retrieve and analyze Apex logs
- Query and manipulate Salesforce metadata 
## Main Functions 
**Apex Code Execution**
- salesforce_execute_anonymous: Execute arbitrary Apex code in Salesforce 

**Custom Object Management**
- metadata_api_create_custom_object: Define and create a new custom object in Salesforce
- delete_custom_object: Remove a custom object from Salesforce (requires confirmation) 

**Apex Logs**
- query_log_id_list_from_apex: Retrieve the most recent set of Apex execution runs
- get_latest_apex_logs: Fetch Apex logs for recent executions 

**Apex Class Management**
- list_apex_classes: Retrieve a list of Apex classes, optionally filtered by name prefix
- get_apex_class: Obtain the source code of a specific Apex class 

**Salesforce API Interaction**
- call_sf_rest_api: Make GET requests to any Salesforce REST API endpoint 

**Metadata Description**
- describe_sobject: Describe the metadata of a Salesforce object (inherited from parent class) 

## Usage Notes
- Some functions require careful handling, such as delete_custom_object which needs a confirmation challenge
- The tool provides both synchronous and asynchronous methods for various operations 
## Configuration
- This tool requires Salesforce authentication. It uses OAuth for authentication, and users need to provide a custom Salesforce hostname.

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

# ServiceNow Custom

The ServiceNow Custom Tool provides functionality to interact with ServiceNow instances using custom REST API calls. 
## Key Features
- Initialize and manage ServiceNow sessions
- Perform CRUD operations on ServiceNow records
- Query ServiceNow tables
- Manage attachments
- Create and manage incidents
- Retrieve user information
- Execute server-side scripts 
## Main Functions 
**Session Management**
- initialize_servicenow: Initialize a ServiceNow session using stored credentials 

**Record Operations**
- get_record: Retrieve a single record from a ServiceNow table
- create_record: Create a new record in a ServiceNow table
- update_record: Update an existing record in a ServiceNow table
- delete_record: Delete a record from a ServiceNow table
- query_records: Query records from a ServiceNow table using a query string 

**Attachment Management**
- get_attachment: Retrieve an attachment from ServiceNow
- add_attachment: Add an attachment to a ServiceNow record
- delete_attachment: Delete an attachment from ServiceNow 

**Table Schema**
- get_table_schema: Retrieve the schema of a ServiceNow table 

**Incident Management**
- create_incident: Create a new incident in ServiceNow
- update_incident: Update an existing incident in ServiceNow
- resolve_incident: Resolve an incident in ServiceNow 

**User Information**
- get_user_info: Retrieve information about a specific user in ServiceNow
- get_current_user: Retrieve information about the currently logged-in user 

**Script Execution**
- execute_script: Execute a server-side script in ServiceNow 

## Usage Notes
- Initialize the ServiceNow session before using other functions
- Ensure proper error handling when making API calls 
## Configuration
- This tool requires specifying ServiceNow credentials, including the instance URL, username, and password.

# Single Webpage

The SinglePageDocSource tool provides functionality to load and index content from a single webpage using Firecrawl for parsing. 
## Key Features
- Parse and index content from a single webpage
- Store parsed content in a personal index 
## Main Functions 
**Document Retrieval**
- get_documents: Yields parsed content from a single webpage 
## Usage Notes
- The tool uses Firecrawl to parse webpage content
- Parsed content is stored in a personal index using Ragie 
## Configuration
- This tool requires a Firecrawl API key and a Ragie API key to be set in the global configuration.
- A webpage URL must be provided either through the tool's credentials or as a parameter to the get_documents function.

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

# Web Search

The Slack Web Browser Tool provides functionality to search the internet and retrieve information about people, including LinkedIn profiles. 
## Key Features
- Web search for general information
- People search with detailed profile information 
## Main Functions 
**Web Search**
- web_search_tool: Perform a general web search for information 

**People Search**
- people_web_search_tool: Search for information about a person using various parameters
- linkedin_people_search: Search for LinkedIn profiles (provided by LinkedinDataTool) 
## Usage Notes
- The tool combines functionality from TavilySearchTool and LinkedinDataTool
- People search can use name, email, company, or location as search parameters 
## Configuration:
- This tool requires API keys for Tavily and LinkedIn services.

# Web Search and Page Browser

The TavilySearchTool provides functionality to perform web searches and retrieve search results using the Tavily search engine. 
## Key Features
- Perform web searches with customizable parameters
- Retrieve search results including web pages and optionally images 
## Main Functions 
**Web Search**
- web_search_tool: Execute a web search query and return results 
## Usage Notes
- The tool uses the Tavily API to perform searches
- Search results are returned as a DataFrame preview
- Image results can be optionally included in the search 
## Configuration
- This tool requires a Tavily API key. Set it as an environment variable named TAVILY_API_KEY or configure it in the application settings.

# Website Documents

The Website Document Source tool provides functionality to crawl, parse, and index content from websites using Firecrawl and Ragie services. 
## Key Features
- Crawl and parse website content
- Index parsed content into a personal Ragie index 
## Main Functions 
**Document Retrieval**
- get_documents: Crawls a specified website, parses its content, and yields the parsed documents 
## Usage Notes
- The tool uses Firecrawl for website crawling and parsing
- Parsed content is indexed into a Ragie personal index
- Rate limiting is implemented to prevent API overload 
## Configuration
- This tool requires a Firecrawl API key and a Ragie API key to be set in the global configuration.

# YouTube Search

The YouTube Search Tool provides functionality to search for YouTube videos, playlists, or channels using the YouTube Data API v3. 
## Key Features
- Search for YouTube videos, playlists, or channels
- Retrieve detailed information about search results 
## Main Functions 
**YouTube Search**
- youtube_search_tool: Perform a search query on YouTube and return results 
## Usage Notes
- Results include title, description, publish date, channel title, thumbnail URL, and video/playlist/channel URL
- Maximum of 50 results can be returned per query (YouTube API limit) 
## Configuration
- This tool requires a YouTube Data API v3 key. Set the API key as an environment variable named "YOUTUBE_API_KEY" or in the global configuration.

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

# Zapier

The Zapier Tool provides functionality to interact with Zapier and connected systems using the Zapier API. 
## Key Features
- List available Zaps for the authenticated user
- Execute specific Zaps with custom input data
- Retrieve data from connected systems using Zap actions
- Write data to connected systems using Zap actions 
## Main Functions 
**Zap Management**
- list_zaps: Retrieve a list of all available Zaps for the authenticated user 

**Zap Execution**
- execute_zap: Execute a specific Zap with provided input data 

**Data Operations**
- retrieve_data: Fetch data from a connected system using a specific Zap action
- write_data: Send data to a connected system using a specific Zap action 
## Usage Notes
- All functions return JSON strings containing the results or error details
- Error handling is implemented for API connection issues and response processing 
## Configuration
- This tool requires specifying a Zapier API key. Configure it in the auth_config with the key "ZAPIER_API_KEY".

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









