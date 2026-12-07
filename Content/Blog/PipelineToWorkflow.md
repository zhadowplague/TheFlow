---
title: Pipeline to workflow/action
lead: Differences to look out for
published: 2026-12-07
tags: [CI,LessonsLearned]
authors:
    - name: "CodeBin"
      gitHubUserName: "zhadowplague"
---


The project I was working on took the decision to move from Azure DevOps to GitHub. This meant all our pipelines had to be ported to GitHub action for us to be able to completely drop Azure DevOps.


I thought id make some points here on the practical differences of the two solutions here. These are definitely not all differences. Just the ones I've come across so far.

## Both solutions:
 - Can run pipelines manually. However, on GitHub you need to use a workflow_dispatch step for it to be possible.
 - Can chain different pipelines.
     - On Azure: You can also select the previous run to consume from a list
     - On GitHub: You have to enter the ID of the previous run.
 - Can run matrix strategy
## Unique for GitHub
- Can run AI workflows. This is a type of workflow file which is just a prompt instead of the usual steps.
- Can consume your company GitHub Copilot token directly in a workflow through a variable.
## Unique for Azure
- Upload test results and be presented with a nice UI of the results.