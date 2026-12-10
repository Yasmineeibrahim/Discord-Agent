## 1. Chunking Method

I used a custom Markdown heading splitter followed by RecursiveCharacterTextSplitter with a chunk size of 1200 characters and an overlap of 200 characters.

The documentation is first divided into sections based on Markdown headings, then split at paragraphs, newlines and spaces before splitting individual characters.

The larger chunk size provides more technical context, while the overlap helps preserve information between consecutive chunks.

The custom heading splitter preserves code indentation and ignores headings inside fenced code blocks. Empty and heading-only chunks are excluded.

Each chunk includes the document title, section heading and original source path.

The dataset contains 14 Activities guides, 4 Tutorials and 2 supplementary Gateway documents, producing a total of 426 chunks.

## 2. Chunk Cleaning

The MDX files are cleaned using regular expressions before embedding.

- YAML frontmatter is removed after extracting the document title.
- Import lines are removed to reduce rendering-related noise.
- Markdown links and image references are replaced with their descriptive text.
- PascalCase MDX component tags such as Card, Note and ManualAnchor are removed while keeping their inner text.
- HTML entities are decoded outside protected code spans.
- Horizontal rules and unnecessary blank lines are removed.
- Inline code and fenced code blocks are protected.

Markdown links are cleaned before protecting inline code to correctly handle links containing code references.

Code examples, indentation and uppercase placeholders such as `<APPLICATION_ID>` and `<CLIENT_SECRET>` are preserved because they contain useful technical information.

Assertion tests verify that placeholders and code indentation are preserved and unnecessary markup is removed.

The cleaning method is regex-based, so it does not handle every possible MDX component. Removing link destinations reduces markup noise but may also remove useful reference URLs.

## 3. Embedding Model

I used sentence-transformers/all-MiniLM-L6-v2 through HuggingFaceEmbeddings.

The model generates 384-dimensional vectors. I selected it because it is lightweight, fast, free and suitable for semantic text retrieval without requiring a separate API key.

The embeddings are normalized to support cosine-based retrieval.

The model may struggle to rank specialized technical documentation accurately. Therefore, the agent can perform additional searches when the initial retrieved context is insufficient.

## 4. Vector Database

I used ChromaDB with cosine distance and a collection named discord_docs.

Cosine distance measures the difference in direction between two vectors. A smaller distance indicates greater semantic similarity.

The search tool initially retrieves 15 document chunks using similarity_search_with_score, excludes chunks with a distance greater than 0.65 and returns up to eight relevant chunks with their content and source paths.

The threshold of 0.65 was selected as an initial relevance filter to exclude distant results while retaining sufficient technical context. It has not been extensively optimized.

If no chunks pass the threshold, the tool returns a message indicating that no sufficiently relevant documentation was found.

Each chunk is assigned a deterministic SHA-256 identifier based on its source path and content. The previous collection is deleted before rebuilding to prevent duplicate vectors.

The final indexing results were:

- Total chunks: 426
- Unique chunks: 426
- Stored vectors: 426
- Duplicate chunks: 0
- Missing title or section metadata: 0

The main dataset was collected from:

- `developers/activities/**/*.mdx`
- `developers/tutorials/*.mdx`

Two additional documents were included:

- `developers/events/gateway.mdx`
- `developers/topics/opcodes-and-status-codes.mdx`

These documents were intentionally included as supplementary sources because the required Invalid Shard question concerns Gateway close codes, which are outside the original Activities and Tutorials dataset.

This extends the original dataset scope to allow the agent to answer the required question using official documentation rather than unsupported general knowledge.

A direct retrieval test for "Discord Activities Content Security Policy CSP external API proxy URL mappings" returned:

- local-development.mdx, Exceptions — distance: 0.2732
- networking.mdx, Using External Resources — distance: 0.3141

Some unrelated technical sections also appeared in the retrieved results, which shows that semantic retrieval and the relevance threshold are not always sufficient to guarantee relevance.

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

- events/gateway.mdx
- topics/opcodes-and-status-codes.mdx

The retrieved documentation contains the Gateway Close Event code 4010, Invalid Shard, with reconnect set to false.

### Question 3: Current Date

What's today's date?

No vector database retrieval was required.

The time tool returned:

2026-12-10 20:44:08 EET

### Question 4: Linked Roles

What are Linked Roles in Discord?

Retrieved context:

- tutorials/configuring-app-metadata-for-linked-roles.mdx

The documentation explains that Linked Roles require users to connect third-party services and meet specific criteria. Applications use OAuth2 with the role_connections.write scope.

### Question 5: Linked Roles Follow-up

Give me the .env variables needed for that tutorial, with a comment header containing today's date.

Retrieved context:

- tutorials/configuring-app-metadata-for-linked-roles.mdx
- Section: Configure your app

The retrieved tutorial contains the following environment variables:

- DISCORD_CLIENT_ID
- DISCORD_CLIENT_SECRET
- DISCORD_TOKEN
- DISCORD_REDIRECT_URI
- COOKIE_SECRET

The time tool returned:

2026-12-10 20:44:30 EET

The agent performed multiple searches before retrieving the correct configuration section.

### Question 6: Greeting

Hi, what can you help me with?

No vector database retrieval was required. The agent responded directly without using any tools.

## 6. LangGraph Agent

The agent is implemented using StateGraph and MessagesState.

The language model is gemini-3.5-flash-lite, accessed through ChatGoogleGenerativeAI.

Gemini was selected because it supports tool calling and can run through an API without requiring a locally hosted language model or significant computational resources in Google Colab.

The agent node uses Gemini to decide whether a tool is required. The tools_condition function routes the request to ToolNode when a tool is needed or ends the graph when the final answer is ready.

