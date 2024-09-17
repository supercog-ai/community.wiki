# Salesforce

The Salesforce Tool provides functionality to interact with Salesforce, allowing users to read and write records, access metadata, and execute Apex code. 
## Key Features
- List and describe Salesforce objects (SObjects)
- Search and query Salesforce data
- Create, update, and upsert records
- Execute anonymous Apex code
- Insert mapped objects from Excel spreadsheets 
## Main Functions 
### Object Information
- list_sobjects: Returns names of SObjects matching a given string
- list_custom_objects: Returns names and metadata of all custom SObjects
- describe_sobject: Returns metadata description of a specific SObject 
### Data Retrieval
- salesforce_search_by_SOQL: Executes a SOQL query and returns results
- salesforce_SOSQL_search: Performs a SOSL search and returns results
- get_object_by_id: Retrieves details of a specific record by ID 
### Data Manipulation
- create_salesforce_record: Creates a new record in Salesforce
- update_salesforce_record: Updates an existing record in Salesforce
- insert_list_of_objects: Inserts multiple records from a dataframe
- upsert_list_of_objects: Upserts records from a dataframe
- insert_mapped_objects: Inserts objects mapped from an Excel spreadsheet 
### Code Execution
- salesforce_execute_anonymous: Executes arbitrary Apex code 
## Usage Notes
- This tool uses OAuth for authentication
- SOQL and SOSL queries can be executed for complex data retrieval
- Batch operations are supported for inserting and upserting multiple records 
## Configuration
- This tool requires OAuth credentials for authentication. Configure it with a Salesforce connected app's client ID and client secret.

# Admin Tool

Here's the concise documentation for the AdminTool based on the provided code: The AdminTool provides functionality for managing agent schedules, retrieving system information, and interacting with job and trigger services. 
## Key Features
- Retrieve running job statistics
- Get active triggers
- Cancel jobs and triggers
- Retrieve system information 
## Main Functions 
### Job and Trigger Management
- get_running_job_stats: Fetch statistics about running jobs
- get_active_triggers: Retrieve information about active triggers
- cancel_job: Cancel a specific job
- cancel_trigger: Cancel a trigger for a specific agent 
### System Information
- wakeup: Return system context information
- get_current_jobs: Retrieve a list of currently running Agent jobs 
## Function Details 
#### get_running_job_stats: 
##### Returns:
- Dictionary containing statistics about running jobs 
#### get_active_triggers: 
##### Returns:
- Dictionary containing statistics about active triggers 
#### cancel_job: 
##### Parameters:
- `job_id`: String identifier of the job to cancel 
##### Returns:
- Dictionary with cancellation status and message 
#### cancel_trigger: 
##### Parameters:
- `agent_id`: String identifier of the agent whose trigger should be cancelled 
##### Returns:
- Dictionary with cancellation status and message 
#### wakeup: 
##### Returns:
- Dictionary containing system information including date, time, OS, Python version, hostname, IP address, and more 
#### get_current_jobs: 
##### Returns:
- List of RunOutput objects representing currently running Agent jobs 
## Usage Notes
- This tool interacts with external services for job and trigger management
- System information is retrieved from the local environment 
## Configuration:
- This tool requires specifying a tenant ID for certain operations.

# Csv Tool

The CSV Tool provides functionality to read and write CSV files. 
## Key Features
- Read data from CSV files
- Write data to CSV files 
## Main Functions 
### CSV File Operations
- access_csv_file: Read from or write to a CSV file 
## Usage Notes
- File operations are performed using full file paths
- No authentication is required for basic usage 
## Function Details 
### access_csv_file: 
#### Parameters:
- `file_name`: String representing the full file path
- `command`: String, either 'read' or 'write'
- `rows`: List of rows to write (only used for 'write' command) 
#### Returns:
- Dictionary with status and message. For 'read' command, the message contains the CSV data.

# Code Interpreter Tool

The Code Interpreter Tool provides a sandboxed environment for executing code dynamically using the e2b CodeInterpreter API. 
## Key Features
- Execute arbitrary code in a secure sandbox environment
- Set environment variables for the sandbox 
## Main Functions 
### Code Execution
- execute_code: Run provided code in the sandboxed interpreter 
### Environment Configuration
- set_env_var: Set environment variables for the sandbox 
## Usage Notes
- The sandbox environment is created on-demand and persists between calls
- Environment variables can be set to customize the sandbox environment 
## Function Details 
### execute_code: 
#### Parameters:
- `code`: String containing the code to be executed 
#### Returns:
- JSON object with execution status and output or error message 
### set_env_var: 
#### Parameters:
- `var_name`: Name of the environment variable to set
- `var_value`: Value to assign to the environment variable 
#### Returns:
- String "ok" if successful 
## Configuration:
- This tool requires an e2b API key for authentication. Obtain the API key from https://e2b.dev/docs/getting-started/api-key.

# Database Tool

The Database Tool provides functionality to interact with various types of databases and execute SQL queries. 
## Key Features
- Execute SQL queries against the configured database
- Retrieve database type information 
## Main Functions 
### Database Queries
- run_database_query: Execute a SQL query and retrieve results as a DataFrame 
### Database Information
- get_database_type: Determine the type and SQL dialect of the connected database 
## Usage Notes
- Supports multiple database types including PostgreSQL, MySQL, SQLite, and MS SQL Server
- Results are returned as a preview of a pandas DataFrame 
## Function Details 
### run_database_query: 
#### Parameters:
- `sql_query`: SQL query string to execute 
#### Returns:
- Dictionary containing a preview of the query results as a DataFrame 
### get_database_type: 
#### Parameters:
- None 
#### Returns:
- String indicating the type of the connected database (e.g., "PostgreSQL", "MySQL") 
## Configuration:
- This tool requires specifying a database configuration. Configure it with a connection string in the format: `postgresql://user:pass@host/database`.


# Hubspotcrmtool

Here's the concise documentation for the HubspotCRMTool: The HubspotCRMTool provides functionality to interact with HubSpot CRM, view email engagement statistics, perform batch operations on companies, and retrieve contacts. 
## Key Features
- Retrieve email engagement statistics and recent engagements
- Search and retrieve companies, contacts, deals, and tickets
- Upsert (create or update) companies, contacts, deals, and tickets 
## Main Functions 
### Email Engagements
- get_recent_email_engagements: Retrieve recent email-related engagements
- get_email_engagement_stats: Get email engagement statistics for a specified period 
### Companies
- get_all_companies: Retrieve all companies from the HubSpot account
- search_companies: Search for companies using flexible criteria 
### Contacts
- get_all_contacts: Retrieve all contacts from HubSpot
- search_contacts: Search for contacts using flexible criteria 
### Deals and Tickets
- search_deals: Search for deals based on provided criteria
- search_tickets: Search for tickets based on provided criteria 
### Upsert Operations
- upsert_company: Create a new company or update an existing one
- upsert_contact: Create a new contact or update an existing one
- upsert_ticket: Create a new ticket or update an existing one
- upsert_deal: Create a new deal or update an existing one 
## Function Details 
### get_recent_email_engagements Parameters:
- `limit`: Number of recent engagements to retrieve (default: 20) Returns:
- JSON string containing recent email engagement data 
### get_email_engagement_stats Parameters:
- `days`: Number of days to look back for statistics (default: 30) Returns:
- JSON string containing email engagement statistics 
### get_all_companies Parameters:
- `properties`: List of company properties to retrieve (optional)
- `limit`: Maximum number of companies to retrieve (default: 100) Returns:
- JSON string containing the list of companies 
### search_companies Parameters:
- `search_inputs`: List of dictionaries with property-value pairs to search for
- `properties`: List of properties to retrieve for each company (optional)
- `properties_with_history`: List of properties to retrieve with their change history (optional)
- `archived`: Whether to include archived companies (default: False) Returns:
- JSON string containing the search results 
### get_all_contacts Parameters:
- `limit`: Maximum number of contacts to retrieve (default: 100)
- `properties`: List of contact properties to retrieve (optional) Returns:
- JSON string containing the list of contacts 
### search_contacts Parameters:
- `search_inputs`: List of dictionaries with property-value pairs to search for
- `properties`: List of properties to retrieve for each contact (optional)
- `properties_with_history`: List of properties to retrieve with their change history (optional)
- `limit`: Maximum number of contacts to return per search input (default: 100)
- `archived`: Whether to include archived contacts (default: False) Returns:
- JSON string containing the search results 
### search_deals Parameters:
- `filter_groups`: List of filter groups to apply in the search (optional)
- `properties`: List of deal properties to retrieve (optional)
- `limit`: Maximum number of deals to retrieve (default: 100)
- `after`: Paging cursor token (optional)
- `sorts`: List of sort criteria to apply (optional) Returns:
- JSON string containing the list of deals matching the search criteria 
### search_tickets Parameters:
- `filter_groups`: List of filter groups to apply in the search (optional)
- `properties`: List of ticket properties to retrieve (optional)
- `limit`: Maximum number of tickets to retrieve (default: 100)
- `after`: Paging cursor token (optional)
- `sorts`: List of sort criteria to apply (optional) Returns:
- JSON string containing the list of tickets matching the search criteria 
### upsert_company Parameters:
- `properties`: Dictionary of company properties
- `unique_property`: Property to use for identifying existing companies (default: "domain") Returns:
- JSON string containing the created or updated company data 
### upsert_contact Parameters:
- `properties`: Dictionary of contact properties
- `unique_property`: Property to use for identifying existing contacts (default: "email") Returns:

# Weather Tool

The Weather Tool provides functionality to retrieve current weather data and weather forecasts using the Open-Meteo API. 
## Key Features
- Get current weather conditions for a specified location
- Retrieve hourly or daily weather forecasts 
## Main Functions 
### Current Weather
- get_current_weather: Fetch current weather data for a given location 
### Weather Forecast
- get_forecast_weather: Obtain hourly or daily weather forecast for a specified location 
## Usage Notes
- No API key is required for basic usage
- Coordinates are specified using latitude and longitude 
## Function Details 
### get_current_weather 
#### Parameters:
- `longitude`: String representation of longitude (default: '37.8715')
- `latitude`: String representation of latitude (default: '-122.2730') 
#### Returns:
- JSON object with current weather data including temperature, wind speed, wind direction, weather code, and current datetime 
### get_forecast_weather 
#### Parameters:
- `longitude`: String representation of longitude (default: '37.8715')
- `latitude`: String representation of latitude (default: '-122.2730')
- `forecast_type`: String, either 'hourly' or 'daily' (default: 'daily') 
#### Returns:
- String containing formatted forecast data, including precipitation information for each hour or day

# Tavily Search Tool

The Tavily Search Tool provides functionality to perform web searches using the Tavily Search API. 
## Key Features
- Perform web searches with customizable parameters
- Option to include images in search results 
## Main Functions 
### Tavily Search
- tavily_search_tool: Execute a web search using the Tavily API 
## Usage Notes
- Requires a Tavily API key for authentication
- Search depth and result count can be customized
- Specific domains can be included or excluded from search results 
## Function Details 
#### tavily_search_tool: 
##### Parameters:
- `query`: String containing the search query
- `include_images`: Boolean to include images in results (default: False) 
##### Returns:
- DataFrame preview containing search results, including URLs, titles, and optionally images 
## Configuration:
- This tool requires a Tavily API key. Set it as an environment variable 'TAVILY_API_KEY' or configure it in the application settings.

# Zyte

The Zyte Web Scraping Tool provides functionality to scrape web pages using the Zyte.com API. 
## Key Features
- Scrape web pages and retrieve their content in HTML or text format 
## Main Functions 
### Web Scraping
- scrape_web_page: Fetch and return the content of a specified web page 
## Usage Notes
- This tool uses the Zyte API to render web pages in a browser environment before scraping 
## Function Details 
### scrape_web_page: 
#### Parameters:
- `url`: String representation of the URL to scrape
- `return_format`: String specifying the desired return format ("text" or "html", default: "text") 
#### Returns:
- String containing the scraped content in the specified format (text or HTML) 
## Configuration:
- This tool requires a Zyte API key. Set the ZYTE_API_KEY environment variable to use this tool.

# Generate Image

The Image Generator Tool provides functionality to generate images from text descriptions using OpenAI's DALL-E model. 
## Key Features
- Generate images based on text descriptions 
## Main Functions 
### Image Generation
- generate_image: Create an image from a provided text description 
## Usage Notes
- Images are generated using OpenAI's DALL-E model
- Generated images are automatically resized and uploaded to S3 
## Function Details 
### generate_image: 
#### Parameters:
- `description`: String containing the text description for image generation 
#### Returns:
- Markdown-formatted string containing the URL of the generated image 
## Configuration:
- This tool requires an OpenAI API key to be specified in the global configuration.

# Dynamic Agent Tool

The Dynamic Agent Tool provides functionality for an AI agent to manage its own capabilities and memory dynamically. 
## Key Features
- Save important facts to long-term memory
- Retrieve available system tools
- Search for tools based on specific purposes
- Enable new tools for the agent to use 
## Main Functions 
### Memory Management
- save_memory: Adds a new fact to the agent's long-term memory 
### Tool Management
- get_available_system_tools: Returns a list of tools that can be enabled for the agent
- search_for_tool: Searches for tools related to a specific purpose
- enable_agent_tool: Enables a specified tool for the agent to use 
## Function Details 
#### save_memory: 
##### Parameters:
- `fact`: String containing the fact to be saved (max 1000 characters) 
##### Returns:
- Confirmation message that the fact was saved or an error message if the fact is too long 
#### get_available_system_tools: 
##### Returns:
- String containing a comma-separated list of available tool names 
#### search_for_tool: 
##### Parameters:
- `purpose`: String describing the intended purpose for the tool 
##### Returns:
- List of strings containing the names of one or two suggested tools, or "NONE" if no suitable tool is found 
#### enable_agent_tool: 
##### Parameters:
- `tool_name`: String name of the tool to be enabled 
##### Returns:
- Confirmation message that the tool was enabled, or an error message if the tool was not found 
## Usage Notes
- The save_memory function should only be called for facts that are certain to be important
- The enable_agent_tool function requires confirmation from the user before using the newly enabled tool

# S3 Tool

The S3 Tool provides functionality to manage Amazon S3 buckets and objects using the AWS SDK for Python (Boto3). 
## Key Features
- List S3 buckets and objects
- Upload, download, copy, and delete files
- Retrieve file metadata
- Generate presigned URLs for temporary access 
## Main Functions 
### Bucket Operations
- list_s3_buckets: List all S3 buckets accessible with the provided credentials
- list_files_in_bucket: List files in a specified bucket, optionally filtered by prefix 
### File Operations
- upload_file_to_s3: Upload a local file to an S3 bucket
- download_file_from_s3: Download a file from an S3 bucket
- copy_file_within_s3: Copy a file from one S3 location to another
- delete_file_from_s3: Delete a file from an S3 bucket 
### Metadata and Access
- get_file_metadata: Retrieve metadata for a specific file in S3
- create_presigned_url: Generate a presigned URL for temporary access to an S3 object 
## Usage Notes
- All functions require valid AWS credentials
- Operations are performed using the boto3 library 
## Function Details 
### list_s3_buckets 
#### Returns:
- List of bucket names accessible to the provided credentials 
### list_files_in_bucket 
#### Parameters:
- `bucket_name`: Name of the S3 bucket
- `prefix`: Optional prefix to filter objects (default: "")
- `return_rows`: Number of rows to return in the preview (default: 5) 
#### Returns:
- Dictionary containing a preview of files in the bucket 
### upload_file_to_s3 
#### Parameters:
- `bucket_name`: Name of the destination S3 bucket
- `file_path`: Local path of the file to upload
- `object_name`: Optional name for the object in S3 (default: filename) 
#### Returns:
- Dictionary with upload status and message 
### download_file_from_s3 
#### Parameters:
- `bucket_name`: Name of the S3 bucket
- `object_name`: Name of the object to download
- `prefix`: Optional prefix for the object (default: "") 
#### Returns:
- Dictionary with download status and message 
### copy_file_within_s3 
#### Parameters:
- `source_bucket_name`: Name of the source S3 bucket
- `source_object_name`: Name of the source object
- `destination_bucket_name`: Name of the destination S3 bucket
- `destination_object_name`: Name for the copied object 
#### Returns:
- Dictionary with copy status and message 
### delete_file_from_s3 
#### Parameters:
- `bucket_name`: Name of the S3 bucket
- `object_name`: Name of the object to delete 
#### Returns:
- Dictionary with deletion status and message 
### get_file_metadata 
#### Parameters:
- `bucket_name`: Name of the S3 bucket
- `object_name`: Name of the object 
#### Returns:
- Dictionary containing the object's metadata 
### create_presigned_url 
#### Parameters:
- `bucket_name`: Name of the S3 bucket
- `object_name`: Name of the object
- `expiration`: URL expiration time in seconds (default: 3600) 
#### Returns:
- Dictionary with status and generated presigned URL 
## Configuration:
- This tool requires specifying AWS credentials (AWS_ACCESS_KEY_ID and AWS_SECRET_ACCESS_KEY) for authentication.

# Mapping Tool

