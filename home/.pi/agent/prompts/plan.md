---
description: Plan a feature or change and submit it to Plannotator for review
argument-hint: "<what to plan>"
---
Plan the following and submit the plan to Plannotator for my review.

${ARGUMENTS:-Ask me what I want to plan.}

1. Explore the codebase read-only until you understand the request.
2. If the code cannot answer something that blocks the plan, ask me once with `ask_user_question`. Put all questions in one call and recommend an option for each.
3. Write the plan and submit it with `plannotator_submit_plan`. Follow Plannotator's plan guidance for format.
4. Stop after you submit. Do not change any project files until I approve the plan. If I deny it, revise the plan and resubmit.

If Plannotator plan mode is not active, tell me to turn it on with `/plannotator-plan-mode` and stop.
