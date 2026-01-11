# ✅ Lesson 01 — REST API Basics

Module: 03 — REST APIs Deep Dive

# 🎯 Lesson Objective

You will understand:

- What REST (Representational State Transfer) stands for
- The 6 Guiding Constraints of REST
- Resources and URI design
- Statelessness in REST

# 📝 Text Mode (Full Explanation)

What is REST?

- An architectural style for designing networked applications. It relies on a stateless, client-server, cacheable communications protocol -- the HTTP protocol.

Key Constraints

1.  **Client-Server**: Separation of concerns. UI (Client) is separate from Data Storage (Server).
2.  **Stateless**: Each request from client to server must contain all of the information necessary to understand the request. The server stores no session state about the client.
3.  **Cacheable**: Responses must define themselves as cacheable or not to improve performance.
4.  **Uniform Interface**: Standardized way to communicate (URIs, HTTP Methods).
5.  **Layered System**: Client doesn't know if it's connected directly to the end server or an intermediary (load balancer).
6.  **Code on Demand** (Optional): Server can send executable code (JS) to client.

Resources

- Everything in REST is a **Resource**.
- Identified by **URIs** (Uniform Resource Identifiers).
- Example: `https://api.example.com/customers/123/orders`

# 🧪 Mini Code Challenge

Design a URI structure for a Blog API:
- Get all posts
- Get a specific post
- Get all comments for a specific post
- Delete a specific comment

# 📝 Assignment

Critique this URI: `POST /createNewUser`
- Is it RESTful?
- How would you rewrite it to be RESTful? (Hint: Use nouns, not verbs).

# ❓ Quick Quiz

- What does "Stateless" mean in REST?
- True or False: In REST, URIs should contain verbs (e.g., /getUser).
- What is the most common format for REST API responses?

# 🤖 AI Tutor Prompts

"Explain the concept of 'Stateless' in REST using a vending machine analogy."

# 💡 Lightbulb Reflection

If the server doesn't store session state (Stateless), how do we stay logged in? (Hint: Tokens sent with every request).

# 🎯 Interview Prep

"What makes an API 'RESTful'?"

# 🔗 Official References

- https://restfulapi.net/
- https://www.redhat.com/en/topics/api/what-is-rest-api
