# ✅ Lesson 02 — JSON Request and Response Structure

Module: 03 — REST APIs Deep Dive

# 🎯 Lesson Objective

You will understand:

- JSON (JavaScript Object Notation) syntax
- Objects `{}` vs Arrays `[]`
- Key-Value pairs
- Nested structures
- Common data types in JSON (String, Number, Boolean, Null)

# 📝 Text Mode (Full Explanation)

JSON Overview

- Lightweight data-interchange format.
- Easy for humans to read/write, easy for machines to parse/generate.

Syntax Rules

- Data is in name/value pairs: `"name": "John"`
- Data is separated by commas.
- Curly braces hold objects.
- Square brackets hold arrays.
- Keys must be strings in double quotes.

Example

```json
{
  "id": 101,
  "name": "Playwright User",
  "is_active": true,
  "roles": ["admin", "editor"],
  "address": {
    "street": "123 Test Lane",
    "city": "Automate City"
  },
  "last_login": null
}
```

# 🧪 Mini Code Challenge

Write a JSON object representing a "Book":
- Title (String)
- Author (Object with First/Last name)
- Price (Number)
- Available (Boolean)
- Genres (Array of Strings)

# 📝 Assignment

Find a syntax error in this JSON:
```json
{
  'name': "Jane",
  "age": 25,
  "city": "New York"
}
```
(Hint: Look at the quotes on the key).

# ❓ Quick Quiz

- Can a JSON key be a number?
- How do you represent a null value in JSON?
- What is the MIME type for JSON? (`application/json`)

# 🤖 AI Tutor Prompts

"Convert this XML snippet to JSON format..."

# 💡 Lightbulb Reflection

Why did JSON replace XML as the de-facto standard for web APIs? (Think about size and parsing in JavaScript).

# 🎯 Interview Prep

"Parse a JSON string in JavaScript/TypeScript and access a nested property."

# 🔗 Official References

- https://www.json.org/json-en.html
- https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON
