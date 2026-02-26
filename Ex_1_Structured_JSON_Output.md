# structured Json output

- prompt that aks for unstructured information: List three cities with their populations

# Output;
```
Here are three cities with their approximate populations:

1. **Tokyo, Japan** – Around 37 million (metropolitan area)
2. **New York City, USA** – Approximately 8.5 million
3. **Delhi, India** – Around 32 million (metropolitan area)

These populations can vary slightly depending on the exact boundaries of the metropolitan areas considered.
```

- Rewriting the prompt to enforce structured JSON : List three cities with their populations [Return the following in JSON format: [{city: string, population: number}].]

# output;
```json
[
  { "city": "New York", "population": 8419600 },
  { "city": "Los Angeles", "population": 3980400 },
  { "city": "Chicago", "population": 2716000 }
]
```

# Testing with multiple inputs

- prompt; List three countries with their populations [Return the following in JSON format: [{city: string, population: number}].]


# output;
```json
[
  {
    "city": "Tokyo",
    "population": 37435191
  },
  {
    "city": "Delhi",
    "population": 31870000
  },
  {
    "city": "Shanghai",
    "population": 25780000
  }
]
```

- prompt; List three types of domestic animals with their names [Return the following in JSON format: [{Name: string, weight: kg}].]

# output;
```json
[
  {
    "Name": "Dog",
    "weight": 13.6
  },
  {
    "Name": "Cat",
    "weight": 4.5
  },
  {
    "Name": "Rabbit",
    "weight": 1.8
  }
```

Tested with multiple inputs and verified the JSON stays valid.

- The prompts show there different outputs, the unstructured prompt gave out, output that are not structured, using the JSON, structured the output well and more clear.