After a tool is executed, its result is returned to the agent to generate an answer.

The system prompt instructs the agent to base technical answers strictly on retrieved documentation, refine search queries when information is incomplete and avoid inventing technical information or environment variables.

The original agent has two tools:

search_discord_docs(query)

Searches ChromaDB, filters results using a cosine distance threshold of 0.65 and returns up to eight relevant documentation chunks with their source paths.

get_time(timezone)

Returns the current date and time using Python datetime and ZoneInfo. The default timezone is Africa/Cairo.

The extended agent includes two additional tools:

get_discord_status()

Retrieves the current operational status of Discord using its official public status API. The tool includes a request timeout and error handling.

search_discord_images(query)

Retrieves relevant documentation images using the openai/clip-vit-base-patch32 model.

CLIP generates 512-dimensional image and text embeddings stored in a separate ChromaDB image collection.

Image retrieval combines cosine distance with filename and caption keyword matching. Filename matches reduce the ranking score by 0.08 per match, while caption matches reduce it by 0.05 per match.

Images with a cosine distance greater than 0.75 are excluded, and up to three images are returned.

The threshold helps reject unrelated image queries, while keyword matching helps distinguish visually similar screenshots. These values are heuristic and have not been extensively optimized.

CLIP may still retrieve visually similar but technically unrelated screenshots.

Conversation memory is implemented using InMemorySaver. Both Linked Roles questions use the same thread ID, allowing the agent to understand the context of the follow-up question.

A FastAPI backend and Gradio interface were also implemented to allow users to interact with the agent through a web application. The FastAPI server uses a dynamically selected port, and Gradio provides a temporary public sharing URL.

### Agent Graph

![LangGraph Agent Graph](agent_graph.png)

### Extended Agent Graph

![Extended LangGraph Agent Graph](extended_agent_graph.png)

## 7. Agent Execution Traces

The following traces were recorded during the notebook execution on December 10, 2026. Final answers are summarized where necessary.

### Test 1: Docs Only

Question: My embedded web app inside Discord gets blocked by the browser's Content Security Policy whenever it tries to fetch data from my external backend API. Why is this happening and how do I fix it?

Tools called:

```python
search_discord_docs({
    "query": "Content Security Policy embedded web app fetch external backend API"
})

search_discord_docs({
    "query": "url mapping proxy application configuration Developer Portal"
})
```

Final answer:

Discord restricts external requests through its sandboxed proxy. To solve this issue, configure URL mappings in the Discord Developer Portal.

Create a URL mapping with a relative prefix such as /api and set the target to the external backend domain without the protocol.

Update the frontend code to send requests through the mapped relative path.

The patchUrlMappings helper from the Discord Embedded App SDK can also be used when third-party libraries require full external URLs.

Source paths:

- activities/development-guides/local-development.mdx
- activities/development-guides/networking.mdx

### Test 2: Docs Only

Question: What is the Gateway Close Event code for Invalid Shard, and can you reconnect?

Tools called:

```python
search_discord_docs({
    "query": "Gateway Close Event Invalid Shard reconnect"
})
```

Final answer:

Based on the Discord developer documentation, the Gateway Close Event code for Invalid Shard is 4010.

According to the Gateway Close Event Codes documentation, you cannot reconnect (false for reconnecting with this code).

Source path:

- topics/opcodes-and-status-codes.mdx

### Test 3: Time Only

Question: What's today's date?

Tools called:

```python
get_time({
    "timezone": "Africa/Cairo"
})
```

Tool result:

2026-12-10 20:44:08 EET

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

Linked Roles are a type of role in Discord that require a user to connect to third-party services and meet specific defined criteria.

Applications can define their own role connection metadata, which server administrators use to configure Linked Roles.

Applications must set up an OAuth2 flow requiring the role_connections.write scope to allow users to authenticate and update their role connection information.

Source path:

- tutorials/configuring-app-metadata-for-linked-roles.mdx

### Test 5: Multi-turn Conversation - Turn 2

Question: Give me the .env variables needed for that tutorial, with a comment header containing today's date.

Tools called:

```python
get_time({
    "timezone": "Africa/Cairo"
})

search_discord_docs({
    "query": "env PORT CLIENT_ID CLIENT_SECRET DISCORD_CLIENT_ID"
})

search_discord_docs({
    "query": "linked-roles-sample .env"
})

search_discord_docs({
    "query": "PORT CLIENT_ID CLIENT_SECRET DISCORD_CLIENT_ID DISCORD_CLIENT_SECRET DISCORD_PUBLIC_KEY"
})

search_discord_docs({
    "query": "PORT CLIENT_ID CLIENT_SECRET encrypt encryption redirect_uri"
})
```

Final answer:

```env
# 2026-12-10
DISCORD_CLIENT_ID=<your OAuth2 client Id>
DISCORD_CLIENT_SECRET=<your OAuth2 client secret>
DISCORD_TOKEN=<your bot token>
DISCORD_REDIRECT_URI=https://<your-project-name>.glitch.me/discord-oauth-callback
COOKIE_SECRET=<random generated UUID>
```

Source path:

- tutorials/configuring-app-metadata-for-linked-roles.mdx

This test shows that the agent can remember the previous conversation, refine its search queries and use both tools to answer a single question.

The final answer contains all five environment variables specified in the tutorial without adding unsupported variables.

### Test 6: No Tool

Question: Hi, what can you help me with?

Tools called: None.

Final answer:

Hello! I can help you with questions related to Discord bot development and the official Discord developer documentation. Whether you need help with API features, gateway events, slash commands, or following specific tutorials and guides, feel free to ask!
