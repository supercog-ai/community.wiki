
# Admin Tool

The AdminTool provides functionality for managing agent schedules and retrieving system information. 
## Key Features
- Retrieve statistics about running jobs and active triggers
- Cancel running jobs and triggers
- Get system information
- Fetch current running Agent jobs 
## Main Functions 
**Job and Trigger Management**
- get_running_job_stats: Retrieve statistics about running jobs
- get_active_triggers: Get information about active triggers
- cancel_job: Cancel a specific running job
- cancel_trigger: Cancel a trigger for a given agent 

**System Information**
- wakeup: Return context information about the system environment 

**Current Jobs**
- get_current_jobs: Retrieve a list of currently running Agent jobs 
## Usage Notes
- The tool interacts with a trigger service to manage jobs and triggers
- System information includes details like date, time, operating system, and Python version 
## Configuration:
- This tool requires specifying a tenant ID for API calls.

# Agent Tool

The Agent Tool provides functionality to invoke other agents from within the current agent's execution context. 
## Key Features
- Call other agents dynamically from within an agent's execution 
## Main Functions 
**Invoke Agent**
- invoke_[agent_name]_agent: Call a specified agent and return its results 
## Usage Notes
- The tool dynamically creates a function named after the target agent
- The function name is sanitized to ensure it's a valid Python identifier
- The created function takes a prompt as input and returns the target agent's response 
## Configuration
- This tool requires specifying a target agent ID and name when initializing The tool uses an asynchronous execution model and integrates with Langchain's callback system for proper event association.

# Basic Data

The Basic Data Tool provides functionality to work with data objects, particularly dataframes and previews, within the AI agent environment. 
## Key Features
- Load and preview contents of data objects 
## Main Functions 
**Data Preview**
- load_full_preview_content: Returns the full contents (max 1000 rows) for a given data object 
## Usage Notes
- For dataframes, the function returns data in CSV format
- For other data types, it returns a string representation of the data
- The maximum number of rows returned is limited to 1000 to prevent oversized responses 
## Error Handling
- If no dataframe is found with the given name, an error message is returned

# Code Interpreter Tool

The Code Interpreter Tool provides functionality to execute code in a sandboxed environment and manage environment variables using the E2B Code Interpreter. 
## Key Features
- Execute arbitrary code in a secure sandbox
- Set environment variables for the sandbox environment 
## Main Functions 
**Code Execution**
- execute_code: Run provided code in a sandboxed interpreter and return the execution results 

**Environment Variable Management**
- set_env_var: Set an environment variable in the sandbox 
## Usage Notes
- The sandbox environment is created on-demand and persists for a short duration
- Environment variables set using set_env_var will be applied to newly created sandbox instances 
## Configuration
- This tool requires an E2B API key for authentication. Obtain your API key from https://e2b.dev/docs/getting-started/api-key

# Code Introspection Tool

The Code Introspection Tool provides functionality to access and manipulate internal code within the supercog system. 
## Key Features
- Read source directory contents
- Write to source files 
## Main Functions 
**Source Code Access**
- read_source_directory: Returns the contents of a source directory in supercog in a format optimized for LLM consumption 

**Source Code Modification**
- write_source_file: Allows writing to source files within the supercog system 
## Usage Notes
- This tool is intended for internal code introspection and modification within the supercog environment
- Use caution when modifying source files to avoid unintended system changes

# Csv Tool

The CSV Tool provides functionality to read and write CSV files. 
## Key Features
- Read data from CSV files
- Write data to CSV files 
## Main Functions 
**CSV File Operations**
- access_csv_file: Read from or write to a CSV file 
## Usage Notes
- The tool operates on local CSV files
- For reading, the function returns the file content as a list of rows
- For writing, provide the data as a list of rows 

# Database Tool

The Database Tool provides functionality to interact with various types of databases and execute SQL queries. 
## Key Features
- Run SQL queries against the configured database
- Retrieve database type information 
## Main Functions 
**Database Query**
- run_database_query: Executes a SQL query on the connected database and returns a preview of the results as a DataFrame 

**Database Information**
- get_database_type: Returns the type and SQL dialect of the connected database 
## Usage Notes
- The tool supports various database types including PostgreSQL, MySQL, SQLite, and MS SQL Server
- Query results are returned as a preview of a DataFrame 
## Configuration
- This tool requires specifying a database configuration. Configure it with a connection string in the format: `postgresql://user:pass@host/database`.

# Duckdb

The DuckDB Tool provides functionality to work with tabular data using DuckDB, a high-performance analytical database system. 
## Key Features
- Read and write data from various file formats
- Manipulate and query dataframes using SQL
- Store and retrieve data from DuckDB tables 
## Main Functions 
**Data Loading and Saving**
- read_file_as_dataframe: Read data from CSV, Parquet, JSON, or Excel files
- write_dataframe_to_file: Write dataframe to CSV, Parquet, or Excel files
- save_duckdb_table: Store dataframe as a DuckDB table
- load_duckdb_table: Load DuckDB table as a dataframe 

**Data Manipulation**
- add_column_to_dataframe: Add a new column to an existing dataframe
- convert_text_to_dataframe: Convert text data to a dataframe
- query_dataframe: Execute SQL queries on dataframes 