The Mapping Tool provides functionality to move and transform data between multiple systems using CSV files and mapping definitions. 
## Key Features
- Integrate data between different systems using CSV files
- Apply custom field mappings to transform data 
## Main Functions 
### Data Integration
- integrate: Move and transform data between systems using source and target CSV files along with mapping definitions 
## Usage Notes
- CSV files are used for both input and output data
- Mappings are provided as a dictionary defining field transformations 
## Function Details 
### integrate: 
#### Parameters:
- `source_csv`: String, filename of the source CSV containing data to be mapped
- `target_csv`: String, filename for the output CSV after mapping
- `mappings`: Dictionary, defining field mappings from source to target 
#### Returns:
- String indicating completion status or error message 
## Configuration: 
- This tool does not require API keys or authentication.

# Code Introspection Tool

The Code Introspection Tool provides functionality to interact with and manipulate source code within the supercog internal codebase. 
## Key Features
- Read source directory contents
- Write to source files 
## Main Functions 
### Source Code Access
- read_source_directory: Retrieve the contents of a source directory in supercog
- write_source_file: Write content to a source file in supercog 
## Usage Notes
- This tool is designed for internal use within the supercog system 
## Function Details 
### read_source_directory: 
#### Parameters:
- None specified in the provided code 
#### Returns:
- A dictionary containing the source directory contents in a format optimized for LLM consumption 
### write_source_file: 
#### Parameters:
- Not specified in the provided code 
#### Returns:
- Not specified in the provided code 
## Configuration:
- This tool does not require API keys or additional authentication

# Playwright Tool

The Playwright Tool provides functionality to manipulate and test websites using Playwright, a powerful browser automation library. 
## Key Features
- Run Playwright scripts for web automation
- Write and read Playwright scripts from files 
## Main Functions 
### Script Management
- run_script: Execute a Playwright script for web automation
- write_script: Save a Playwright script to a file
- read_script: Retrieve the content of a saved Playwright script 
## Usage Notes
- Scripts are executed in an asynchronous environment
- Scripts can be provided as text or referenced by filename 
## Function Details 
### run_script: 
#### Parameters:
- `script_text`: String containing the Playwright script to execute
- `file_name`: Optional. Name of the file containing the script to run 
#### Returns:
- String containing captured stdout and stderr output from the script execution 
### write_script: 
#### Parameters:
- `script_text`: String containing the Playwright script to save
- `file_name`: Name of the file to save the script 
#### Returns:
- String containing the full path of the written script file 
### read_script: 
#### Parameters:
- `file_name`: Name of the file to read the script from 
#### Returns:
- String containing the content of the script file 
## Configuration:
- This tool does not require API keys or authentication.

# Basic Data

The Basic Data Tool provides functionality to work with data objects, particularly pandas DataFrames, within an AI agent environment. 
## Key Features
- Load and preview contents of data objects 
## Main Functions 
### Data Preview
- load_full_preview_content: Retrieve the full contents (up to 1000 rows) of a given data object 
## Usage Notes
- This tool is designed to work with data objects accessible within the AI agent's environment
- It can handle both pandas DataFrames and other data types 
## Function Details 
#### load_full_preview_content: 
##### Parameters:
- `var_name`: String representing the name of the data object to preview 
##### Returns:
- For DataFrames: String representation of the data in CSV format (up to 1000 rows)
- For other data types: String representation of the data
- If the object is not found: Error message as a string 
## Configuration:
- This tool does not require any specific API keys or authentication.

# Ftp Tool

The FTP Tool provides functionality to interact with FTP servers, allowing file and directory management operations. 
## Key Features
- Connect to and disconnect from FTP servers
- Upload and download files
- List, create, and remove directories
- Rename and delete files
- Change file permissions 
## Main Functions 
### Connection Management
- connect: Establish a connection to an FTP server
- disconnect: Close the connection to the FTP server 
### File Operations
- get_ftp_file: Download a file from the FTP server
- put_ftp_file: Upload a file to the FTP server
- delete_file: Remove a file from the FTP server
- rename_file: Rename a file on the FTP server 
### Directory Operations
- ls: List files and directories in a specified directory
- mkdir: Create a new directory on the FTP server
- rmdir: Remove a directory from the FTP server 
### Permissions
- change_permissions: Modify the permissions of a file on the FTP server 
## Usage Notes
- Most operations require an active connection to an FTP server
- File paths are relative to the current working directory on the FTP server 
## Function Details 
### connect: 
#### Parameters:
- `host`: String representation of the FTP server hostname
- `username`: Username for authentication (default: 'anonymous')
- `password`: Password for authentication (default: 'anonymous@') 
#### Returns:
- Dictionary with connection status and message 
### get_ftp_file: 
#### Parameters:
- `remote_path`: Path of the file on the FTP server
- `local_path`: Local path where the file will be saved 
#### Returns:
- Dictionary with operation status and message 
### ls: 
#### Parameters:
- `directory`: Directory to list (default: '.') 
#### Returns:
- Dictionary with operation status, directory name, and file information

# Google News Tool

The Google News Tool provides functionality to retrieve and analyze news articles from Google News RSS feeds. 
## Key Features
- Fetch top headlines and topic-specific news
- Perform advanced news searches with various parameters
- Analyze local and trending topics
- Retrieve news for specific categories and locations 
## Main Functions 
### Top Headlines
- get_top_headlines: Fetch top headlines for a specified language and country 
### Topic and Query-based News
- query_topic: Get news articles related to a specific topic
- query_news: Perform advanced news searches with multiple parameters 
### Category and Location-based News
- get_category_news: Retrieve news from specific categories
- get_location_news: Get news articles related to a specific location 
### Topic Analysis
- get_local_topics: Analyze news to extract trending topics for a specific location
- get_trending_topics: Retrieve a list of currently trending topics on Google News 
### Search Syntax
- explain_search_syntax: Provide an explanation of the advanced search syntax 
## Usage Notes
- No API key is required for basic usage
- Language and country parameters can be specified for most functions 
## Function Details 
#### get_top_headlines: 
##### Parameters:
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US') 
##### Returns:
- List of NewsItem objects containing top headlines 
#### query_topic: 
##### Parameters:
- `topic`: The topic to search for
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US') 
##### Returns:
- List of NewsItem objects related to the specified topic 
#### query_news: 
##### Parameters:
- `query`: The main search query
- Multiple optional parameters for advanced search (e.g., date range, exact phrase, excluded terms) 
##### Returns:
- List of NewsItem objects matching the search criteria 
#### get_category_news: 
##### Parameters:
- `category`: News category (e.g., 'WORLD', 'BUSINESS', 'TECHNOLOGY')
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US') 
##### Returns:
- List of NewsItem objects for the specified category 
#### get_location_news: 
##### Parameters:
- `location`: Specific location for news retrieval
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US')
- `max_results`: Maximum number of articles to return (default: 10) 
##### Returns:
- List of NewsItem objects related to the specified location 
#### get_local_topics: 
##### Parameters:
- `location`: Specific location for topic analysis
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US')
- `num_topics`: Number of local topics to return (default: 10) 
##### Returns:
- Dictionary containing trending local topics, topic frequencies, and sample headlines 
#### get_trending_topics: 
##### Parameters:
- `language`: Language code (default: 'en')
- `country`: Country code (default: 'US')
- `num_topics`: Number of trending topics to return (default: 10) 
##### Returns:
- List of trending topics 
#### explain_search_syntax: 
##### Returns:
- String explaining the advanced search syntax for Google News RSS

# Agent Tool

The Agent Tool provides functionality to invoke other agents from within the current agent's execution context. 
## Key Features
- Dynamically create tool functions to call other agents
- Pass prompts to target agents and retrieve their results 
## Main Functions 
### Invoke Target Agent
- A dynamically created function named `invoke_{agent_name}_agent`: Call a specified agent and return its results 
## Usage Notes
- The tool synthesizes a function named after the target agent for invocation
- The function name is sanitized to ensure compatibility 
## Function Details 
#### invoke_{agent_name}_agent: 
##### Parameters:
- `prompt`: String containing the input for the target agent 
##### Returns:
- String containing the results from the invoked agent 
## Configuration:
- This tool requires specifying a target agent ID and name when initializing.

# Excel Tool

