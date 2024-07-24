# Getting started with Supercog

Supercog _agents_ are semi-autonomous programs that follow simple English instructions. Each agent is powered by a Large Language Model which gives it the ability to understand language, make plans and execute tasks.

An agent is composed of these basic parts:

1. The LLM model powering the agent. You can choose amongst many different LLMs, including GPT3/4/4o/4o-mini, Claude, and LLama3.x. See our [models page](./models) for descriptions of available models.

You will need to provide our own **API Key** to enable the LLM. Visit the [Settings page](https://app.supercog.ai/settings/) to set your API key.

2. The **Agent Instructions** describe the work that you would like the agent to perform. If you just want to experiment it is not necessary to write any instructions. But when you want to devote your agent to a specific task, then you will want to explain that task in the instructions.

3. The enabled [tools](./tools). You enable agents to perform work by giving them **tools**. Without any tools an agent is limited to answering questions based on the training data for the underlying LLM. 

# Example: the Weather Agent

1. From the [Home page](https://app.supercog.ai/agents), click _New Agent_, then _Create Agent_. 
2. Name your agent like "Scott's Weather Agent", and click **Save**.
3. Now in the chat box (at lower right), ask a question: "What is the weather like today in Berkeley, CA?"
4. Your agent will answer like this:
`I don't have real-time access to current weather data. `
5. Now click the **Add Tool** button. Open the **Live Info** section, find the _Weather Tool_ and click Add->Add Tool.
6. In the chat box, press the up-arrow key to retrieve your question, and press <Enter> to ask it again.
7. Your agent should respond with an accurate weather report.

