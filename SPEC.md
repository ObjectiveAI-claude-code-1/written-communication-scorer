Create a scalar function that scores the written communication quality of YC application text responses.

Input schema:
- type: object with a single 'text' field of type string
- The text field contains concatenated written responses from a YC application

This is a scalar function that returns a score from 0 to 1.

Evaluate the written communication across these dimensions:
1. Clarity of Thought - precision of language, logical structure, economy of expression
2. Appropriate Length - every sentence adds value, no repetition, feels complete without padding
3. Originality of Expression - specific facts rather than vague claims, personal voice, novel analogies, avoidance of clichés
4. Internal Consistency - consistent voice across fields, consistent vision, no contradictions

The function should have 4 tasks, one for each dimension. Each task should use a vector.completion with binary HIGH/LOW responses and return the probability of HIGH.

IMPORTANT: Use simple input expressions like {"$jmespath": "input.text"} to pass the text to tasks.