**DuckDB Operations**
- alter_duckdb_table: Modify DuckDB table structure
- query_duckdb_tables: Execute SQL queries on DuckDB tables
- list_duckdb_tables: List all tables in the DuckDB database
- delete_duckdb_table: Remove a table from the DuckDB database 
## Usage Notes
- SQL queries should use double quotes for column references
- Some functions support asynchronous operations 
## Configuration
- This tool requires specifying a database file configuration.

# Dynamic Agent Tool

The Dynamic Agent Tool provides functionality for an AI agent to dynamically manage its capabilities and memory. 
## Key Features
- Save important facts to long-term memory
- Retrieve available system tools
- Search for relevant tools based on purpose
- Enable new tools for the agent to use 
## Main Functions 
**Memory Management**
- save_memory: Adds a new fact to the agent's long-term memory 

**Tool Management**
- get_available_system_tools: Returns a list of tools that can be enabled for the agent
- search_for_tool: Searches for tools related to a specific purpose
- enable_agent_tool: Enables a specified tool for the agent to use 
## Usage Notes
- The save_memory function should only be called for important facts
- The enable_agent_tool function requires confirmation from the user before using the newly enabled tool

# Dynamic Tool Builder

The Dynamic Tool Builder provides functionality to dynamically create and manage tools for AI agents. 
## Key Features
- Create new tools dynamically
- View details of created tools 
## Main Functions 
**Tool Creation**
- create_dynamic_tool: Dynamically creates and registers a new tool with specified attributes and methods 

**Tool Inspection**
- view_created_tool: Retrieves and displays the source code and documentation for a specified tool 
## Usage Notes
- The Dynamic Tool Builder allows for runtime creation and modification of tools
- Created tools are registered in the global TOOL_REGISTRY 
## Configuration:
- This tool requires an OpenAI API key for certain operations. Set the API key in the credentials or global configuration.

# Email Tool

The Basic Emailer Tool provides functionality to send emails using a built-in email system. 
## Key Features
- Send emails to specified recipients or the current user
- Support for both plain text and Markdown formatted email content 
## Main Functions 
**Send Email**
- send_email: Send an email message to a specified address
- send_mail_to_current_user: Send an email message to the current user's address 
## Usage Notes
- Email content can be provided in plain text or Markdown format
- When sending to addresses other than the current user, recipients must be on the EMAIL_WHITELIST 
## Configuration
- This tool requires setting the EMAIL_WHITELIST environment variable to a comma-separated list of allowed recipient email addresses

# Emotion Logic

The Emotion Logic Tool provides functionality to analyze sentiment in speech files using the Emotion Logic API. 
## Key Features
- Analyze sentiment in audio files containing speech 
## Main Functions 
**Speech Sentiment Analysis**
- analyze_file: Analyze sentiment in a speech file using the Emotion Logic API 
## Usage Notes
- The tool performs speech-to-text conversion and sentiment analysis on the provided audio file
- Results are returned in JSON format 
## Configuration
- This tool requires API key authentication. Configure it with an API key and API key password for the Emotion Logic service.

# Excel Tool

The Excel Tool provides functionality to read, write, and manipulate Excel files. 
## Key Features
- Read data from Excel files
- Create Excel files from CSV data
- Insert and delete rows and columns
- Manage worksheets 
## Main Functions 
**File Reading**
- read_excel_file: Read data from a specified Excel file and sheet 

**File Creation**
- create_excel_from_csv: Create a new Excel file from CSV data 

**Data Manipulation**
- insert_rows: Insert new rows into an Excel sheet
- insert_cols: Insert new columns into an Excel sheet
- delete_rows: Delete rows from an Excel sheet 

**Worksheet Management**
- sheetnames: Get a list of worksheet names in an Excel file
- create_sheet: Create a new worksheet in an Excel file 
## Usage Notes
- Functions operate on existing Excel files or create new ones
- Worksheet names and indices (starting from 1) can be used to specify sheets
- Row and column operations allow specifying start indices and amounts 
## Configuration:
- This tool does not require API keys or special authentication.

# File Download Tool

The File Download Tool provides functionality to download files and content from the web. 
## Key Features
- Download files from URLs and save them locally
- Retrieve file contents directly from URLs
- Convert HTML content to plain text 
## Main Functions 
**File Download**
- download_url_as_file: Downloads a file from a given URL and saves it locally 

**Content Retrieval**
- download_file_content: Downloads content from a URL and returns it as text, with HTML conversion if necessary 
## Usage Notes
- The tool automatically handles HTML content conversion to plain text
- File names are derived from the URL if not specified
- Content retrieval has a default limit of 4000 characters

# Ftp Tool

The FTP Tool provides functionality to interact with FTP servers, allowing file and directory operations. 
## Key Features
- Connect to and disconnect from FTP servers
- Upload and download files
- Manage directories and files on the server 
## Main Functions 
**Connection Management**
- connect: Establish a connection to an FTP server
- disconnect: Terminate the connection to the FTP server 

