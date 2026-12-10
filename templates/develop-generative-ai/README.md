# Lab template (Ignite 2026 refresh)

`deploy-02.json` is the updated copy of the CloudLabs template at
`templates/guided-labs/Develop-Generative-AI/deploy-02.json`.

Changes from the live template:

- `OpenAIService-<DeploymentID>` is now a **Microsoft Foundry resource** (`kind: AIServices`,
  `allowProjectManagement: true`, system-assigned identity) instead of a standalone
  Azure OpenAI resource (`kind: OpenAI`). The new Foundry portal no longer supports
  standalone Azure OpenAI resources. The API version moves from 2023-05-01 to 2025-06-01, which supports projects.
- Adds a Foundry project, `genai-project`.
- The resource name, the `gpt-5-mini` deployment, the lab VM and
  everything else are unchanged, so the lab guides are not affected.

The template passed `az deployment group what-if`. It is not deployed yet:
upload it to the CloudLabs blob path above, and test it on a fresh lab instance
before you use it.
