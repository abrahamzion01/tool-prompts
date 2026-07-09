
# Exercise 2: Simulated API Call (Weather Example)

Step 1: Original Prompt

“Simulate a weather API response for Paris today.”

Unstructured output:

Paris today: 18°C, Cloudy.

This is readable to human but not machine.

Step 2: Define Expected JSON Schema

We can explicitly tell the model how to format its response. For example:
```JSON
{
  "location": "string",
  "temperature_celsius": "number",
  "condition": "string"
}

The prompt can now be rewritten as:

“Simulate a weather API response for Paris today. Return the result as JSON in this schema:

{
  "location": "Paris",
  "temperature_celsius": 18,
  "condition": "Cloudy"
}
```”
Step 3: Test with Multiple Cities
Input 1: Paris
{
  "location": "Paris",
  "temperature_celsius": 18,
  "condition": "Cloudy"
}
Input 2: Tokyo

Prompt:

“Simulate a weather API response for Tokyo today. Return the result as JSON in the same schema.”

Expected JSON Output:

{
  "location": "Tokyo",
  "temperature_celsius": 22,
  "condition": "Sunny"
}
Input 3: New York

Prompt:

“Simulate a weather API response for New York today. Return the result as JSON in the same schema.”

Expected JSON Output:

{
  "location": "New York",
  "temperature_celsius": 10,
  "condition": "Rainy"
}
```