The Excel Tool provides functionality to read, write, and manipulate Excel files. 
## Key Features
- Read data from Excel files
- Create Excel files from CSV data
- Insert and delete rows and columns
- Manage worksheets 
## Main Functions 
### File Operations
- read_excel_file: Read data from an Excel file
- create_excel_from_csv: Create an Excel file from CSV data 
### Data Manipulation
- insert_rows: Insert rows into an Excel worksheet
- insert_cols: Insert columns into an Excel worksheet
- delete_rows: Delete rows from an Excel worksheet 
### Worksheet Management
- sheetnames: Get a list of worksheet names in an Excel file
- create_sheet: Create a new worksheet in an Excel file 
## Usage Notes
- File operations are performed using full file paths
- Worksheet names or indices can be specified for most operations 
## Function Details 
### read_excel_file: 
#### Parameters:
- `file_name`: Full path to the Excel file
- `sheet_name`: Name or index of the sheet to read (default: '1') 
#### Returns:
- Dictionary with a preview of the dataframe containing the Excel data 
### create_excel_from_csv: 
#### Parameters:
- `csv_filename`: Name of the source CSV file
- `excel_filename`: Name of the Excel file to be created
- `sheet_name`: Name of the sheet in the new Excel file (default: 'Sheet1') 
#### Returns:
- Dictionary with status and message indicating success or failure 
### insert_rows: 
#### Parameters:
- `file_name`: Full path to the Excel file
- `start_index`: Row index to start insertion (default: 1)
- `rows_cols_to_write`: List of rows to insert
- `worksheet`: Name of the worksheet (default: 'Sheet1') 
#### Returns:
- Dictionary with status and message indicating the number of rows inserted 
### insert_cols: 
#### Parameters:
- `file_name`: Full path to the Excel file
- `start_index`: Column index to start insertion (default: 1)
- `rows_cols_to_write`: List of columns to insert
- `worksheet`: Name of the worksheet (default: 'Sheet1') 
#### Returns:
- Dictionary with status and message indicating the number of columns inserted 
### sheetnames: 
#### Parameters:
- `file_name`: Full path to the Excel file 
#### Returns:
- Dictionary with status and a list of worksheet names 
### create_sheet: 
#### Parameters:
- `file_name`: Full path to the Excel file
- `worksheet`: Name of the new worksheet (default: 'sheet1') 
#### Returns:
- Dictionary with status and message confirming sheet creation 
### delete_rows: 
#### Parameters:
- `file_name`: Full path to the Excel file
- `start_index`: Starting row index for deletion
- `worksheet`: Name of the worksheet (default: 'sheet1')
- `amount`: Number of rows to delete (default: 1) 
#### Returns:
- Dictionary with status and message confirming row deletion

# Sample Data Tool

The Sample Data Tool provides functionality to generate and create sample data in CSV format for testing purposes. 
## Key Features
- Create CSV files with specified column names and data
- Generate sample CSV files based on a given data type description 
## Main Functions 
### Create Sample CSV
- create_sample_csv: Creates a CSV file with specified column names and rows 
### Generate Sample CSV
- generate_sample_csv: Generates a CSV file with random contents based on a specified data type 
## Usage Notes
- The tool uses OpenAI's API to generate intelligent and realistic sample data 
## Function Details 
### create_sample_csv: 
#### Parameters:
- `column_names`: List of column names for the CSV
- `filename`: Name of the file to write
- `rows`: List of lists, where each inner list represents a row of data 
#### Returns:
- JSON object with status and message indicating success or failure of CSV creation 
### generate_sample_csv: 
#### Parameters:
- `data_type`: String specifying the type of data to generate
- `filename`: Name of the CSV file to be created 
#### Returns:
- JSON object with status and message indicating success or failure of CSV generation 
## Configuration:
- This tool requires an OpenAI API key for generating sample data.

# Rest Api Tool

The REST API Tool provides functionality to make HTTP requests to any REST API endpoint. 
## Key Features
- Support for GET and POST methods
- JSON and form data handling
- File upload capabilities
- Basic and parameter-based authentication
- Environment variable resolution in parameters and headers
- Optional delay before API call
- Response processing for various content types (JSON, image, HTML, plain text, CSV, XML) 
## Main Functions 
### call_rest_endpoint Invoke a REST API endpoint with customizable parameters. 
#### Parameters:
- `endpoint_url`: String URL of the API endpoint
- `method`: HTTP method (default: "GET")
- `params`: Dictionary of request parameters (default: {})
- `headers`: Dictionary of request headers (default: {})
- `basic_auth`: List containing username and password for Basic Authentication (default: [])
- `param_auth`: Dictionary for parameter-based authentication (default: {})
- `post_mime_type`: MIME type for POST requests (default: "application/json")
- `file_path`: Path to file for upload (default: None)
- `form_data`: Dictionary of form data (default: None)
- `return_dataframe`: Boolean to return response as a DataFrame (default: False)
- `delay`: Float representing delay in seconds before API call (default: 0) 
#### Returns:
- Response data in various formats depending on the content type of the response 
## Usage Notes
- Supports environment variable resolution using ${KEY} syntax in parameters and headers
- For file uploads, set `post_mime_type` to "multipart/form-data" and provide `file_path`
- Response processing handles JSON, images, HTML, plain text, CSV, and XML content types
- Images are uploaded to S3 and returned as markdown-formatted image links 
## Configuration:
- This tool uses environment variables for secret resolution.

# Scaleserp Browser

The Scale SERP Browser Tool provides functionality to search the web and retrieve content from web pages using the Scale SERP API. 
## Key Features
- Perform web searches and retrieve search results
- Download and extract content from web pages 
## Main Functions 
### Web Browsing
- browse_web_tool: Search the web or download content from a specific URL 
## Usage Notes
- Utilizes Scale SERP API for web searches
- Falls back to ScrapingBee API if Scale SERP times out
- Supports direct URL input for content retrieval 
## Function Details 
#### browse_web_tool: 
##### Parameters:
- `search`: Optional[str]
- Search query for web search
- `page_url`: Optional[str]
- Direct URL to retrieve content from 
##### Returns:
- String containing search results or web page content 
## Configuration:
- This tool requires a Scale SERP API key to be set in the global configuration.
- A ScrapingBee API key is also needed for the fallback mechanism.

# Emotion Logic

The Emotion Logic Tool provides functionality to analyze sentiment in speech files using the Emotion Logic API. 
## Key Features
- Analyze sentiment in speech audio files 
## Main Functions 
### Speech Sentiment Analysis
- analyze_file: Analyze sentiment in a speech file using the Emotion Logic API 
## Usage Notes
- Requires authentication with an API key and password
- Supports various audio file formats for speech analysis 
## Function Details 
### analyze_file: 
#### Parameters:
- `filename`: String path to the audio file to be analyzed 
#### Returns:
- JSON object containing the sentiment analysis results for the provided speech file 
## Configuration:
- This tool requires specifying an API key and API key password for authentication with the Emotion Logic service.

# Pandas Tool

The Pandas Tool provides functionality to manipulate dataframes and convert various file formats into dataframes using the Pandas library. 
## Key Features
- Read files as dataframes
- Manipulate dataframes
- Convert dataframes to text or files 
## Main Functions 
### File Operations
- read_file_as_dataframe: Read a file and return its contents as a DataFrame preview
- read_file_as_text: Read a file and return its contents as text
- write_dataframe_to_file: Write a DataFrame to a file 
### DataFrame Manipulations
- add_column_to_dataframe: Add a new column to an existing DataFrame
- get_dataframe_as_text: Convert a DataFrame to a string representation 
## Usage Notes
- Supports CSV, Parquet, and Excel file formats
- File format can be inferred from the file name or specified explicitly 
## Function Details 
### read_file_as_dataframe: 
#### Parameters:
- `file_name`: Name of the file to read
- `file_format`: Format of the file (default: "infer") 
#### Returns:
- Dictionary containing DataFrame preview 
### add_column_to_dataframe: 
#### Parameters:
- `dataframe_var`: Variable name of the DataFrame
- `column_name`: Name of the new column
- `column_data`: List of values for the new column 
#### Returns:
- Dictionary with status message 
### get_dataframe_as_text: 
#### Parameters:
- `dataframe_var`: Variable name of the DataFrame
- `start_row`: Starting row index (default: 0)
- `total_rows`: Number of rows to include (default: None) 
#### Returns:
- String representation of the DataFrame 
### write_dataframe_to_file: 
#### Parameters:
- `dataframe_var`: Variable name of the DataFrame
- `file_name`: Name of the file to write
- `file_format`: Format of the file (default: "infer") 
#### Returns:
- Dictionary with status message

# Image Analysis

Image Analysis Tool The Image Analysis Tool provides functionality to analyze images using OpenAI's GPT-4 vision model. 
## Key Features
- Analyze images based on user queries
- Support for both remote image URLs and local image files 
## Main Functions 
### Image Analysis
- analyze_image: Analyze an image based on a user query 
## Usage Notes
- Supports various image formats
- Can process both online images and local files 
## Function Details 
### analyze_image: 
#### Parameters:
- `query`: String containing the user's question or analysis request
- `image_url`: String containing either a URL to an online image or a path to a local image file 
#### Returns:
- LLMFullResult object containing the analysis result as a string, including a markdown representation of the image and the AI's response 
## Configuration:
- This tool requires an OpenAI API key to be set in the global configuration as "OPENAI_API_KEY".

