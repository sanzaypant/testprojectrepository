# Usage Guide

End-to-end instructions for running the LLM Bootcamp project locally with
Visual Studio Code, navigating the five scenarios, and troubleshooting
the common issues.

---

## Step 1: Locate Your Terminal

Locate your terminal in Visual Studio Code as shown below:

![Terminal location](https://files.cdn.thinkific.com/file_uploads/1131165/images/d6d/eff/ce5/1763761372510.png)

## Step 2: Navigate to Project Directory

In the Visual Studio Code terminal, type the following commands one by one.

### Command 1: Navigate to `project_code`

```bash
cd project_code
```

![Navigate to project_code](https://files.cdn.thinkific.com/file_uploads/1131165/images/a51/d53/683/1763761372205.png)

### Command 2: Install requirements

```bash
pip3 install -r requirements.txt
```

![Install requirements](https://files.cdn.thinkific.com/file_uploads/1131165/images/06f/274/c3f/1763761372363.png)

### Command 3: Run Streamlit

```bash
streamlit run Home.py
```

Press **Enter** after typing the command.

![Run Streamlit](https://files.cdn.thinkific.com/file_uploads/1131165/images/192/9b5/863/1763761372808.png)

## Step 3: Open the Application

Click on the **"Open in Browser"** button:

![Open in browser](https://files.cdn.thinkific.com/file_uploads/1131165/images/bea/98e/fe8/1763761372709.png)

You will automatically be directed to the **"Home"** page of the LLM project.

---

# Exploring the Projects

The **"Home"** page contains information about all available projects. On
the **left sidebar**, you will see five projects:

1. **Basic Chatbot**
2. **Chatbot Agent**
3. **RAG — Retrieval-Augmented Generation**
4. **MCP Agent**
5. **Deep Agent Skill Architecture**

![Home page sidebar](https://files.cdn.thinkific.com/file_uploads/1131165/images/21a/d9d/877/1776786261602.png)

---

# Connecting API Keys

1. Enter your **OpenAI API Key** and **Tavily API Key**, then click
   **"Save API Keys"**.

![API key entry](https://files.cdn.thinkific.com/file_uploads/1131165/images/5e2/436/e26/1776786513915.png)

---

# Using Each Scenario

## 1. Basic Chatbot

### Setup Instructions

1. Navigate to the **"Basic Chatbot"** page from the sidebar.

   ![Basic Chatbot page](https://files.cdn.thinkific.com/file_uploads/1131165/images/9bf/e47/192/1776786935737.png)

2. Start chatting with your chatbot.

   ![Basic Chatbot conversation](https://files.cdn.thinkific.com/file_uploads/1131165/images/37e/438/6ed/1776786768624.png)

### Example Queries

Try these queries to test the Basic Chatbot:

- **General conversation:**
  - "Hello! How are you today?"
  - "Tell me a joke"
  - "What can you help me with?"
- **Information requests:**
  - "Explain what artificial intelligence is"
  - "What are the benefits of using Python?"
  - "How does machine learning work?"
- **Creative tasks:**
  - "Write a short poem about technology"
  - "Give me 5 ideas for a tech startup"
  - "Create a motivational quote"
- **Problem-solving:**
  - "Help me brainstorm ideas for my project"
  - "What are some best practices for coding?"
  - "Suggest ways to improve productivity"

## 2. Chatbot Agent

### Setup Instructions

1. Navigate to the **"Chatbot Agent"** page from the sidebar.

   ![Chatbot Agent page](https://files.cdn.thinkific.com/file_uploads/1131165/images/23e/ed8/258/1776786852616.png)

2. Enter your query in the textbox and press **Enter**.

   ![Chatbot Agent query](https://files.cdn.thinkific.com/file_uploads/1131165/images/e3f/ef5/533/1776786985748.png)

### Example Queries

The Chatbot Agent can search the web in real-time. Try these queries:

- **Current events:**
  - "What are the latest developments in AI?"
  - "What happened in tech news today?"
  - "Tell me about recent breakthroughs in quantum computing"
- **Research questions:**
  - "What are the top programming languages in 2024?"
  - "Compare Python vs JavaScript for web development"
  - "What are the best practices for API design?"
- **Fact-checking:**
  - "When was ChatGPT released?"
  - "Who founded OpenAI?"
  - "What is the current version of Python?"
- **Market research:**
  - "What are the trending AI tools right now?"
  - "Compare different LLM models available today"
  - "What are the latest features in Streamlit?"
- **Learning resources:**
  - "Find me tutorials on LangChain"
  - "What are the best resources to learn about RAG?"
  - "Recommend courses for learning AI agents"

## 3. RAG — Retrieval-Augmented Generation

### Setup Instructions

1. Navigate to the **"RAG"** page from the sidebar.

   ![Chat with your Data page](https://files.cdn.thinkific.com/file_uploads/1131165/images/fac/a0f/d4d/1776787053557.png)

2. Download the [sample dataset](https://import.cdn.thinkific.com/1131165/KZOO6VnLT7axzYIZBhKJ_paul-graham-essays.pdf).
   More datasets can be found [here](https://academy.datasciencedojo.com/courses/take/final-project-build-a-multi-agent-llm-application/downloads/70461598-datasets).

3. Click **"Browse files"**, select the downloaded document, and click
   **"Open"**.

   ![Browse files](https://files.cdn.thinkific.com/file_uploads/1131165/images/c38/e16/698/1776787084851.png)

4. Upload the document to process it. Enter your query about the PDF in
   the textbox and press **Enter**.

   ![Upload and query PDF](https://files.cdn.thinkific.com/file_uploads/1131165/images/cad/f2a/038/1776787208251.png)

### Example Queries

For the Paul Graham essays dataset, try these queries:

- **Specific information:**
  - "What does Paul Graham say about startups?"
  - "What advice does he give to founders?"
  - "What are his thoughts on programming languages?"
- **Summarization:**
  - "Summarize the main ideas in the essays"
  - "What are the key lessons about entrepreneurship?"
  - "Give me the top 5 insights from these essays"
- **Comparison:**
  - "Compare what he says about different programming languages"
  - "What's the difference between his early and later essays?"
  - "How does he compare startups to traditional businesses?"
- **Specific topics:**
  - "What does he say about Y Combinator?"
  - "Find information about Lisp programming"
  - "What are his views on education?"
- **Vague questions:**
  - "Tell me about success"
  - "What makes a good idea?"
  - "How to build something people want?"

## 4. MCP Agent

### Setup Instructions

1. Navigate to the **"MCP Agent"** page from the sidebar.

   ![MCP Agent page](https://files.cdn.thinkific.com/file_uploads/1131165/images/8a6/228/81c/1778706503406.png)

2. Enter your **OpenAI API Key** (if prompted) and your **MCP Server URL**
   and **MCP API Key**, then click **"Connect"**.

   > **Note:** A detailed Zapier MCP guide can be found in the
   > **"Zapier MCP Setup Guide"** section to help you obtain the MCP
   > Server URL and MCP API key.

   ![MCP server configuration](https://files.cdn.thinkific.com/file_uploads/1131165/images/342/d43/485/1778706415291.png)

3. Enter your query in the textbox and press **Enter**.

   ![MCP Agent query](https://files.cdn.thinkific.com/file_uploads/1131165/images/eb0/bc7/fc9/1776787561196.png)

### Example Queries

The MCP Agent can interact with external tools and services. Try these
queries:

- **Task automation:**
  - "Create a new task in my project management tool"
  - "Add a reminder for tomorrow at 9 AM"
  - "Schedule a meeting for next Monday"
- **Data retrieval:**
  - "Get my latest emails"
  - "Show me today's calendar events"
  - "List my recent tasks"
- **Information updates:**
  - "Update the status of my current project"
  - "Mark task #123 as complete"
  - "Change the due date of my assignment"
- **Integration queries:**
  - "Send a message to the team channel"
  - "Create a new document in my workspace"
  - "Add this to my notes"
- **Complex workflows:**
  - "Search for information and save it to my notes"
  - "Find recent articles about AI and create a summary"
  - "Get weather forecast and add it to my calendar"

## 5. Deep Agent Skill Architecture

### Setup Instructions

1. Navigate to the **"Deep Agent Skill Architecture"** page from the sidebar.
2. Make sure your **OpenAI API Key** is saved on the Home page.
3. (Optional) Upload a file to the workspace — `.xlsx`, `.csv`, `.pdf`,
   `.docx`, or `.txt` — using the uploader near the top of the page.
4. Type a request in the chat box and press **Enter**.

The Deep Agent is built on the **deepagents** harness. It plans its work
(you can expand **"Agent plan (todos)"** to watch the plan), reads and writes
files in a private workspace, and loads **Skills** on demand. The four
bundled skills are shown in the left sidebar:

- **Excel spreadsheet** — create and read `.xlsx` workbooks.
- **Word document** — create and read `.docx` documents.
- **PDF extract** — pull text out of uploaded PDFs.
- **Data analysis** — summary statistics for CSV/Excel data.

Any file the agent creates appears under **"Workspace files"** with a
**Download** button.

### Example Queries

- **Create files:**
  - "Build an Excel file with a 'Budget' sheet: Category, Planned, Actual for
    Rent, Food, and Transport."
  - "Write a one-page Word report titled 'Project Update' with sections for
    Overview, Progress, and Next Steps."
- **Work with uploads:**
  - "Summarize the PDF I uploaded and list the key points with page numbers."
  - "Analyze the CSV I uploaded — give me the statistics and flag any missing
    values."
  - "Read the uploaded spreadsheet and turn the totals into a Word summary."
- **Multi-step tasks:**
  - "Extract the figures from this PDF and put them into an Excel sheet."
  - "Analyze this dataset, then write a short Word report of the findings."

> **Note:** The first message may take a little longer while the agent plans
> and loads the relevant skill. Each created file can be downloaded from the
> **Workspace files** panel.

### Adding your own Skill

Skills are **plug-and-play** — just drop a folder into `project_code/skills/`
and the app handles the rest. No code changes are needed for skills that use the
tools the agent already has.

1. **Create the folder + file:**
   `project_code/skills/<your-skill-name>/SKILL.md`

2. **Write `SKILL.md`** — YAML frontmatter (`name` + `description`) followed by
   markdown instructions:

   ```markdown
   ---
   name: my-skill
   description: One or two sentences saying exactly what this skill does and WHEN
     to use it. Be specific — this text is what the agent matches against the
     user's request, so include the key words people would use.
   ---

   # My Skill

   Step-by-step instructions the agent should follow for this kind of task,
   including which tools to call (e.g. `create_word`, `read_pdf`, or the built-in
   `write_file` / `read_file`).
   ```

3. **Restart** the app (`Ctrl+C`, then `streamlit run Home.py`) — or just reload
   the page in a fresh session.

That's it. The skill will automatically:

- appear in the **Skills** panel (click it to read its instructions),
- be discovered by the deepagents backend,
- get routed to the matching request (based on its `description`), and
- load into the agent's context when relevant — you'll see `📖 Loaded skill:
  <your-skill-name>` in the **Steps it took** panel.

> **Tip — the `description` matters most.** Matching is driven by the words in
> your `description`, so make it specific (mention the file types, actions, and
> terms users will say).

---

# Troubleshooting

## Common Issues

### Terminal not found

- Make sure you have Visual Studio Code open.
- Press `` Ctrl+` `` (backtick) to open the terminal.
- Or go to **Terminal → New Terminal** from the menu.

### Application won't start

- Make sure you're in the correct directory (`cd ~/final_bootcamp_project/project_code`).
- Check that all requirements are installed (`pip3 install -r requirements.txt`).
- Verify Python 3 is installed (`python3 --version`).

### API Key errors

- Double-check your API key is correct.
- Make sure there are no extra spaces.
- Verify your API key has sufficient credits.

---

# Additional Tips

## Stopping the Application

- Press `Ctrl+C` in the terminal to stop Streamlit.
- You can restart anytime with `streamlit run Home.py`.

## Switching Between Pages

- Use the sidebar to navigate between different pages.
- No need to restart the application.
- Your API keys remain connected.

## Best Practices

- Test with simple queries first.
- Read the response carefully.
- Try different phrasings if you don't get the desired result.
- Use specific questions for better answers.
