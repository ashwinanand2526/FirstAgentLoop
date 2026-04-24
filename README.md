# FirstAgentLoop
FirstAgentLoop: Is a ReAct-style agentic loop

1. Takes a natural language user query
2. Sends it to Gemini LLM with a system prompt that defines available tools
3. Parses the LLM's JSON response to decide: "use a tool" or "give a final answer"
4. Executes tools iteratively until the agent arrives at an answer.