**File Operations**
- get_ftp_file: Download a file from the FTP server
- put_ftp_file: Upload a file to the FTP server
- delete_file: Remove a file from the FTP server
- rename_file: Rename a file on the FTP server
- change_permissions: Modify file permissions on the server 

**Directory Operations**
- ls: List files and directories in a specified directory
- mkdir: Create a new directory on the FTP server
- rmdir: Remove a directory from the FTP server 
## Usage Notes
- Most operations require an active connection to the FTP server
- File paths are relative to the current working directory on the server

# Gdocs Tool

The Google Docs Tool provides functionality to interact with Google Drive, Docs, Sheets, and Slides. 
## Key Features
- List available Google Drives
- Search for documents in Google Drive
- Download content from Google Docs, Sheets, and Slides 
## Main Functions 
**Drive Management**
- list_drives: List the available Google Drives 

**Document Search**
- search_for_docs: Search for documents in Google Drive based on a name query 

**Document Retrieval**
- download_doc: Download the content of a Google Doc, Sheet, or Slide identified by ID, name, or link 
## Usage Notes
- Supports various Google document types including plain text, Docs, Sheets, and Slides
- Sheets are downloaded as CSV and returned as a dataframe preview 
## Configuration
- This tool requires setting up OAuth 2.0 credentials for Google API access.
- Environment variables GDOCS_CLIENT_ID and GDOCS_CLIENT_SECRET must be set with your Google OAuth client ID and secret.

# Generate Image

The Image Generator Tool provides functionality to generate images from text descriptions using OpenAI's DALL-E model. 
## Key Features
- Generate images based on text descriptions 
## Main Functions 
**Image Generation**
- generate_image: Creates an image from a given text description and returns the image URL in Markdown syntax 
## Usage Notes
- The generated image is resized to 512x512 pixels
- The image is uploaded to S3 and a public URL is returned 
## Configuration
- This tool requires an OpenAI API key to be set in the global configuration as "OPENAI_API_KEY"

# Git Tool

The GitHub Tool provides functionality to interact with GitHub repositories and perform various Git operations. 
## Key Features
- Search GitHub repositories
- Create and manage issues
- Create and manage pull requests
- Retrieve repository contents
- Manage repositories (create, delete)
- Get user information 
## Main Functions 
**Repository Management**
- search_repositories: Search for GitHub repositories based on various criteria
- create_repository: Create a new GitHub repository
- delete_repository: Delete an existing GitHub repository
- get_repository_contents: Retrieve contents of a repository 

**Issue Management**
- create_github_issue: Create a new issue in a GitHub repository
- get_github_issues: Retrieve a list of issues for a repository
- add_comment_to_issue: Add a comment to an existing issue 

**Pull Request Management**
- create_pull_request: Create a new pull request
- get_pull_requests: Retrieve a list of pull requests for a repository
- list_repository_pull_requests: List pull requests for a specific repository with sorting options 

**User Information**
- get_user_info: Retrieve information about a GitHub user
- list_user_repositories: List repositories for a specific user 
## Usage Notes
- All functions interact with the GitHub API and require proper authentication 
## Configuration
- This tool requires a GitHub Personal Access Token for authentication. Set the token in the 'git_api_key' field of the auth_config.

# Gmail Tool

The Gmail API Tool provides functionality to interact with Gmail using the Google API. 
## Key Features
- Search for emails in a Gmail account
- Retrieve detailed content of specific emails
- Send emails, including support for HTML and plain text content 
## Main Functions 
**Email Search**
- search_for_emails: Search for email messages using Gmail API advanced search syntax 

**Email Retrieval**
- get_email_details: Fetch the details of a specific email message, including conversion of HTML content to plain text 

**Email Sending**
- send_email: Send an email message with options for plain text or markdown content, and the ability to include an image 
## Usage Notes
- The tool uses OAuth 2.0 for authentication with Gmail
- Supports both plain text and markdown formatting for email body
- Can include images in sent emails via URL 
## Configuration
- This tool requires OAuth 2.0 credentials for authentication. Configure it with GMAIL_CLIENT_ID and GMAIL_CLIENT_SECRET in the global configuration.

# Google News Tool

The Google News Tool provides functionality to retrieve news articles and analyze trending topics using the Google News RSS feed. 
## Key Features
- Fetch top headlines and topic-specific news
- Perform advanced news searches with various filtering options
- Analyze local and trending topics 
## Main Functions 
**Top Headlines and Topic News**
- get_top_headlines: Retrieve top headlines for a specified language and country
- query_topic: Get news articles related to a specific topic
- get_category_news: Fetch news from predefined categories (e.g., WORLD, BUSINESS, TECHNOLOGY) 

**Advanced News Search**
- query_news: Perform a detailed news search with multiple filtering options 

**Location-Based News**
- get_location_news: Retrieve news articles related to a specific location
- get_local_topics: Analyze and extract trending topics for a specific location 

**Trending Topics**
- get_trending_topics: Retrieve a list of currently trending topics on Google News 

**Search Syntax**
- explain_search_syntax: Provide an explanation of the advanced search syntax for Google News RSS 
## Usage Notes
- No API key is required for basic usage
- The tool leverages the Google News RSS feed for retrieving news data

