# Agentic Workflow Orchestration 

## What this project shows
This project demonstrates a simple multi-agent orchestration pattern where a Classifier agent runs first to produce a label and confidence score, and an Advisor agent runs second, using the classifier output as context to generate guidance. The workflow is sequential, with a confidence gate controlling whether the advisor step should proceed.

![](assets\agents.png)

![](assets\successWorkflow.png)

## Architecture at a glance
- Orchestrator workflow (sequential)
- Classifier-Agent → produces label + confidence
- Confidence gate → determines whether to call Advisor-Agent
- Advisor-Agent → generates advice using classifier context
- Consolidated output variable → stores the combined result for downstream use![]()

![](assets\workflowPreview.png)

## Evidence of functionality
The workflow has been published and executed successfully, with traces confirming multiple successful runs. Since some student-plan environments limit sharing or export options, screenshots of the published status and traces are included as supporting evidence.

![](assets\savedOutput.png)

![](assets\evaluatorOutput.png)

## How to extend
- Add more tools or agents behind additional gates.
- Replace the confidence threshold logic with policy rules.
- If SDK export is available, connect the workflow to CI/CD and deploy through your preferred runtime.

