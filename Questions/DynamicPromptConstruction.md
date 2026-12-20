# Dynamic Prompt Construction: What Belongs in the Harness?

In production, keep prompts in a **registry** rather than scattering prompt text across Python functions. The **harness** selects the right prompt and builds the model messages; the **model** performs the reasoning.

```python
PROMPTS = {
    "actor": {
        "chapter_4": ACTOR_CH4_PROMPT,
        "chapter_9": ACTOR_CH9_PROMPT,
        "chapter_14": ACTOR_CH14_PROMPT,
    },
    "critic": CRITIC_PROMPT,
    "arbiter": ARBITER_PROMPT,
}


def get_prompt(agent: str, chapter: str | None = None) -> str:
    if agent == "actor":
        if chapter is None:
            raise ValueError("Actor prompt requires a chapter")
        return PROMPTS["actor"][chapter]
    return PROMPTS[agent]
```

The harness then assembles the selected instructions and task data:

```python
from langchain_core.messages import HumanMessage, SystemMessage


def build_actor_messages(chapter, clinical_note, guidelines):
    return [
        SystemMessage(content=get_prompt("actor", chapter)),
        HumanMessage(
            content=(
                f"Clinical note:\n{clinical_note}\n\n"
                f"Retrieved guidelines:\n{guidelines}"
            )
        ),
    ]
```

**Why use a registry?** It keeps prompt selection centralized, makes role- or chapter-specific instructions easier to review, and helps version and test changes. Validate missing keys and keep untrusted note text clearly separated from trusted instructions.

**Principle:** Prompt selection and message construction belong to the **harness**; reasoning belongs to the **model**.
