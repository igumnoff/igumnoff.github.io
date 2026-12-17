---
layout: post
title: "Skills for Local LLMs: No More Than 100 Words per Skill"
date: 2026-12-15 19:30:00 +0500
categories: [ai, llm, agents, developer-tools]
image: /assets/img/posts/skills100-local-llms.png
---

![Cover illustration for the article about compact skills for local LLMs](/assets/img/posts/skills100-local-llms.png)


With the release of Qwen 4 35B A3B, everyone rushed to run AI coding agents on their laptops, gaming PCs, calculators, and even irons. I was no exception: I wanted to adapt the top programming skills for local LLMs. My main criterion was no more than 100 words per skill. To my surprise, it worked: a local model understands concise instructions just fine and doesn’t need huge prompts.

Let’s look at the five most popular skills by number of installs. At the moment, skills.sh shows these numbers:

- grill-me — 1.7 million installs
- tdd — 1.4 million installs
- handoff — 1.2 million installs
- prototype — 1.2 million installs
- domain-modeling — 1.1 million installs

The grill-me skill is genuinely surprising. The idea is that you describe what needs to be done and ask the model to use this skill. The LLM spots details you might not have considered and asks a few questions to make sure it understood you correctly and help you choose the right option. One of the main problems is that we give an LLM a prompt, and it acts as it sees fit. With this skill, it pauses and asks for clarification. The fun part is that you can use it for new features or projects from scratch, and even when fixing a bug. You describe the problem, and the model asks what exactly needs to be fixed. In my opinion, this is the coolest skill of all.

The tdd skill comes from test-driven development. The idea is to write tests first; naturally, they fail. Only then do you write the program code. Next, you run the tests to make sure they pass. Have you noticed that LLMs tend to write code that looks plausible and may even compile, but doesn’t actually work?

The handoff skill is used to pass an unfinished task to another model. Have you ever run into a situation where the context is about to fill up and you don’t want a bad compaction? Or wanted to continue a task in another coding agent or with a different model? That’s exactly what this skill is for: it records the information another model or coding agent needs to pick up the task.

The prototype skill is useful when you don’t want to try to build something large with a coding agent right away. Instead, ask it to make a minimalist prototype. You can click around, try different scenarios, and see whether the idea and technology work at all. If they do, you can bring in the heavy artillery and spend more tokens and usage limits on a full version.

The domain-modeling skill is based on the practice of defining the terms, concepts, entities, and relationships in a domain before starting to program. This is also useful because people besides programmers understand the terminology and relationships between concepts. The skill can help create a DOMAIN.md file for a new or existing project. That way, you’ll at least understand the concepts the program uses, and the LLM will have an easier time figuring out what to do. It’ll also be easier for you to read DOMAIN.md and point out what’s wrong or what needs to change.

Here’s a comparison of the current versions of the skills and my condensed versions:

| Skill           | Original, words | My version, words |
| --------------- | --------------: | ----------------: |
| grill-me        | 273             | **74**            |
| tdd             | 579             | **70**            |
| handoff         | 150             | **82**            |
| prototype       | 382             | **72**            |
| domain-modeling | 422             | **79**            |
| **Total**       | **1,806**       | **377**           |
| **Average**     | **361.2**       | **75.4**          |

**On average, the skill descriptions became 4.8 times shorter, a reduction of 79.1%.**

Damn, I can’t resist telling you about a couple more skills that, in my opinion, are absolute must-haves.

I deliberately expanded the bugfix skill. The main idea is simple: instead of fixing a bug right away, first write a test that reproduces it. Then fix the bug and run the test to make sure it passes. There’s another useful detail, though. It’s easier for an LLM to figure out how to fix a bug if it adds logging around the code where the error occurs. After each change, it can run the test and inspect the logs to see whether the fix helped or the problem is somewhere else. I think you’ve seen an LLM lead you in circles, reporting for the tenth time that the bug is fixed when it’s still there. In short: tests + logs = problem solved.

And, of course, the writing-plans skill is essential. Everyone knows that instead of asking an LLM to implement a big feature right away, it’s easier to ask it to write a plan.md file with an implementation plan. Then, in a new session, you can ask it to follow the plan and update the status in plan.md after each stage. This skill takes planning to a higher level: it clarifies the goal, acceptance criteria, constraints, and important unknowns.