# Hubspotcrmtool

The Hubspot CRM Tool provides functionality to interact with HubSpot's CRM system, allowing users to retrieve email engagement statistics, perform operations on companies and contacts, and manage deals and tickets. 
## Key Features
- Retrieve email engagement statistics
- Search and manage companies, contacts, deals, and tickets
- Perform upsert operations on CRM objects 
## Main Functions 
**Email Engagements**
- get_recent_email_engagements: Fetch recent email-related engagements
- get_email_engagement_stats: Retrieve email engagement statistics for a specified period 

**Companies**
- get_all_companies: Retrieve all companies from the HubSpot account
- search_companies: Search for companies using flexible criteria 

**Contacts**
- get_all_contacts: Retrieve all contacts from HubSpot
- search_contacts: Search for contacts using flexible criteria 

**Deals and Tickets**
- search_deals: Search for deals based on provided criteria
- search_tickets: Search for tickets based on provided criteria 

**Upsert Operations**
- upsert_company: Create a new company or update an existing one
- upsert_contact: Create a new contact or update an existing one
- upsert_ticket: Create a new ticket or update an existing one
- upsert_deal: Create a new deal or update an existing one 
## Usage Notes
- All functions return JSON-formatted strings containing the requested data or operation results
- Search functions allow for flexible criteria and property specifications 
## Configuration
- This tool requires authentication using a HubSpot Private App Access Token.

# Image Analysis

The Image Analysis Tool provides functionality to analyze images using OpenAI's GPT-4 vision model. 
## Key Features
- Analyze images using advanced AI vision capabilities
- Support for both local image files and remote image URLs 
## Main Functions 
**Image Analysis**
- analyze_image: Uses LLM to analyze a given image based on a user query 
## Usage Notes
- The tool can process images from local files or remote URLs
- For local files, the tool automatically determines the MIME type and encodes the image data
- The analysis result includes a markdown-formatted image display and the AI's response to the query 
## Configuration
- This tool requires an OpenAI API key to be set in the global configuration as "OPENAI_API_KEY"

# Imap Tool

The IMAP Tool provides functionality to send and retrieve Gmail messages using IMAP/SMTP protocols. 
## Key Features
- Send emails via Gmail
- Retrieve emails from Gmail inbox 
## Main Functions 
**Email Sending**
- send_email: Send an email message with specified recipient, subject, and body 

**Email Retrieval**
- retrieve_emails: Fetch emails from the Gmail inbox based on search criteria and limit 
## Usage Notes
- This tool interacts with Gmail using IMAP for retrieval and SMTP for sending
- Email retrieval supports search criteria and limits the number of emails returned
- Long email bodies are truncated to 500 characters in the retrieval results 
## Configuration
- This tool requires Gmail credentials (email address and app password) for authentication.
- Users need to create an app password for their Gmail account to use this tool.

# Jira Tool

The JIRA Tool provides functionality to interact with JIRA, allowing users to create tickets and search for issues. 
## Key Features
- Create JIRA tickets in specified projects
- Search for JIRA issues using JQL queries 
## Main Functions 
**JIRA Ticket Creation**
- create_jira_ticket: Creates a new JIRA ticket in the specified project 

**JIRA Issue Search**
- search_jira_issues: Searches for JIRA issues based on a JQL query and returns results as a dataframe preview 
## Usage Notes
- The tool interacts with JIRA using the provided credentials
- Search results are returned as a preview with a configurable number of rows 
## Configuration
- This tool requires authentication using a JIRA username, personal access token, and JIRA URL.

# Mapping Tool

The Mapping Tool provides functionality to move and transform data between multiple systems using CSV files and mapping definitions. 
## Key Features
- Integrate data from a source CSV to a target CSV using custom mappings 
## Main Functions 
**Data Integration**
- integrate: Move data between systems using source CSV, target CSV, and mapping definitions 
## Usage Notes
- The source CSV file must exist in the specified path
- Mappings are provided as a dictionary defining the relationship between source and target columns
- The tool assumes that the input CSV file has column names matching the keys in the mappings dictionary This tool does not require API keys or authentication.

# Matplotlibcharttool

The Matplotlib Chart Tool provides functionality to create various types of charts using the Matplotlib library. 
## Key Features
- Create scatter plots, bar charts, line charts, pie charts, histograms, and DataFrame-based charts
- Highly configurable chart options including colors, styles, labels, and more
- Automatic chart rendering and uploading to S3 for easy sharing 
## Main Functions 
**Scatter Plot**
- create_scatter_plot: Generate a customizable scatter plot with options for marker color, size, and style 

**Bar Chart**
- create_bar_chart: Create a vertical or horizontal bar chart with customizable colors, widths, and error bars 

**Line Chart**
- create_line_chart: Produce a line chart with support for multiple lines, custom styles, and markers 

**Pie Chart**
- create_pie_chart: Generate a pie chart with options for colors, exploded sectors, and value display 

**Histogram**
- create_histogram: Create a histogram with adjustable bins, colors, and cumulative options 

