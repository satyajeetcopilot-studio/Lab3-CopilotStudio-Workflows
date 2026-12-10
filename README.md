# Lab 3: Copilot Workflows (Text Summarizer)

Build a Microsoft Copilot Studio workflow that turns a block of text into three short bullet points. It uses a single Agent node.

**Slides:** [Copilot-workflows.pptx](Copilot-workflows.pptx)

The workflow itself lives in Copilot Studio and is not included in this folder.

## How it works

```mermaid
flowchart LR
    T["<b>Text input</b><br/>variable"] --> S["<b>Start</b><br/>trigger"]
    S --> A["<b>Agent node</b><br/>Claude Opus 5.5 +<br/>summarise instructions"]
    A --> O["<b>Summary</b><br/>3 short bullets"]
```

| Setting | Value |
| --- | --- |
| Workflow name | `Text Summarizer` |
| Model | Claude Opus 5.5 |
| Agent | New agent for this workflow |

## Workflow building blocks

This lab uses the **Agent** node. The others are listed for reference.

| Node | What it does |
| --- | --- |
| **Agent** | Reasons with an AI model |
| Classify | Sorts input into categories |
| Extract | Pulls key fields from text |
| Copilot | Calls a Copilot agent |
| Human review | Pauses for approval |
| Connector | Links apps and services |
| Function | Runs custom logic |
| Variable | Stores values to reuse |

## Build the workflow

1. **Create the workflow.** Open [Copilot Studio](https://copilotstudio.microsoft.com) and create `Text Summarizer` in the **Build** tab.
2. **Add an Agent node.** Drag **Agent** from the **Add** panel and connect it after **Start**.
3. **Set the connection.** Pick your connected account and **New agent for this workflow**.
4. **Choose the model.** Select **Claude Opus 5.5** next to **Instructions**.
5. **Write the instructions.** Paste the prompt below, and make sure the node also receives your text input variable.
6. **Test and publish.** Select **Run node**, then **Evaluate**, then **Publish**. Once it is live, check runs in the **Monitor** tab.

### Agent instructions

```text
Summarise the text below in 3 short bullet points for a first-year student. Use plain language. Do not add facts that are not in the text.
```

| Part of the prompt | Why it is there |
| --- | --- |
| 3 short bullets | Gives a fixed, scannable format |
| First-year student | Keeps the language simple |
| No new facts | Keeps the summary faithful to the input |

## Test it

**Input**

> Remote work has changed how companies think about office space. Many now use hybrid models with two or three office days. Firms report real estate savings, while managers say mentoring junior staff is harder.

**Example output**

- Many companies now mix home and office days.
- Firms save money on office space.
- Mentoring new staff is harder remotely.

The wording will vary between runs. A good result has three bullets, plain language and nothing that isn't in the input.