In total, that makes 18 skills. Here’s the list:

| Skill | What it does |
| --- | --- |
| architecture | First records the goals, constraints, and key flows; in an existing project, checks its conclusions against the code and tests. Proposes module responsibilities, interfaces, and dependency direction while accounting for coupling and complexity. Connects important decisions and side effects to checks. |
| bugfix | Traces an error from the log to the relevant code and input data. Before making changes, runs a focused regression check and captures its failure. After a minimal fix, reruns the checks, reviews the diff, and reports exact results. |
| documentation | First studies the source code, configuration, tests, and existing documents. Updates task-related instructions and descriptions based on confirmed behavior. Checks links, commands, and paths, and clearly marks unknown details. |
| domain-modeling | Reads requirements, code, tests, and the terminology used in the project. Describes entities, relationships, transitions, rules, and edge cases, separating facts from assumptions. Checks the model against current behavior and flags questions that could affect the decision. |
| e2e-testing | Traces a path through the interface, API, background jobs, storage, and integrations. Runs the system and checks the user-visible result along with the state of related components. Collects useful failure details, cleans up test data, and reports check results and untested boundaries. |
| git-worktrees | Checks the repository, working tree changes, branch, and existing worktrees. Creates a separate worktree for the requested base and branch, then confirms that work is happening there. At the end, reports the path, branch, check results, and state of the temporary worktree. |
| grill-me | Separates known facts from unknowns that could affect the decision. Asks one question at a time to help choose between the available options. Doesn’t suggest a solution or start work until important uncertainties are resolved. |
| handoff | Reads the task, source materials, and any existing handoff. Records the confirmed status, findings, check results, risks, owner, and next steps, separating facts from unknowns. Checks links and adds an update time with its time zone. |
| merge-conflicts | Studies the history, conflicting changes, code, and related checks to understand the intent of each branch. Makes a small combined fix and runs the necessary checks. Confirms that conflict markers and unresolved paths are gone, then reports what was preserved. |
| performance | First measures baseline performance and records the measurement conditions. Uses a profiler to find a bottleneck and addresses one cause at a time while preserving correctness. Repeats comparable measurements and keeps only improvements that exceed normal result variation. |
| prototype | Defines a hypothesis, an expected signal of success, and assumptions. Implements only a small piece that can produce an observable result, then checks typical, edge, and error scenarios. Compares observations with the expected signal and notes what remains unproven. |
| receiving-code-review | Compares each comment with the source code, diff, tests, and documentation. Accepts substantiated comments and rejects unsafe or unsubstantiated ones with an explanation and evidence. If context is insufficient, asks for specific materials and doesn’t change code by guesswork. |
| refactoring | Studies conventions, call sites, tests, and existing contracts. Chooses one confirmed structural problem and makes a small change. Checks that results, errors, side effects, ordering, and edge cases remain unchanged. |
| research | Clarifies the research question, its scope, and how current the information needs to be. Checks official documentation, source code, tests, and release notes when needed. Separates confirmed facts, conclusions, and unknowns, adding links next to claims. |
| security-review | Checks how input data passes through authorization, validation, queries, commands, files, and external calls. Looks for common security issues involving access, injection, secrets, logs, and error handling. Verifies findings against code and configuration, explains impact and remediation, and doesn’t expose secrets. |
| tdd | Clarifies the expected behavior and asks a question if the contract is still ambiguous. Adds a focused check through the public interface and runs it before implementation to confirm the expected failure. Makes a minimal change, reruns the checks, and reviews the diff. |
| verification-before-completion | Chooses and runs the full check relevant to the change. Records the exact output and exit code, investigates failures, and reruns checks after fixes. Reports the commands, results, and remaining gaps without claiming checks that weren’t run. |
| writing-plans | Clarifies the goal, acceptance criteria, constraints, and important unknowns. Studies the source code, tests, configuration, and available commands to create ordered steps with files and checks. Verifies that links, commands, dependencies, and steps are supported and that no requirements are left uncovered. |

The skills are collected here: [github.com/evgenyigumnov/skills100](https://github.com/evgenyigumnov/skills100)

