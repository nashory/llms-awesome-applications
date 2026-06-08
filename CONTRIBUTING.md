# Contributing to llms-awesome-applications

Thanks for helping keep this list awesome.

The guiding principle is:

> **Only awesome is awesome. This is a curation, not a collection.**

Please suggest work that you would personally recommend to a serious builder, researcher, or domain
expert. When in doubt, leave it out.

## What belongs here

- LLM applications, products, systems, agents, demos, and domain workflows.
- Papers that created or clearly changed an application pattern.
- Open-source projects that are useful, maintained, and meaningfully adopted.
- Benchmarks only when they define a real application target, such as software issue resolution,
  web navigation, legal reasoning, or RAG quality.

## What does not belong here

- Model-only releases with no application pattern.
- Prompt collections, generic wrappers, and thin demos.
- Private products without a clear public page or credible signal.
- Dead projects unless they are historically important and clearly marked.
- Pure theory, training tricks, or benchmark-only papers unrelated to application behavior.

## Quality bar

An entry should meet most of these:

- It is notable in its domain, widely adopted, highly cited, or unusually well executed.
- It has at least one official link: paper, code, project page, product page, demo, or docs.
- It changes how people build or use LLM applications.
- It is not redundant with a stronger entry already in the list.
- It has a clear domain category.

## Entry format

Add entries to the most relevant section using the table format already used in `README.md`:

```md
| Work | Type | Year | Why it is awesome | Links |
|:--|:--:|:--:|:--|:--|
| Example Work | Project | 2026 | One concise reason this deserves to be here. | [📄](paper-url) [💻](repo-url) [🌐](project-url) |
```

Rules:

- Use the official repo, paper, product page, or documentation whenever possible.
- Keep the "Why it is awesome" cell short and judgmental; do not paste marketing copy.
- Keep links in this order when available: `📄 paper`, `💻 code`, `🌐 product/demo`, `🧪 eval`, `📝 blog/docs`.
- Use one row per work.
- If a project is unmaintained but historically important, say so in the reason.

## Adding a new category

If no category fits:

1. Add a new `## Category` section in a sensible place.
2. Add it to the Contents list.
3. Add the `back to Contents` link at the end of the section.

## Pull request checklist

- The entry is genuinely selective, not just "related to LLMs".
- Links are official and reachable.
- The category is correct.
- The table formatting is valid Markdown.
- The entry adds signal that is not already covered by a stronger item.