# Slack Tool

Here's the concise documentation for the Slack AI agent tool code: The Slack Tool provides functionality to interact with Slack, allowing sending messages to channels and retrieving channel information. 
## Key Features
- Send messages to Slack channels
- List available Slack channels
- Fetch recent messages from a specified channel 
## Main Functions 
### Messaging
- send_slack_message: Send a message to a specified Slack channel 
### Channel Management
- list_channels: Retrieve a list of available Slack channels
- fetch_recent_messages: Get recent messages from a specified channel 
## Function Details 
#### send_slack_message: 
##### Parameters:
- `channel_name`: Name of the Slack channel to send the message to
- `message`: Content of the message to be sent 
##### Returns:
- Dictionary with status and message indicating success or failure 
#### list_channels: 
##### Parameters:
- `match_name`: Optional string to filter channel names (default: "") 
##### Returns:
- List of channel objects matching the filter criteria 
#### fetch_recent_messages: 
##### Parameters:
- `channel_name`: Name of the Slack channel to fetch messages from
- `count`: Number of recent messages to retrieve (default: 10) 
##### Returns:
- List of recent messages from the specified channel 
## Configuration:
- This tool requires specifying Slack authentication credentials, including a Slack Bot Token and Signing Secret. 
## Usage Notes
- Channel names should be provided without the '#' prefix
- The tool automatically joins channels when fetching messages

# Duckdb

The DuckDB Tool provides functionality to work with tabular data using DuckDB, a high-performance analytical database system. 
## Key Features
- Read and write data from various file formats
- Perform SQL queries on dataframes and tables
- Manage DuckDB tables 
## Main Functions 
### File Operations
- read_file_as_dataframe: Read data from files (CSV, Parquet, JSON, Excel) into a dataframe
- write_dataframe_to_file: Write dataframe contents to a file
- convert_text_to_dataframe: Convert text data to a dataframe 
### Dataframe Operations
- add_column_to_dataframe: Add a new column to an existing dataframe
- query_dataframe: Execute SQL queries on dataframes 
### DuckDB Table Operations
- save_duckdb_table: Store dataframe data in a DuckDB table
- load_duckdb_table: Load data from a DuckDB table into a dataframe
- alter_duckdb_table: Modify DuckDB table structure
- query_duckdb_tables: Execute SQL queries on DuckDB tables
- list_duckdb_tables: List all tables in the DuckDB database
- delete_duckdb_table: Remove a table from the DuckDB database 
## Usage Notes
- File formats supported include CSV, Parquet, JSON, and Excel
- SQL queries use DuckDB syntax
- Column names in SQL queries should be double-quoted 
## Function Details 
### read_file_as_dataframe: 
#### Parameters:
- `file_uri`: Path or URL of the file to read
- `file_format`: Format of the file (default: "infer")
- `skip_rows`: Number of rows to skip at the beginning of the file (default: 0)
- `cleanup_col_names`: Whether to sanitize column names (default: True) 
#### Returns:
- Dictionary containing dataframe preview and metadata 
### query_dataframe: 
#### Parameters:
- `dataframe_var`: Variable name of the dataframe to query
- `query`: SQL query to execute on the dataframe
- `result_name`: Optional name for the resulting dataframe 
#### Returns:
- Dictionary containing the query result as a dataframe preview 
### save_duckdb_table: 
#### Parameters:
- `dataframe_var`: Variable name of the dataframe to save
- `table_name`: Name of the table to create in DuckDB
- `force_overwrite`: Whether to replace an existing table (default: False) 
#### Returns:
- String confirming the table was saved 
## Configuration:
- This tool requires specifying a database file configuration.

# Swagger Tool

The Swagger Tool provides functionality to retrieve and process Swagger API documentation for constructing network requests. 
## Key Features
- Load and process Swagger API documentation from a given URL
- Find relevant API endpoints based on search queries
- List available API endpoints
- Retrieve detailed request data for specific API endpoints 
## Main Functions 
### Swagger Documentation
- load_swagger_documentation: Load and process Swagger API documentation from a URL
- find_swagger_documentation_for_request: Find the most relevant API endpoint for a given search query
- list_api_endpoints: List all available API endpoints from the loaded Swagger documentation
- get_api_request_data: Retrieve detailed request data for a specific API endpoint 
## Usage Notes
- Swagger documentation must be loaded before using other functions
- API endpoints are identified by their path keys in the format "METHOD /path" 
## Function Details 
#### load_swagger_documentation: 
##### Parameters:
- `url`: URL of the Swagger JSON 
##### Returns:
- String indicating success or failure of loading the documentation 
#### find_swagger_documentation_for_request: 
##### Parameters:
- `search`: Search query describing desired API functionality 
##### Returns:
- Dictionary containing matching endpoint data or error message 
#### list_api_endpoints: 
##### Parameters:
- None 
##### Returns:
- List of available API endpoints 
#### get_api_request_data: 
##### Parameters:
- `path_key`: The path key in the format "METHOD /path" 
##### Returns:
- Dictionary containing detailed request information for the specified endpoint 
## Configuration:
- This tool requires specifying an OpenAI API key.

# Reflection Tool

The Reflection Tool provides functionality for an AI agent to reflect on its actions and learn from them. 
## Key Features
- Reflect on previous actions and outputs
- Learn from reflections and errors 
## Main Functions 
### Reflection
- reflect: Instruct the LLM to reflect on its actions and fix any errors 
### Learning
- learn: Process reflections or errors for learning and improvement 
## Usage Notes
- Used to enhance AI agent's performance through self-analysis
- Reflections are currently added to the context for future reference 
## Function Details 
### reflect: 
#### Parameters: None 
#### Returns:
- String containing the LLM's reflection on its previous actions 
### learn: 
#### Parameters: None 
#### Returns:
- String indicating the learning process has been completed 
## Future Enhancements
- Implementation of associative memory for storing and retrieving learned scenarios
- RAG database integration for more sophisticated learning and retrieval

# Rest Tool V2

The REST API Tool V2 provides functionality to interact with arbitrary REST API endpoints, allowing for various HTTP methods and authentication types. 
## Key Features
- Flexible authentication configuration
- Support for GET, POST, PUT, PATCH, and DELETE HTTP methods
- Header management
- Response processing for different content types 
## Main Functions 
### Authentication
- prepare_auth_config: Set up authentication for API requests
- add_request_header: Add custom headers to the request 
### HTTP Methods
- get_resource: Perform GET requests
- post_resource: Perform POST requests
- put_resource: Perform PUT requests
- patch_resource: Perform PATCH requests
- delete_resource: Perform DELETE requests 
### Debugging
- debug_request: Retrieve debug information about a configured request 
## Usage Notes
- Authentication must be configured before making authenticated requests
- Responses are processed based on content type (JSON, image, HTML, plain text, CSV, XML)
- JSON responses can be optionally returned as pandas DataFrames 
## Function Details 
### prepare_auth_config 
#### Parameters:
- `auth_type`: String specifying the type of authentication (basic, bearer, token, none)
- `username`: Optional username for basic auth
- `password`: Optional password for basic auth
- `token`: Optional token for bearer or token auth
- `token_name`: Optional name for the token (default: "Bearer") 
#### Returns:
- String identifier for the created auth configuration 
### get_resource 
#### Parameters:
- `url`: The URL of the resource to fetch
- `params`: Optional dictionary of query parameters
- `auth_config_var`: Optional identifier of a prepared auth configuration 
#### Returns:
- Processed response data 
### post_resource 
#### Parameters:
- `path`: The URL path for the POST request
- `content_type`: Content type of the request (default: "application/json")
- `data`: JSON string of data to send
- `auth_config_var`: Optional identifier of a prepared auth configuration 
#### Returns:
- Processed response data 
## Configuration
- This tool uses environment variables for sensitive information. Refer to ${KEY} syntax in the prepare_auth_config function for usage.

# Speech To Text

