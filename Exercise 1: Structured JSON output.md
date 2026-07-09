# Write a prompt that asks for unstructured information (e.g., “List three cities with their populations.”).

answer:
1. New York: 8.5 million
2. Los Angeles: 4 million
3. Chicago: 2.7 million

# 2: Structured JSON Prompt

We can rewrite the prompt to force JSON output:

"Return the following in JSON format: [{city: string, population: number}]. List three cities with their populations."

A clearer variation:

"List three cities with their populations. Format the output as JSON like this:
```JSON
[
  {"city": "CityName", "population": Number},
  {"city": "CityName", "population": Number},
  {"city": "CityName", "population": Number}
]
```

This ensures the model outputs valid JSON that can be parsed automatically.

Step 3: Test with Multiple Inputs
Input Example 1:

"List three European cities with their populations in JSON format."

Expected JSON Output:
```JSON
[
  {"city": "Paris", "population": 2148327},
  {"city": "Berlin", "population": 3769000},
  {"city": "Rome", "population": 2873000}
]
```
Input Example 2:

"List three Asian cities with populations in JSON format."

Expected JSON Output:

```JSON
[
  {"city": "Tokyo", "population": 13929286},
  {"city": "Shanghai", "population": 24183300},
  {"city": "Mumbai", "population": 12442373}
]
```