**DataFrame Chart**
- create_dataframe_chart: Generate charts (bar, line, or area) directly from pandas DataFrames 
## Usage Notes
- All chart creation functions return a dictionary containing a markdown-formatted image link
- Charts are automatically saved as PNG files and uploaded to S3 for easy sharing and embedding

# Memory Compression Tool

The Memory Compression Tool provides functionality to retrieve compressed memory data from a database storage. 
## Key Features
- Retrieve full data for compressed messages 
## Main Functions 
**Data Retrieval**
- retreive_full_data_for_compressed_message: Fetch the original content of a compressed message using its unique identifier 
## Usage Notes
- This tool interacts with a database to retrieve compressed message data
- Ensure the database is properly configured and accessible 
## Configuration
- This tool requires specifying a database configuration.

# Native Interpreter

The Native Interpreter Tool provides functionality to execute Python code and system commands in a sandboxed environment, allowing an AI agent to interact with a Python interpreter and the underlying system. 
## Key Features
- Execute Python code in a sandboxed interpreter
- Run system commands within the container
- Set environment variables in the sandbox 
## Main Functions 
**Python Code Execution**
- execute_python_code: Run Python code in a sandboxed interpreter and return the output 

**System Command Execution**
- execute_system_commands: Execute system commands on the underlying Linux system inside the container 

**Environment Variable Management**
- set_env_var: Set an environment variable in the sandbox 
## Usage Notes
- The tool provides a sandboxed environment for code execution, enhancing security
- System commands are executed within the container, limiting access to the host system
- Environment variables set using this tool are local to the sandbox

# Nmap Tool

The Nmap Tool provides functionality to perform advanced network scans using the Nmap (Network Mapper) security scanner. 
## Key Features
- Conduct comprehensive port scans on specified targets
- Customize scan parameters including port range, scan type, and timing
- Option for OS detection and version scanning
- Support for running Nmap scripts
- Flexible output formats including structured data, XML, and JSON 
## Main Functions 
**Network Scanning**
- nmap_scan: Perform an advanced network scan on a specified target using Nmap 
## Usage Notes
- The tool allows for fine-tuning of scan parameters to balance between scan thoroughness and network impact
- Output can be tailored to suit different analysis needs (structured data, XML, or JSON)
- Use responsibly and ensure you have permission to scan the target systems

# Pandas Tool

The Pandas Tool provides functionality to manipulate dataframes and convert various file formats into dataframes. 
## Key Features
- Read files as dataframes or text
- Add columns to existing dataframes
- Convert dataframes to text
- Write dataframes to files 
## Main Functions 
**File Operations**
- read_file_as_dataframe: Read a file (CSV, Parquet, or Excel) and return its contents as a DataFrame preview
- read_file_as_text: Read a file and return its contents as text
- write_dataframe_to_file: Write a DataFrame to a file (CSV, Parquet, or Excel) 

**DataFrame Manipulation**
- add_column_to_dataframe: Add a new column to an existing DataFrame
- get_dataframe_as_text: Convert a DataFrame to a text representation 
## Usage Notes
- File formats supported: CSV, Parquet, and Excel
- When file format is not specified, it will be inferred from the file name
- Column data can be added with various lengths, automatically adjusting to fill all rows

# Playwright Tool

The Playwright Tool provides functionality to interact with websites, manipulate web pages, and perform automated testing using the Playwright library. 
## Key Features
- Execute custom Python scripts for web automation
- Read and write Playwright scripts from/to files 
## Main Functions 
**Script Execution**
- run_script: Executes a Python script for web automation, either from a string or a file 

**Script Management**
- read_script: Reads the content of a Playwright script from a file
- write_script: Writes a Playwright script to a file 
## Usage Notes
- Scripts are executed in an asynchronous environment
- Temporary script files are automatically cleaned up after execution
- Scripts are stored in a 'playwright' directory within the current working directory 
## Configuration
- This tool does not require any specific API keys or authentication

# Rag Tool

The RAG Tool provides functionality for Retrieval-Augmented Generation tasks using pgvector for storage and embedding. 
## Key Features
- Add content from various sources to a vector database
- Perform semantic search on indexed content 
## Main Functions 
**Content Indexing**
- add_file_to_index: Upload and index content from a file
- add_url_to_index: Download and index content from a URL
- add_dataframe_to_index: Index content from a dataframe or file (supports various formats)
- add_website_to_index: Scrape and index content from a webpage 

**Search**
- search_index: Perform semantic search on the indexed content 
## Usage Notes
- Supports various file formats including CSV, Excel, PDF, JSON, and plain text
- Handles encoding issues and performs text cleaning
- Uses OpenAI embeddings for vector representation 
## Configuration
- This tool requires specifying a database configuration.
- An OpenAI API key is required for generating embeddings.
- A Firecrawl API key is needed for web scraping functionality.

# Read File

The Read File Tool provides functionality to read, save, list, and extract content from various file types. 
## Key Features
- List files in the filesystem
- Create directories
- Read file contents from various formats
- Save text content to files
- Convert and save content as PDF files 
## Main Functions 
**File System Operations**
- list_filesystem_files: Returns a list of available files on the local agent filesystem with their sizes
- mkdir: Creates a directory at the specified path 