Here's the concise documentation for the provided "AI agent tool" code: The Speech to Text Tool provides functionality to convert speech to text using OpenAI's Whisper API. 
## Key Features
- Convert speech from microphone input to text
- Convert speech from audio files to text
- Playback audio files locally or to a file
- Extract audio segments from files 
## Main Functions 
### Speech to Text Conversion
- generate_text_from_microphone: Convert speech from microphone to text
- generate_text_from_file: Convert speech from an audio file to text 
### Audio Playback and Extraction
- local_playback_from_file: Play a segment of an audio file locally
- playback_from_file_to_file: Create an S3 file from an audio segment
- extract_from_file_to_file: Extract an audio segment and save to S3 
## Usage Notes
- Supports various audio file formats
- Can process specific segments of audio files
- Allows customization of transcription language 
## Function Details 
#### generate_text_from_file: 
##### Parameters:
- `file_name`: Path to the audio file
- `start_pos_in_secs`: Start position for transcription (optional)
- `end_pos_in_secs`: End position for transcription (optional)
- `language`: Language of the audio (default: "en")
- `page_length`: Maximum characters per line in output (default: 60)
- `response_format`: Format of the response (default: "text") 
##### Returns:
- Formatted string containing transcribed text 
#### local_playback_from_file: 
##### Parameters:
- `file_name`: Path to the audio file
- `start_pos_in_secs`: Start position for playback
- `end_pos_in_secs`: End position for playback
- `language`: Language of the audio (default: "en") 
##### Returns:
- None (plays audio segment) 
## Configuration:
- This tool requires specifying an OpenAI API key.

# File Download Tool

The File Download Tool provides functionality to download files and content from web URLs. 
## Key Features
- Download files from URLs and save them locally
- Retrieve file content directly from URLs
- Convert HTML content to plain text 
## Main Functions 
### File Download
- download_url_as_file: Download a file from a URL and save it locally
- download_file_content: Retrieve file content directly from a URL 
## Usage Notes
- No API key is required for basic usage
- HTML content is automatically converted to plain text 
## Function Details 
### download_url_as_file: 
#### Parameters:
- `url`: String representation of the file URL
- `file_name_hint`: Optional string to suggest a file name (default: "") 
#### Returns:
- String containing the saved file name or an error message 
### download_file_content: 
#### Parameters:
- `url`: String representation of the file URL
- `limit`: Integer to limit the amount of content returned (default: 4000) 
#### Returns:
- String containing the file content or an error message

# Nmap Tool

The Nmap Tool provides functionality to perform advanced network scans using Nmap. 
## Key Features
- Conduct port scans on specified targets
- Customize scan parameters including port range, scan type, and timing
- Perform OS detection and version scanning
- Execute Nmap scripts for additional information gathering
- Flexible output formats including normal, XML, and JSON 
## Main Functions 
### Network Scanning
- nmap_scan: Perform an advanced network scan on specified target using Nmap 
## Usage Notes
- Requires Nmap to be installed on the system
- Use with caution and only on networks you have permission to scan 
## Function Details 
### nmap_scan: 
#### Parameters:
- `target`: The IP address, hostname, or network range to scan
- `ports`: The range of ports to scan (default: '1-1000')
- `scan_type`: The type of scan to perform (default: '-sS' for SYN scan)
- `os_detection`: Enable OS detection (default: False)
- `version_scan`: Enable version scanning (default: False)
- `script_scan`: Specify Nmap scripts to run (default: None)
- `timing_template`: Set timing template (0-5, default: 3)
- `output_format`: Specify the output format ('normal', 'xml', or 'json', default: 'normal') 
#### Returns:
- A dictionary containing the scan information and results, structure varies based on output_format

# Matplotlibcharttool

The Matplotlib Chart Tool provides functionality to create various types of charts using Matplotlib. 
## Key Features
- Create scatter plots, bar charts, line charts, pie charts, and histograms
- Generate charts from DataFrame data
- Highly configurable chart options 
## Main Functions 
### Scatter Plot
- create_scatter_plot: Create a customizable scatter plot 
### Bar Chart
- create_bar_chart: Generate a configurable bar chart 
### Line Chart
- create_line_chart: Produce a customizable line chart 
### Pie Chart
- create_pie_chart: Create a configurable pie chart 
### Histogram
- create_histogram: Generate a customizable histogram 
### DataFrame Chart
- create_dataframe_chart: Create charts from DataFrame data 
## Usage Notes
- All functions return a dictionary containing a markdown-formatted image link
- Charts are saved as PNG files and uploaded to S3 
## Function Details 
### create_scatter_plot: 
#### Parameters:
- `x`: List of x-values
- `y`: List of y-values
- `title`: Title of the chart
- `xlabel`: Label for x-axis
- `ylabel`: Label for y-axis
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link 
### create_bar_chart: 
#### Parameters:
- `x`: List of x-values (categories for vertical bars, values for horizontal bars)
- `y`: List of y-values (values for vertical bars, categories for horizontal bars)
- `title`: Title of the chart
- `xlabel`: Label for x-axis
- `ylabel`: Label for y-axis
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link 
### create_line_chart: 
#### Parameters:
- `x`: List of x-values
- `y`: List of y-values or list of lists for multiple lines
- `title`: Title of the chart
- `xlabel`: Label for x-axis
- `ylabel`: Label for y-axis
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link 
### create_pie_chart: 
#### Parameters:
- `labels`: List of labels for pie chart sectors
- `values`: List of values corresponding to labels
- `title`: Title of the chart
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link 
### create_histogram: 
#### Parameters:
- `x`: List of values to bin
- `title`: Title of the chart
- `xlabel`: Label for x-axis
- `ylabel`: Label for y-axis
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link 
### create_dataframe_chart: 
#### Parameters:
- `dataframe_var`: Name of the DataFrame variable
- `title`: Title of the chart
- `xlabel`: Label for x-axis
- `ylabel`: Label for y-axis
- Additional optional parameters for customization 
#### Returns:
- Dictionary with markdown-formatted image link

# Zap Tool

The ZAP Tool provides functionality to perform security scans on web applications using OWASP ZAP (Zed Attack Proxy). 
## Key Features
- Perform security scans on specified web targets
- Retrieve high and medium risk security alerts 
## Main Functions 
### Security Scanning
- zap_scan: Initiate a security scan on a specified target URL 
### Alert Retrieval
- get_high_risk_alerts: Fetch high-risk security alerts
- get_medium_risk_alerts: Fetch medium-risk security alerts 
## Usage Notes
- Ensure ZAP is running and properly configured before using this tool
- The tool assumes ZAP is listening on a specified port 
## Function Details 
### zap_scan: 
#### Parameters:
- `target`: String URL of the web application to be scanned 
#### Returns:
- String containing a summary of scanned hosts and a JSON-formatted summary of security alerts 
### get_high_risk_alerts: 
#### Parameters:
- `count`: Optional integer specifying the number of alerts to retrieve (default: 20) 
#### Returns:
- JSON-formatted string of high-risk security alerts 
### get_medium_risk_alerts: 
#### Parameters:
- `count`: Optional integer specifying the number of alerts to retrieve (default: 20) 
#### Returns:
- JSON-formatted string of medium-risk security alerts 
## Configuration:
- This tool requires specifying an API key and ZAP port. The API key can be found in the ZAP application under Tools -> Options -> API Key. The ZAP port should be configured in Options -> Network -> Local Proxy.

# Memory Compression Tool

The Memory Compression Tool provides functionality to retrieve compressed memory data from a database. 
## Key Features
- Retrieve full data for a compressed message using its unique identifier 
## Main Functions 
### Data Retrieval
- retreive_full_data_for_compressed_message: Fetch the original content of a compressed message 
## Usage Notes
- This tool interacts with a database to retrieve compressed message data
- Compressed messages are identified by a unique compressed_id 
## Function Details 
### retreive_full_data_for_compressed_message: 
#### Parameters:
- `compressed_id`: String representing the unique identifier for the compressed message 
#### Returns:
- Optional[CompressedHistoryMessage]: The full message content if found, or None if not found 
## Configuration:
- This tool requires specifying a database configuration.

# Email Tool

The Basic Emailer Tool provides functionality to send emails using a built-in email system. 
## Key Features
- Send emails to specified recipients
- Send emails to the current user
- Support for plain text and Markdown formatted email bodies 
## Main Functions 
### Send Email
- send_email: Send an email to a specified recipient
- send_mail_to_current_user: Send an email to the current user 
## Usage Notes
- Email recipients must be on a whitelist (specified in EMAIL_WHITELIST environment variable)
- Supports Markdown formatting for email bodies 
## Function Details 
#### send_email: 
##### Parameters:
- `to`: Recipient email address (string)
- `subject`: Email subject (string)
- `body`: Email body content (string)
- `source_format`: Format of the body content, either 'text' or 'markdown' (string, default: 'markdown') 
##### Returns:
- Confirmation message as a string 
#### send_mail_to_current_user: 
##### Parameters:
- `subject`: Email subject (string)
- `body`: Email body content (string)
- `source_format`: Format of the body content, either 'text' or 'markdown' (string, default: 'markdown') 
##### Returns:
- Confirmation message as a string 
## Configuration:
- This tool requires setting the EMAIL_WHITELIST environment variable to a comma-separated list of allowed recipient email addresses.

# Snowflake Tool

