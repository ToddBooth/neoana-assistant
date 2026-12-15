# Neoana Assistant

I built one AI agent that answers questions in two places. Staff use it in Gemini Enterprise, and visitors reach it through a public chat website. Both interfaces use the same approved company material.

[Explore the Neoana Assistant architecture in Claude](https://claude.ai/artifact/R1LfohjKt88Uwy3g96eHXD)

## One codebase, two Cloud Run services

Cloud Build produces one Docker image. I deploy it as two services with different responsibilities and permissions.

| Service | Responsibility |
| --- | --- |
| Public website | Accepts visitor questions, tracks daily spending in Firestore and calls the agent with a Google-signed identity token. |
| Private agent | Handles Agent2Agent (A2A) requests from Gemini Enterprise and the website, retrieves approved content and calls the model. |

## Access and answer quality

Each service has its own least-privilege service account. Only the private agent can read the model key from Secret Manager. The public website keeps its spending record across restarts.

When the approved material does not answer a question, the assistant directs the visitor to a person. The documented configuration uses OpenAI GPT-6.2 Sol and can switch to Gemini or Claude through a model setting.