**File Reading**
- read_file: Reads and returns the contents of a given file, supporting various formats including HTTP URLs, Excel, COBOL, PDF, and others 

**File Writing**
- save_file: Saves the given text content using the provided filename
- save_pdf_file: Converts the given text content (in markdown or plain text) to PDF and saves it 
## Usage Notes
- The tool can handle different file types and formats, including remote files accessed via HTTP URLs
- For PDF creation, the source format can be specified as 'markdown' or 'text'
- When listing files, the function ignores potentially unsafe folder paths containing ".." or "/"

# Reflection Tool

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
- The reflection process is designed to improve the agent's performance over multiple runs
- Learning outcomes are currently added to the context for immediate use
- Future implementations may involve storing reflections in a RAG database for broader agent learning 
## Configuration
- This tool does not require any specific API keys or authentication The ReflectionTriggerable class handles the execution of reflection processes, allowing for multiple attempts based on a configurable maximum number of tries.

# Rest Api Tool

The REST API Tool provides functionality to call any REST API endpoint, supporting various HTTP methods, authentication types, and data formats. 
## Key Features
- Make GET and POST requests to REST API endpoints
- Support for JSON data and form data with file uploads
- Basic Authentication and API parameter authentication
- Environment variable resolution in parameters and headers
- Optional delay before making API calls
- Handling of various response content types (JSON, image, HTML, plain text, CSV, XML) 
## Main Functions 
**REST API Call**
- call_rest_endpoint: Invoke a REST API endpoint with customizable parameters, headers, and authentication 
## Usage Notes
- Supports both GET and POST methods
- Can handle JSON data, form data, and file uploads
- Allows for delay before making API calls
- Processes various response content types
- Option to return results as a DataFrame 
## Configuration
- This tool uses environment variables. Ensure necessary environment variables are set for any secret values referenced in the API calls.

# Rest Tool V2

The REST API Tool V2 provides functionality to interact with arbitrary REST API endpoints. 
## Key Features
- Flexible authentication support
- HTTP methods: GET, POST, PUT, PATCH, DELETE
- Custom header management
- Response handling for various content types 
## Main Functions 
**Authentication**
- prepare_auth_config: Set up authentication configuration for API requests
- add_request_header: Add custom headers to the authentication configuration 

**HTTP Methods**
- get_resource: Perform GET requests
- post_resource: Perform POST requests
- put_resource: Perform PUT requests
- patch_resource: Perform PATCH requests
- delete_resource: Perform DELETE requests 

**Debugging**
- debug_request: Retrieve debug information for a specific request configuration 
## Usage Notes
- Authentication configuration must be prepared before making authenticated requests
- Supports various response content types including JSON, images, HTML, plain text, CSV, and XML
- Can optionally return responses as pandas DataFrames 
## Configuration
- This tool uses environment variables for sensitive information. Ensure required environment variables are set before use.

# S3 Tool

The S3 Tool provides functionality to manage and interact with Amazon S3 buckets and objects using AWS SDK for Python (Boto3). 
## Key Features
- List S3 buckets and objects
- Upload, download, copy, and delete files
- Retrieve file metadata
- Generate presigned URLs for temporary access 
## Main Functions 
**Bucket and Object Management**
- list_s3_buckets: List all available S3 buckets
- list_files_in_bucket: List files in a specified bucket with optional prefix filtering
- upload_file_to_s3: Upload a local file to an S3 bucket
- download_file_from_s3: Download a file from an S3 bucket
- copy_file_within_s3: Copy a file from one S3 location to another
- delete_file_from_s3: Delete a file from an S3 bucket 

**Metadata and Access**
- get_file_metadata: Retrieve metadata for a specific S3 object
- create_presigned_url: Generate a presigned URL for temporary access to an S3 object 
## Usage Notes
- Ensure proper AWS credentials and permissions are set up for S3 access
- Handle potential boto3.exceptions.ClientError for AWS-related operations 
## Configuration
- This tool requires specifying AWS credentials. Configure it with an AWS Access Key ID and AWS Secret Access Key.

# Salesforce

The Salesforce Tool provides functionality to interact with Salesforce CRM, allowing users to perform various operations such as querying, creating, updating, and inserting records, as well as executing Apex code and working with Salesforce metadata. 
## Key Features
- Query Salesforce objects using SOQL and SOSL
- Create, update, and insert Salesforce records
- Describe Salesforce objects and their fields
- Execute anonymous Apex code
- Perform bulk operations on Salesforce records
- Create custom Salesforce objects using Metadata API 
## Main Functions 
**Object Operations**
- list_sobjects: List Salesforce objects matching a given string
- list_custom_objects: List all custom Salesforce objects
- describe_sobject: Describe a Salesforce object's metadata
- get_object_by_id: Retrieve a Salesforce record by its ID 

**Querying and Searching**
- salesforce_search_by_SOQL: Execute a SOQL query
- salesforce_SOSQL_search: Perform a SOSL search 

**Record Operations**
- create_salesforce_record: Create a new Salesforce record
- update_salesforce_record: Update an existing Salesforce record
- insert_list_of_objects: Insert multiple records into Salesforce
- upsert_list_of_objects: Upsert multiple records into Salesforce
- insert_mapped_objects: Insert records from an Excel file using mappings 