The Snowflake Tool provides functionality to interact with Snowflake databases, execute SQL queries, and manage data using the Snowflake Connector. 
## Key Features
- Execute SQL queries on Snowflake databases
- List available databases in a Snowflake warehouse
- Upload dataframes to Snowflake tables 
## Main Functions 
### Database Operations
- list_databases: List all databases in the Snowflake warehouse
- run_snowflake_sql: Execute SQL commands on a specified Snowflake database and schema 
### Data Upload
- upload_dataframe_to_snowflake: Upload a pandas dataframe to a Snowflake table 
## Function Details 
### list_databases: 
#### Returns:
- List of all databases in the Snowflake warehouse 
### run_snowflake_sql: 
#### Parameters:
- `database`: String, name of the database to use
- `snowflake_schema`: String, name of the schema to use
- `sqlstring`: String, SQL query to execute 
#### Returns:
- Dictionary containing the query results as a dataframe preview 
### upload_dataframe_to_snowflake: 
#### Parameters:
- `dataframe_var`: String, variable name of the dataframe to upload
- `database`: String, name of the target database
- `snowflake_schema`: String, name of the target schema
- `create_table`: Boolean, whether to create or recreate the table (default: False)
- `table_name`: String, name of the target table
- `table_create_statement`: String, SQL statement to create the table (required if create_table is True) 
#### Returns:
- Dataframe preview of the upload operation results 
## Usage Notes
- The tool uses a context manager to handle Snowflake cursor creation and connection management
- Dataframes are converted to Parquet format for efficient uploading 
## Configuration
- This tool requires Snowflake account credentials including account name, username, password, and warehouse name.

# Gmail Tool

The Gmail API Tool provides functionality to interact with Gmail, allowing users to search for emails, retrieve email details, and send emails. 
## Key Features
- Search for emails using Gmail API advanced search syntax
- Retrieve detailed information about specific emails
- Send emails with plain text or markdown content, optionally including images 
## Main Functions 
### Email Search
- search_for_emails: Search for email messages using Gmail API search syntax 
### Email Retrieval
- get_email_details: Get detailed information about a specific email message 
### Email Sending
- send_email: Send an email message with various content options 
## Function Details 
### search_for_emails: 
#### Parameters:
- `q`: String containing Gmail API advanced search syntax
- `number_of_results`: Integer specifying the maximum number of results to return (default: 10) 
#### Returns:
- String containing formatted information about the searched emails 
### get_email_details: 
#### Parameters:
- `email_id`: String representing the unique identifier of the email
- `thread_id`: String representing the thread identifier of the email 
#### Returns:
- String containing the plain text content of the email body 
### send_email: 
#### Parameters:
- `to`: String containing the recipient's email address
- `subject`: String specifying the email subject
- `body_plain_text`: Optional string containing the email body in plain text
- `body_markdown`: Optional string containing the email body in markdown format
- `image_url`: Optional string specifying the URL of an image to include in the email 
#### Returns:
- String confirming the email was sent, including the message ID 
## Configuration:
- This tool requires Google OAuth2 authentication. Users need to provide their Google API credentials and go through the OAuth2 flow to grant access to their Gmail account.

# Sms Tool

The SMS Tool provides functionality to send SMS messages via email using various cellular service providers' SMS gateways. 
## Key Features
- Send SMS messages through email to supported carriers 
## Main Functions 
### SMS Sending
- send_sms_via_email: Send an SMS message to a specified phone number through email 
## Usage Notes
- Supports multiple carriers including T-Mobile, AT&T, Verizon, Claro, Sprint, and SprintPCS
- Carrier must be specified manually 
## Function Details 
#### send_sms_via_email: 
##### Parameters:
- `phone_number`: 10-digit phone number of the recipient
- `carrier`: Name of the cellular service provider (default: "tmobile")
- `subject`: Subject of the SMS message
- `message`: Content of the SMS message
- `smtp_server`: SMTP server address (default: "smtp.gmail.com")
- `smtp_port`: SMTP port number (default: 587) 
##### Returns:
- JSON object with status ("success" or "error") and a message 
## Configuration:
- This tool requires specifying sender email credentials (email address and password) for authentication.

# Rag Tool

The RAG Tool provides functionality for Retrieval-Augmented Generation tasks using pgvector for storage and embedding. 
## Key Features
- Add content from various sources to the index
- Perform semantic search on the indexed content 
## Main Functions 
### Content Indexing
- add_file_to_index: Upload a file and add its content to the index
- add_url_to_index: Download file from a URL and add its content to the index
- add_dataframe_to_index: Add content of a dataframe or file to the index
- add_website_to_index: Scrape a webpage and add its content to the index 
### Semantic Search
- search_index: Search the index using semantic search 
## Usage Notes
- Supports various file formats including CSV, Excel, PDF, JSON, and text files
- Uses OpenAI embeddings for semantic representation of content 
## Function Details 
#### add_file_to_index: 
##### Parameters:
- `file_name`: String representing the path to the file 
##### Returns:
- Dictionary with status and message about the indexing process 
#### add_url_to_index: 
##### Parameters:
- `url`: String representing the URL of the file to download and index 
##### Returns:
- Dictionary with status and message about the indexing process 
#### add_dataframe_to_index: 
##### Parameters:
- `data_source`: String representing the path to the file or dataframe
- `file_format`: String specifying the file format (default: "infer")
- `skip_rows`: Integer specifying the number of rows to skip (default: 0)
- `cleanup_col_names`: Boolean to clean up column names (default: True) 
##### Returns:
- Dictionary with status and message about the indexing process 
#### add_website_to_index: 
##### Parameters:
- `url`: String representing the URL of the webpage to scrape and index 
##### Returns:
- Dictionary with status and message about the indexing process 
#### search_index: 
##### Parameters:
- `query`: String representing the search query
- `num_results`: Integer specifying the number of results to return (default: 5) 
##### Returns:
- Dictionary with status and list of search results 
## Configuration:
- This tool requires specifying a database configuration.
- OpenAI API key is required for generating embeddings.

# Read File

The Read File Tool provides functionality to read, save, list, and extract content from various file types. 
## Key Features
- Read contents of different file types including Excel, COBOL, PDF, and more
- Save text content to files
- Create directories
- List files in the filesystem 
## Main Functions 
### File Reading
- read_file: Read and return contents of a given file 
### File Saving
- save_file: Save text content to a file
- save_pdf_file: Convert and save content as a PDF file 
### File System Operations
- mkdir: Create a new directory
- list_filesystem_files: List files in a specified directory 
## Usage Notes
- Handles various file types including HTTP URLs, Excel, COBOL, PDF, and others
- Supports different encodings for file reading 
## Function Details 
### read_file: 
#### Parameters:
- `file_name`: String path to the file to be read 
#### Returns:
- String content of the file 
### save_file: 
#### Parameters:
- `filename`: String name for the file to be saved
- `content`: String content to be written to the file 
#### Returns:
- Confirmation message 
### save_pdf_file: 
#### Parameters:
- `filename`: String name for the PDF file
- `content`: String content to be converted to PDF
- `source_format`: String format of the source content (default: "markdown") 
#### Returns:
- Download link for the saved PDF file 
### mkdir: 
#### Parameters:
- `path`: String path for the new directory 
#### Returns:
- Confirmation message 
### list_filesystem_files: 
#### Parameters:
- `folder`: String path to the directory to list (default: ".") 
#### Returns:
- List of tuples containing filenames and their sizes

# Jira Tool

The JIRA Tool provides functionality to interact with JIRA issues and projects using the JIRA API. 
## Key Features
- Create JIRA tickets in specified projects
- Search for JIRA issues using JQL queries 
## Main Functions 
### JIRA Ticket Creation
- create_jira_ticket: Create a new JIRA ticket in a specified project 
### JIRA Issue Search
- search_jira_issues: Search for JIRA issues using JQL and return results as a dataframe preview 
## Usage Notes
- Requires JIRA authentication credentials
- Interacts with JIRA projects and issues 
## Function Details 
### create_jira_ticket: 
#### Parameters:
- `project_key`: String representing the JIRA project key
- `summary`: String for the ticket summary
- `description`: String for the ticket description
- `issue_type`: String specifying the issue type (default: "Task") 
#### Returns:
- JSON object with status, message, issue key, and issue link 
### search_jira_issues: 
#### Parameters:
- `jql`: String containing the JQL query
- `fields`: String of comma-separated field names to retrieve (default: "key,summary,description,priority,project,created,updated,reporter,assignee")
- `preview_results`: Integer specifying the number of results to preview (default: 20) 
#### Returns:
- Dataframe preview of the search results 
## Configuration:
- This tool requires JIRA authentication credentials including username, personal access token, and JIRA URL.

# Google docs Tool

The Google Docs Tool provides functionality to interact with Google Docs, Sheets, and Slides using the Google Drive API. 
## Key Features
- List available Google Drives
- Search for documents in Google Drive
- Download content from Google Docs, Sheets, and Slides 
## Main Functions 
### Drive Management
- list_drives: List the available Google Drives 
### Document Search
- search_for_docs: Search for documents in Google Drive based on name 
### Document Download
- download_doc: Download content from a Google Doc, Sheet, or Slide 
## Usage Notes
- This tool requires OAuth 2.0 authentication with Google
- Document identification can be done using document ID, name, or link 
## Function Details 
### list_drives: 
#### Returns:
- JSON string containing a list of available drives with their names and IDs 
### search_for_docs: 
#### Parameters:
- `name_search`: String to search for in document names
- `number_of_results`: Number of results to return (default: 5) 
#### Returns:
- JSON string containing a list of matching documents with their IDs, names, and web view links 
### download_doc: 
#### Parameters:
- `doc_id`: ID of the document (optional)
- `doc_name`: Name of the document (optional)
- `doc_link`: Web link to the document (optional) 
#### Returns:
- Plain text content of the document or a preview of spreadsheet data 
## Configuration:
- This tool requires setting up OAuth 2.0 credentials for Google API access.
- Environment variables GDOCS_CLIENT_ID and GDOCS_CLIENT_SECRET must be set with the appropriate OAuth client credentials.

# Yt Transcription Tool

YouTube Transcription Tool The YouTube Transcription Tool provides functionality to transcribe YouTube videos and add them to a RAG (Retrieval-Augmented Generation) database, as well as search through stored transcriptions. 
## Key Features
- Transcribe YouTube videos and store the transcriptions
- Search through stored transcriptions using semantic similarity 
## Main Functions 
### Transcription
- transcribe_youtube_video: Download a YouTube video's audio, transcribe it, and add the transcription to the RAG database 
### Search
- search_transcriptions: Search for relevant transcriptions based on a query 
## Function Details 
#### transcribe_youtube_video: 
##### Parameters:
- `youtube_url`: String representation of the YouTube video URL 
##### Returns:
- JSON object with status and message indicating success or failure of the transcription process 
#### search_transcriptions: 
##### Parameters:
- `query`: String representation of the search query
- `num_results`: Integer specifying the number of results to return (default: 5) 
##### Returns:
- JSON object with status and results, where results is a list of relevant transcriptions including video ID, title, similarity score, content chunk, and YouTube link 
## Usage Notes
- Transcriptions are split into chunks and stored with embeddings for efficient semantic search
- The tool handles YouTube URL parsing to extract video IDs
- Temporary audio files are cleaned up after transcription 
## Configuration
- This tool requires specifying a database configuration.
- An OpenAI API key is required for transcription and embedding generation.

# Zyte Screenshot

Zyte Screenshot Tool The Zyte Screenshot Tool provides functionality to capture screenshots of web pages using the Zyte.com service. 
## Key Features
- Capture screenshots of web pages 
## Main Functions 
### Web Screenshots
- get_page_screenshot: Capture a screenshot of a specified web page 
## Usage Notes
- This tool uses Zyte.com's API to render and capture web page screenshots 
## Function Details 
### get_page_screenshot: 
#### Parameters:
- `url`: String representation of the web page URL to capture 
#### Returns:
- Dictionary containing the processed image data of the captured screenshot 
## Configuration:
- This tool requires authentication. Ensure that the necessary environment variables for Zyte API credentials are set.

# Dynamic Tool Builder

Here's the concise documentation for the DynamicToolBuilder code: The Dynamic Tool Builder provides functionality to create and manage dynamic tools within the system. 
## Key Features
- Create new tools dynamically
- View details of created tools 
## Main Functions 
### Tool Creation
- create_dynamic_tool: Dynamically create and register a new tool 
### Tool Inspection
- view_created_tool: Retrieve and display details of a created tool 
## Usage Notes
- Tools are created and registered dynamically at runtime
- Created tools can be inspected using their unique identifiers 
## Function Details 
#### create_dynamic_tool: 
##### Parameters:
- `name`: String representing the name of the tool class
- `id`: String representing the unique identifier for the tool
- `source_code`: String containing the complete source code of the tool class 
##### Returns:
- Dictionary with status and message about the tool creation process 
#### view_created_tool: 
##### Parameters:
- `id`: String representing the unique identifier of the tool to view 
##### Returns:
- Dictionary containing the tool's attributes and methods, including source code and documentation 
## Configuration:
- This tool requires an OpenAI API key for certain functionalities.

# Imap Tool

The IMAP Tool provides functionality to send and retrieve Gmail messages using IMAP/SMTP protocols. 
## Key Features
- Send emails via Gmail
- Retrieve emails from Gmail inbox 
## Main Functions 
### Send Email
- send_email: Send an email message through Gmail 
### Retrieve Emails
- retrieve_emails: Fetch emails from Gmail inbox based on specified criteria 
## Usage Notes
- Requires Gmail account credentials (email address and app password)
- Uses IMAP for email retrieval and SMTP for sending emails 
## Function Details 
### send_email: 
#### Parameters:
- `to`: Recipient's email address
- `subject`: Email subject
- `body`: Email body content 
#### Returns:
- String confirming email sent or error message 
### retrieve_emails: 
#### Parameters:
- `limit`: Maximum number of emails to retrieve (default: 5)
- `search_criteria`: IMAP search criteria (optional) 
#### Returns:
- List of dictionaries, each containing email details (subject, sender, date, body) 
## Configuration:
- This tool requires Gmail account credentials (email address and app password) for authentication.

# Git Tool

The Git Tool provides functionality to interact with GitHub repositories and perform various Git operations. 
## Key Features
- Search GitHub repositories
- Create and manage issues
- Create and manage pull requests
- Manipulate repository contents
- Manage user and repository information 
## Main Functions 
### Repository Search
- search_repositories: Search for GitHub repositories based on various criteria 
### Issue Management
- create_github_issue: Create a new issue in a GitHub repository
- get_github_issues: Retrieve a list of issues for a repository 
### Pull Request Management
- create_pull_request: Create a new pull request
- get_pull_requests: Get a list of pull requests for a repository
- list_repository_pull_requests: List pull requests for a specific repository 
### Repository Management
- get_repository_contents: Retrieve contents of a repository
- create_repository: Create a new repository
- delete_repository: Delete an existing repository 
### User Management
- get_user_info: Get information about a GitHub user
- list_user_repositories: List repositories for a user 
### Commenting
- add_comment_to_issue: Add a comment to an issue 
## Function Details 
#### search_repositories: 
##### Parameters:
- `query`: Search keywords
- `language`: Filter repositories by programming language (optional)
- `sort`: Criteria to sort the results (default: 'stars')
- `order`: Order of the results (default: 'desc') 
##### Returns:
- List of dictionaries, each representing a repository 
#### create_github_issue: 
##### Parameters:
- `repo_owner`: The owner of the repository
- `repo_name`: The name of the repository
- `title`: The title of the issue
- `body`: The body text of the issue
- `labels`: A list of labels to apply to the issue (optional) 
##### Returns:
- Dictionary containing the created issue data or an error message 
#### get_pull_requests: 
##### Parameters:
- `repo_owner`: Repository owner
- `repo_name`: Repository name
- `state`: State of pull requests to return (default: 'open') 
##### Returns:
- List of pull requests 
## Configuration:
- This tool requires specifying a GitHub API key for authentication.

# Text To Speech Tool

The Text-to-Speech Tool provides functionality to convert text into speech using OpenAI's Text-to-Speech API and Replicate's Bark model. 
## Key Features
- Generate speech from text using OpenAI's TTS API
- Create speech files and save them to S3
- Generate speech using the Bark model via Replicate API
- Ability to pause execution 
## Main Functions 
### Speech Generation
- generate_speech_file_from_text: Convert text to speech and save as an audio file
- bark_generate_speech_from_text: Generate speech using the Bark model 
### Utility
- sleep_for: Pause execution for a specified duration 
## Usage Notes
- The tool supports various voices for speech generation
- Audio files are saved in MP3 format 
## Function Details 
#### generate_speech_file_from_text: 
##### Parameters:
- `voice`: String specifying the voice to use (options: alloy, echo, fable, onyx, nova, shimmer)
- `text`: String containing the text to be converted to speech 
##### Returns:
- JSON string with the audio file URL and content type 
#### bark_generate_speech_from_text: 
##### Parameters:
- `text`: String containing the text to be converted to speech
- `voice`: Optional string specifying a voice identifier 
##### Returns:
- JSON string with the audio URL and content type 
#### sleep_for: 
##### Parameters:
- `seconds`: Number of seconds to pause execution 
## Configuration
- This tool requires an OpenAI API key and a Replicate API token.

