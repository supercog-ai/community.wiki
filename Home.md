# Getting Started with Supercog AI

> ⭐️ Join us on [Slack](https://join.slack.com/t/supercogcommunity/shared_invite/zt-2yl712mdf-H2s6KuwTZ7eDY~WU_ZfDrA) or visit the [Forum](https://github.com/supercog-ai/community/discussions) to connect with the team

Supercog is a no-code platform for building and running AI agents to make you and your team more efficient at work.

Just a few of the things you can do with the platform:
* Send your AI bot to take notes at a meeting, storing and remembering a summary afterwards
* Have your AI assistant prepare call notes before you meet with someone
* Load up docs and other knowledge into long term memory  - your AI assistant never forgets
* Connect your AI assistants to Salesforce, Github, JIRA and more systems to get data in real-time
* Access any agent right from Slack

(Read [What can I do with Supercog?](./Building-with-Supercog) for background info on what Supercog can help with.)

An agent is composed of these basic parts:

1. The LLM model powering the agent. You can choose amongst many different LLMs, including GPT3/4/4o/4o-mini, Claude, and LLama3.x. See our [models page](./LLM-Models) for descriptions of available models.

(You can use GPT-4o-mini with the free tier. To avoid bankrupting our startup you will need to provide our own **API Key** to use other models. Visit the [Settings page](https://app.supercog.ai/settings/) to set your API key using the appropriate [Env Var](https://github.com/supercog-ai/community/wiki/Agent-Tools#environment-variables).


2. The **Agent Instructions** describe the work that you would like the agent to perform. If you just want to experiment it is not necessary to write any instructions. But when you want to devote your agent to a specific task, then you will want to explain that task in the instructions.

3. The enabled [tools](./Agent-Tools). You enable agents to perform work by giving them **tools**. Without any tools an agent is limited to the capabilities of the underlying LLM. 

## _My Supercog_ is YOUR assistant

The built-in _My Supercog_ agent is available any time as your personal assistant (both in Slack and on the web). It can connect to your calendar, email, and docs, and help you find information quickly and stay on track. Send your assistant to meetings to record the minutes and then keep those notes in its long term memory. I use mine to:

- Keep my meeting notes
- Answer questions from all the docs I have spread around
- Answer questions from any Slack channels that I've joined
- Pull information from my Email
- Scan or create new issues in Github

_My Supercog_ can enable the use of any tool available in the system, just ask it do so:

- Read text from images, or generate new images
- Convert text to audio or vice versa
- Search for information on the web (including LinkedIn)
- Read and write all sorts of file types

# Example: the Weather Agent

1. From the [Home page](https://app.supercog.ai/home), click _Create Your Own Agent_, then _Create Agent_. 
2. Name your agent something like "Scott's Weather Agent", and click **Save**.
3. Now in the chat box (at lower right), ask a question: "What is the weather like today in Berkeley, CA?" and press `<enter>`.
<img width="536" alt="Screenshot 2024-07-24 at 3 16 57 PM" src="https://github.com/user-attachments/assets/cafc107e-d15f-4806-b742-a3da7f1554fd">

4. Your agent will answer like this:
`I don't have real-time access to current weather data. `
5. Now click the <img width="95" alt="add_tool_button" src="https://github.com/user-attachments/assets/833a3293-9371-474a-9753-c00ca97a9bf0">
button. Open the **Live Info** section, find the _Weather Tool_ and click Add->Add Tool.
<img width="626" alt="tools_window" src="https://github.com/user-attachments/assets/79dfbb3c-02d7-40b4-b3ce-34ec39623a02">

6. In the chat box, press the up-arrow key to retrieve your question, and press `<enter>` to ask it again.
7. Your agent should respond with an accurate weather report.

## Using authenticated tools

There are lots of tools which any agent can "just use". But agents get really powerful when they have authenticated access to your real work systems.

To use a tool like the _Salesforce tool_ to connect to Salesforce, go to the **Connections** page:

<img width="650" alt="connections" src="https://github.com/user-attachments/assets/67408c51-3dc3-4b27-9b85-4ededc4b7c7c">

On this page you can create a secure connection to a variety of systems. Select the system type in the drop-down menu
and click **Add**. In the popup box name your connection, and then add your system key, or click _Connect_ if the system uses _Oauth_ for authentication.

<img width="628" alt="Screenshot 2024-07-24 at 4 49 12 PM" src="https://github.com/user-attachments/assets/61e7096a-0958-4ea4-afca-24e4a442abbb">

Click the **Save** button to save your new connection. By default all Connections are private. But if you toggle _Shared Connection_ then anyone else on your team can re-use that Connection in their agent.

Once you have created a connection, then it will appear in the drop-down next to the tool in the _Add Tool_ popup window.

## Next Steps


Now that you understand the Supercog basics, you can learn more if you wish:

* Learn more about [Tools & Connections](./Agent-Tools)
* See tips on how to [build agents](./Building-Agents) effectively
* Learn about [Triggers](./triggers) for activating your agents automatically.
* Support for different [LLM models](./LLM-Models)
* Examples of more [complex agents](./Example-Agents)
* Understanding [token usage](./Token-Usage)



