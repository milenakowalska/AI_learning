# Agent Harness Engineering

[DeepLearning.AI course](https://learn.deeplearning.ai/courses/agent-harness-engineering)

I’m keeping short notes on what each design choice does, why it matters, and how it shows up in practice. I’ll use small examples when they help explain an idea.

## What is a harness?

In this course, a harness is the code that runs an agent by connecting an AI model to tools and carrying out the actions it requests. For example, in a file organizer, the model decides which photos belong in a “Vacation” folder, and the harness uses a file tool to move them there.

**The course is about building your own agent in code.** You can use Claude Code to help write it. Claude Code runs on its own built-in harness, and the file organizer you build has a harness of its own.

```mermaid
flowchart LR
    User[User]
    Model[LLM]

    subgraph Harness[Agent harness]
        Code[Code]
        Tools[Tools: file system, web search, etc.]
        Memory[Memory]
        Code -->|Tool call| Tools
        Tools -->|Tool result| Code
        Code <-->|Read and save| Memory
    end

    User -->|Request| Code
    Code -->|Response| User
    Code -->|Request with context| Model
    Model -->|Response or tool request| Code
```

## Spec-driven development and the harness

- **Spec-driven development (SDD)** is how you build the app. Write down what it should do, review the plan, and check the finished app against the spec. For example, the spec might say the organizer can only move files within the selected folder.
- **The harness** is part of the app you build. When someone clicks **Organize**, the harness gives the model access to file tools, checks that the requested move stays within the selected folder, and runs the tool.

## OpenWorker Harness SDK

OpenWorker is the toolkit the course uses to build a harness. It provides ready-made code for calling the model, running requested tools, and sending the results back to the model. In the file organizer, you provide the instructions and choose tools like listing and moving files. [OpenWorker Harness SDK docs](https://github.com/andrewyng/openworker/blob/main/harness/README.md)

- **Builder skill (`openworker-harness-builder`).** Instructions and examples that help Claude Code or Codex write the app.
- **Harness SDK (`@openworkerai/harness-sdk`).** A library the app uses while it runs. It calls the configured model, handles tool calls and results, and provides session and memory support. Your app supplies the instructions, tools, and rules for when to save preferences or ask the user.

**Course demo.** From the app’s project folder, install the builder skill with:

```bash
npx @openworkerai/openworker-harness-builder --agent claude --project .
```

`--project .` installs the skill for the current project. Use `--agent codex` for Codex. Then prompt your coding agent:

> Use the `openworker-harness-builder` skill to build a small local file organizer with the OpenWorker Harness SDK. Let me choose a folder and click **Organize**. Give the agent tools to list files, create subfolders, and move files within the selected folder. Show each tool call in the app so I can see what the agent is doing.

## Guardrails

A guardrail is a check the harness enforces. The model can ask to read a file, and the harness decides whether to allow it.

1. **Block known secret files before reading.** If `read_file` gets a request for `.env` or a file ending in `.key`, return an error before opening it.
2. **Hide keys found in other files.** If a file like `notes.txt` contains a recognizable API key, replace the key with `[REDACTED]` in the text sent to the model. The file on disk stays the same.
3. **Ask before moving sensitive files.** In the demo, the harness asks for approval before moving a sensitive file into `Confidential/`.

Regex is a common way to spot text that matches a known key format. It can miss unfamiliar keys or flag harmless text, so use it as a backup. Keep known secret files outside the agent’s read access. [GitHub secret scanning patterns](https://docs.github.com/en/code-security/reference/secret-security/custom-patterns)

> Use the `openworker-harness-builder` skill to add guardrails to `read_file`. Mark `.env` and files ending in `.key` as confidential and block reads before opening them. Scan other files for API keys with regex. If you find a key, mark the file as confidential and mask the key before sending text to the model. Ask me before moving each confidential file into `Confidential/`. Create the folder if needed after I approve.

## Agent memory

The file organizer starts with an empty list of preferences. When it asks where family trip documents should go and you choose `Kids/`, the app saves that choice. On a later run, it checks the list before asking again.

The OpenWorker SDK provides memory storage and tools to list, read, and delete saved items. When building the app, you decide what to save and when the agent should look it up.

> Use the `openworker-harness-builder` skill to add memory to the file organizer. When several folder choices make sense, ask me one or two multiple-choice questions in the app and save my answers. On later runs, use my saved preferences or pick a sensible default without asking again.
