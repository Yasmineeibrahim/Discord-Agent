## 1. Chunking Method

I used RecursiveCharacterTextSplitter with a chunk size of 800 characters and an overlap of 150 characters.

This method splits documents at headings, paragraphs, newlines and spaces before splitting individual characters. The overlap helps preserve context between consecutive chunks.

The original dataset contains 14 Activities guides and 4 Tutorials, producing 278 chunks before adding the supplementary Gateway documents.

## 2. Chunk Cleaning

The MDX files are cleaned using regular expressions before embedding.

- YAML frontmatter is removed because it contains unnecessary metadata.
- Import lines are removed to reduce rendering-related noise.
- Markdown links and image references are replaced with their descriptive text.
- MDX component tags such as Card, Note and Tabs are removed while keeping their inner text.
- Extra blank lines are normalized.

Code examples are generally preserved because they contain useful technical information. Each document also retains its original source path.

The cleaning method is regex-based, so it does not handle every possible MDX component or distinguish imports inside code blocks.

## 3. Embedding Model

I used sentence-transformers/all-MiniLM-L6-v2 through HuggingFaceEmbeddings.

The model generates 384-dimensional vectors. I selected it because it is lightweight, fast, free and suitable for semantic text retrieval without requiring a separate API key.

The embeddings are normalized to support cosine-based retrieval.

## 4. Vector Database

I used ChromaDB with cosine distance and a collection named discord_docs.

Cosine distance measures the difference in direction between two vectors. A smaller distance indicates greater semantic similarity.

The search tool retrieves the five closest document chunks and returns their content and source paths.

The main dataset was collected from:

- developers/activities/**/*.mdx
- developers/tutorials/*.mdx

Two additional documents were included:

- developers/events/gateway.mdx
- developers/topics/opcodes-and-status-codes.mdx

These were added because the required Invalid Shard question is outside the original Activities and Tutorials dataset.

A direct retrieval test for "Discord Activity Content Security Policy" returned:

- how-activities-work.mdx — distance: 0.4091205
- development-guides.mdx — distance: 0.4098176

## 5. Sample Questions and Retrieved Context

### Question 1: Content Security Policy

My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?

Retrieved context:

- activities/development-guides/local-development.mdx
- activities/development-guides/networking.mdx

The retrieved documents explain that Discord Activities are sandboxed through a Discord proxy. External endpoints require URL mappings. The documentation also describes the patchUrlMappings helper and how it modifies browser networking functions.

### Question 2: Invalid Shard

What is the Gateway Close Event code for Invalid Shard, and can you reconnect?

Retrieved context:

- topics/opcodes-and-status-codes.mdx

The retrieved documentation contains the Gateway Close Event code 4010, Invalid Shard, with reconnect set to false.

### Question 3: Current Date

What's today's date?

No vector database retrieval was required.

The time tool returned:

2026-12-10 15:18:04 EET

### Question 4: Linked Roles

What are Linked Roles in Discord?

Retrieved context:

- tutorials/configuring-app-metadata-for-linked-roles.mdx

The documentation explains that Linked Roles require users to connect third-party services and meet specific criteria. Applications use OAuth2 with the role_connections.write scope.

### Question 5: Linked Roles Follow-up

Give me the .env variables needed for that tutorial, with a comment header containing today's date.

Retrieved context:

- tutorials/configuring-app-metadata-for-linked-roles.mdx

The retrieved tutorial contains the following environment variables:

- DISCORD_CLIENT_ID
- DISCORD_CLIENT_SECRET
- DISCORD_TOKEN
- DISCORD_REDIRECT_URI
- COOKIE_SECRET

The time tool returned:

2026-12-10 15:18:13 EET

### Question 6: Greeting

Hi, what can you help me with?

No vector database retrieval was required. The agent responded directly without using any tools.

## 6. LangGraph Agent

The agent is implemented using StateGraph and MessagesState.

The agent node uses Gemini to decide whether a tool is required. The tools_condition function routes the request to ToolNode when a tool is needed or ends the graph when the final answer is ready.

After a tool is executed, its result is returned to the agent to generate an answer.

The agent has two tools:

search_discord_docs(query)

Searches ChromaDB and returns the five most relevant documentation chunks with their source paths.

get_time(timezone)

Returns the current date and time using Python datetime and ZoneInfo. The default timezone is Africa/Cairo.

Conversation memory is implemented using InMemorySaver. Both Linked Roles questions use the same thread ID, allowing the agent to understand the context of the follow-up question.

### Agent Graph

![LangGraph Agent Graph](agent_graph.png)

## 7. Agent Execution Traces

### Test 1: Docs Only

Question: My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?

Tools called:

```python
search_discord_docs({
    "query": "Content Security Policy embed web app external backend API"
})

search_discord_docs({
    "query": "URL Mappings Developer Portal proxy"
})

search_discord_docs({
    "query": "patchUrlMappings URL mapping developer portal"
})
```

Final answer:

Discord restricts external requests through its sandboxed proxy. To solve this issue, configure URL mappings in the Discord Developer Portal and send requests through a mapped relative path such as /api/data. The patchUrlMappings helper can also be used when third-party libraries require external URLs.

### Test 2: Docs Only

Question: What is the Gateway Close Event code for Invalid Shard, and can you reconnect?

Tools called:

```python
search_discord_docs({
    "query": "Invalid Shard Gateway Close Event code reconnect"
})

search_discord_docs({
    "query": "4010 4011 4012 Invalid Shard close code"
})
```

Final answer:

The Gateway Close Event code for Invalid Shard is 4010. Reconnect is false. The invalid sharding configuration must be corrected before opening a new connection.

### Test 3: Time Only

Question: What's today's date?

Tools called:

```python
get_time({
    "timezone": "Africa/Cairo"
})
```

Final answer:

Today's date is December 10, 2026.

### Test 4: Multi-turn Conversation - Turn 1

Question: What are Linked Roles in Discord?

Tools called:

```python
search_discord_docs({
    "query": "Linked Roles"
})
```

Final answer:

Linked Roles are Discord roles that require users to connect third-party services and satisfy specific criteria. Applications provide role connection metadata and authenticate users using OAuth2 with the role_connections.write scope.

### Test 5: Multi-turn Conversation - Turn 2

Question: Give me the .env variables needed for that tutorial, with a comment header containing today's date.

Tools called:

```python
get_time({
    "timezone": "Africa/Cairo"
})

search_discord_docs({
    "query": "linked-roles-sample .env"
})

search_discord_docs({
    "query": "PORT DISCORD_CLIENT_ID DISCORD_CLIENT_SECRET DISCORD_PUBLIC_KEY"
})
```

Final answer:

```env
# Date: 2026-12-10

DISCORD_CLIENT_ID=<your OAuth2 client Id>
DISCORD_CLIENT_SECRET=<your OAuth2 client secret>
DISCORD_TOKEN=<your bot token>
DISCORD_REDIRECT_URI=https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET=<random generated UUID>
```

This test shows that the agent can remember the previous conversation and use both tools to answer a single question.

### Test 6: No Tool

Question: Hi, what can you help me with?

Tools called: None.

Final answer:

The agent offered assistance with Discord development, API documentation, bots, slash commands and interactions.