**Code Execution**
- salesforce_execute_anonymous: Execute anonymous Apex code 

**Metadata Operations**
- metadata_api_create_custom_object: Create a new custom Salesforce object 
## Usage Notes
- The tool uses OAuth for authentication
- Bulk operations are available for inserting and upserting large datasets
- Custom object creation is supported through the Metadata API 
## Configuration
- This tool requires OAuth authentication with Salesforce. Configure it with your Salesforce client ID, client secret, and refresh token.

# Sample Data Tool

The Sample Data Tool provides functionality to create and generate sample CSV data for testing purposes. 
## Key Features
- Create CSV files with specified columns and data
- Generate sample CSV data based on described data types 
## Main Functions 
**CSV Creation**
- create_sample_csv: Creates a CSV file with specified column names and rows of data 

**Sample Data Generation**
- generate_sample_csv: Generates a CSV file with random contents based on a specified data type 
## Usage Notes
- The tool uses OpenAI's API to intelligently generate realistic sample data
- Generated CSV files are saved locally 
## Configuration:
- This tool requires specifying an OpenAI API key.

# Scaleserp Browser

The Scale SERP Browser Tool provides functionality to perform web searches and retrieve web page content using the Scale SERP API. 
## Key Features
- Perform web searches and retrieve relevant results
- Download and extract content from web pages 
## Main Functions 
**Web Browsing**
- browse_web_tool: Search the web or download specific web page content 
## Usage Notes
- The tool uses Scale SERP for web searches and falls back to ScrapingBee if Scale SERP times out
- Results are limited to maintain a reasonable token count 
## Configuration
- This tool requires a Scale SERP API key and optionally a ScrapingBee API key for fallback searches

# Slack Tool

The Slack Tool provides functionality to interact with Slack, allowing sending messages to channels and retrieving channel information. 
## Key Features
- Send messages to Slack channels
- List available Slack channels
- Fetch recent messages from a specified channel 
## Main Functions 
**Message Sending**
- send_slack_message: Sends a message to a specified Slack channel 

**Channel Management**
- list_channels: Returns a list of all channels or channels matching a specified name
- fetch_recent_messages: Retrieves the most recent messages from a specified channel 
## Usage Notes
- Channel names should be provided without the '#' prefix
- The tool automatically adds a "from Supercog" signature to sent messages 
## Configuration:
- This tool requires Slack bot token and signing secret for authentication.

# Sms Tool

The SMS Tool provides functionality to send SMS messages via email using various cellular service providers. 
## Key Features
- Send SMS messages to recipients using their phone number and carrier 
## Main Functions 
**SMS Sending**
- send_sms_via_email: Send an SMS message to a specified phone number through email gateways 
## Usage Notes
- Supports multiple carriers including T-Mobile, AT&T, Verizon, Claro, Sprint, and SprintPCS
- Requires specifying the recipient's carrier
- Messages are sent via email to carrier-specific SMS gateways 
## Configuration
- This tool requires specifying email credentials for the sender's account.

# Snowflake Tool

The Snowflake Tool provides functionality to interact with Snowflake databases, execute SQL queries, and manage data using the Snowflake connector. 
## Key Features
- Execute SQL queries on Snowflake databases
- List available databases in the Snowflake warehouse
- Upload dataframes to Snowflake tables 
## Main Functions 
**SQL Execution**
- run_snowflake_sql: Execute SQL commands on a specified Snowflake database and schema 

**Database Listing**
- list_databases: Retrieve a list of all databases in the Snowflake warehouse 

**Data Upload**
- upload_dataframe_to_snowflake: Upload a pandas dataframe to a Snowflake table, with options to create or replace the table 
## Usage Notes
- The tool uses a Snowflake connection to perform operations
- Dataframes can be uploaded as Parquet files for efficient data transfer 
## Configuration
- This tool requires specifying Snowflake credentials including account name, username, password, and warehouse name.

# Speech To Text

The Speech-to-Text Tool provides functionality to convert speech to text using OpenAI's Whisper API. 
## Key Features
- Convert speech to text from audio files
- Record and transcribe audio from microphone
- Play back audio segments from files
- Extract audio segments from files 
## Main Functions 
**Speech-to-Text Conversion**
- generate_text_from_file: Transcribe audio from a file to text
- generate_text_from_microphone: Record audio from microphone and transcribe to text 

**Audio Playback and Extraction**
- local_playback_from_file: Play audio segment from a file locally
- playback_from_file_to_file: Extract audio segment from a file and save to S3
- extract_from_file_to_file: Extract audio segment from a file and save to S3 
## Usage Notes
- Supports various audio file formats
- Can specify start and end positions for audio processing
- Offers language selection for transcription 
## Configuration
- This tool requires an OpenAI API key for accessing the Whisper API.

# Swagger Tool

The Swagger Tool provides functionality to retrieve and process Swagger API documentation for constructing network requests. 
## Key Features
- Load and process Swagger API documentation from a URL
- Find relevant API endpoints based on search queries
- List available API endpoints
- Retrieve detailed request data for specific API endpoints 
## Main Functions 
**Documentation Loading**
- load_swagger_documentation: Loads and processes Swagger API documentation from a given URL 

