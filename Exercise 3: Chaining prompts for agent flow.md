
# Exercise 3: Chaining Prompts for Agent Flow
Step 1: Ask for User Query

Prompt:

“Please enter your weather query. For example: ‘What’s the temperature in Paris today?’”

Example User Input:

What’s the temperature in Tokyo today?

Output (captured as user query):

{
  "user_query": "What’s the temperature in Tokyo today?"
}
Step 2: Simulate Weather API Call

Here we take the user query and simulate fetching data from a weather API. The simulated API always returns structured JSON.

Prompt:

“Simulate a weather API response based on the user query. Return JSON in this schema:
```JSON
{
  "location": "string",
  "temperature_celsius": number,
  "condition": "string"
}

Use the city mentioned in the user query.”

Example Output for “Tokyo”:

{
  "location": "Tokyo",
  "temperature_celsius": 22,
  "condition": "Sunny"
}
Step 3: Format Final Answer Back to the User

We convert the structured API data into a friendly message for the user.

Prompt:

“Take the JSON weather response and format it into a readable answer for the user.”

Input JSON:

{
  "location": "Tokyo",
  "temperature_celsius": 22,
  "condition": "Sunny"
}

Formatted Output to User:

The current weather in Tokyo is Sunny with a temperature of 22°C.

Chained Process Summary

Step	Purpose	Input	Output

1	Capture user query	User text	{ "user_query": "..."}

2	Simulate weather API	User query	Structured JSON: { "location": ..., "temperature_celsius": ..., "condition": ...}

3	Format for user	API JSON	Human-readable answer

This workflow ensures:

Step 2 always produces valid JSON.

Step 3 converts it back into a friendly message.




