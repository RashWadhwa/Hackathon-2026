# Multi-Agent Workflow — Documentation

## Overview
- Goal: Orchestrate Classifier-Agent and Advisor-Agent in a sequential workflow.
- Flow: Start → Classifier-Agent → (confidence gate) → Advisor-Agent → set consolidated output → end.
- Status: Published; traces indicate successful runs.

## Assets
- Agent: Classifier-Agent
- Agent: Advisor-Agent
- Workflow: multi-agent-workflow
- Variable: classifier_output (saved from Classifier-Agent)
- Variable: consolidated_output (final combined output)

## Orchestration Logic
- Sequential workflow.
- Classifier runs first and returns label + confidence.
- Advisor runs next and uses the classifier output as input context.
- Final step stores a combined result in a variable for downstream use.

## Prompts / Input Examples
- Preview test prompt used:
  - "Classify this request and give advice if appropriate: 'I want to reduce cloud costs for our web app.'"

## Output Behavior (Observed)
- Traces show the workflow executed multiple times successfully.
- Final output is stored as a variable (consolidated_output) for later consumption.

## Known Limitations / Notes
- Student plan may not show Run/Share or export/CI/CD options in the UI.
- Publish is confirmed, but deployment actions may require a different plan or support enablement.

## Next Steps
- Contact support to confirm student-plan deployment/export capabilities.
- If SDK export becomes available, commit the exported workflow and orchestration code to your repo with this document.
- Keep screenshots of the published status and successful traces as evidence of completion.
  
  