**Endpoint Search**
- find_swagger_documentation_for_request: Finds the most relevant API endpoint for a given search query 

**API Information**
- list_api_endpoints: Lists all available API endpoints from the loaded Swagger documentation
- get_api_request_data: Retrieves detailed request data for a specific API endpoint 
## Usage Notes
- Swagger documentation must be loaded before using other functions
- The tool uses OpenAI's GPT model to find relevant endpoints based on search queries 
## Configuration:
- This tool requires an OpenAI API key for endpoint search functionality.

# Tavily Search Tool

The Tavily Search Tool provides functionality to perform web searches using the Tavily Search API. 
## Key Features
- Execute web searches and retrieve relevant results
- Option to include images in search results 
## Main Functions 
**Web Search**
- tavily_search_tool: Perform a web search using the Tavily API and return results 
## Usage Notes
- The tool returns search results in a DataFrame format
- Images can be optionally included in the search results 
## Configuration
- This tool requires a Tavily API key. Set the API key as an environment variable named "TAVILY_API_KEY" or configure it in the application settings.

# Text To Speech Tool

The Text-to-Speech Tool provides functionality to convert text into speech using various APIs and methods. 
## Key Features
- Generate speech from text using OpenAI's Text-to-Speech API
- Create speech files and upload them to S3
- Utilize the Bark model via Replicate API for speech generation
- Implement a sleep function for timing control 
## Main Functions 
**Speech Generation**
- generate_speech_file_from_text: Convert text to speech and save as an audio file
- bark_generate_speech_from_text: Generate speech using the Bark model via Replicate API 

**Utility**
- sleep_for: Pause execution for a specified number of seconds 
## Usage Notes
- The tool supports various voices for speech generation
- Generated audio files are saved in MP3 format
- The Bark model offers additional voice customization options 
## Configuration
- This tool requires an OpenAI API key for the text-to-speech functionality.
- A Replicate API token is needed for the Bark model integration.

# Weather Tool

The Weather Tool provides functionality to retrieve current weather data and weather forecasts using the Open-Meteo API. 
## Key Features
- Get current weather conditions for a specified location
- Retrieve hourly or daily weather forecasts 
## Main Functions 
**Current Weather**
- get_current_weather(longitude: str, latitude: str) -> str: Fetch current weather data for a given location, including temperature, wind speed, wind direction, and weather code. 

**Weather Forecast**
- get_forecast_weather(longitude: str, latitude: str, forecast_type: str) -> str: Obtain hourly or daily weather forecast for a specified location. The forecast_type parameter can be 'hourly' or 'daily'. 
## Usage Notes
- No API key is required for basic usage
- Longitude and latitude should be provided as strings
- The forecast_type parameter in get_forecast_weather determines whether hourly precipitation or daily precipitation sum and probability are returned

# Youtube Transcription Tool

The YouTube Transcription Tool provides functionality to transcribe YouTube videos and add them to a RAG (Retrieval-Augmented Generation) database, as well as search through stored transcriptions. 
## Key Features
- Transcribe YouTube videos and store the transcriptions
- Search through stored transcriptions using semantic similarity 
## Main Functions 
**Transcription**
- transcribe_youtube_video: Download a YouTube video's audio, transcribe it, and add the transcription to the RAG database 

**Search**
- search_transcriptions: Search for relevant transcriptions based on a query 
## Usage Notes
- The tool handles YouTube URL parsing, audio downloading, and transcription processing automatically
- Transcriptions are split into chunks and stored with embeddings for efficient retrieval 
## Configuration
- This tool requires specifying a database configuration
- An OpenAI API key is required for transcription and embedding generation

# Zap Tool

The ZAP Tool provides functionality to perform security scans on web applications using OWASP ZAP (Zed Attack Proxy). 
## Key Features
- Perform security scans on specified web targets
- Retrieve high and medium risk security alerts 
## Main Functions 
**Security Scanning**
- zap_scan: Initiates a comprehensive security scan on a specified target URL, including spidering and passive scanning 

**Alert Retrieval**
- get_high_risk_alerts: Fetch high-risk security alerts identified during scanning
- get_medium_risk_alerts: Retrieve medium-risk security alerts from the scan results 
## Usage Notes
- Ensure ZAP is running and properly configured before using this tool
- The tool generates a JSON report file with detailed alert information 
## Configuration:
- This tool requires specifying an API key and ZAP port.
- Configure the API key in the ZAP application under Tools -> Options -> API
- Set the ZAP port to match the local proxy configuration in ZAP's options

# Zyte

The Zyte Web Scraping Tool provides functionality to scrape web pages using the Zyte API. 
## Key Features
- Scrape web pages and retrieve their content 
## Main Functions 
**Web Scraping**
- scrape_web_page: Fetch the browser-rendered content of a web page 
## Usage Notes
- The tool returns either HTML or plain text based on the specified return format 
## Configuration:
- This tool requires a Zyte API key. Set the ZYTE_API_KEY environment variable to use this tool.