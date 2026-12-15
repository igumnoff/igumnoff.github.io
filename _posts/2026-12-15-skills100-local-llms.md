---
layout: post
title: "Skills for Local LLMs: No More Than 100 Words per Skill"
date: 2026-12-15 19:30:00 +0500
categories: [ai, llm, agents, developer-tools]
image: /assets/img/posts/skills100-local-llms.png
---

![Cover illustration for the article about compact skills for local LLMs](/assets/img/posts/skills100-local-llms.png)

With the release of Qwen 4 35B A3B, everyone rushed to run coding AI agents on their laptops, gaming PCs, calculators, and even irons. I was no exception: I wanted to adapt the top coding skills for local LLMs too. I chose one main criterion — no more than 100 words per skill. To my surprise, it worked: local models understand such instructions right away, and they don't need mega-long texts.

Let's go through the five most popular skills by number of installs. Here are the current stats on skills.sh:

- grill-me — 1.7M installs
- tdd — 1.4M installs
- handoff — 1.2M installs
- prototype — 1.2M installs
- domain-modeling — 1.1M installs

The grill-me skill is genuinely surprising. The idea is that you describe what needs to be done and ask the skill to be applied. The LLM finds the non-obvious points you might not have thought about and asks a few questions to check whether it understood you correctly and to help you pick the right option. One of the main problems is that we give an LLM a prompt, and it acts however it sees fit. With this skill, it doubts and clarifies instead. The funny thing is that you can use it both for new features or projects built from scratch, and even when fixing a bug. You describe the problem, and the model clarifies exactly what needs to be fixed. To me, this is the most awesome skill.

The tdd skill comes from test-driven development practice. The idea is that you first write tests that, naturally, fail, and only then the program code. Then you run the tests to make sure they pass. Have you noticed that LLMs tend to write code that looks plausible and even compiles, but in the end doesn't work?

The handoff skill is used to pass an unfinished task to another model. Have you ever run into a situation where the context is about to overflow and you don't want to get a bad compaction? Or did you want to continue working on a task in another coding agent or with another model? This skill is exactly for that: it records the information needed to hand the task over to another model or coding agent.

The prototype skill is useful so you don't try to immediately code something large-scale with a coding agent, but instead ask it to make a minimalist prototype. You can click through it, poke at it, try different scenarios, and figure out whether the idea and the technology work at all. If they do, you can bring in the heavy artillery and spend more tokens and limits on the full version.

The domain-modeling skill is based on the practice of first defining the terms, concepts, entities, and the relationships between them in the domain, and only then starting to program. It is also convenient because the terminology and the relationships between concepts are understood not only by programmers. The skill helps you create a DOMAIN.md file for a new or existing project. This way you at least understand which concepts the program operates with, and it will be easier for the LLM to figure out what to do. And it will be easier for you to read DOMAIN.md and say what is wrong in it or what needs to change.

Here is a comparison of the current versions of the skills and what I came up with:

| Skill | Original, words | Mine, words |
| --- | --- | --- |
| grill-me | 273 | **74** |
| tdd | 579 | **70** |
| handoff | 150 | **82** |
| prototype | 382 | **72** |
| domain-modeling | 422 | **79** |
| **Total** | **1,806** | **377** |
| **Average** | **361.2** | **75.4** |

**On average, the skill descriptions became 4.8 times shorter, or 79.1% shorter.**

Aw, I can't resist, and I'll tell you about a couple more skills that, in my opinion, are simply must-have.

I deliberately expanded the bugfix skill. The main message is clear: instead of fixing the bug right away, first write a test that reproduces it. Then fix the bug and run the test to check that it passes. But there is one more point. It is easier for an LLM to figure out how to fix a bug if it adds logging to the part of the code where the error occurs. After each fix, it can run the test and study the logs to understand whether the fix helped or whether the problem is somewhere else. I think you have had the experience where an LLM leads you in circles and reports that the bug has been fixed for the tenth time, but it is still there. In short, tests + logs = solving the problem.

And of course, the writing-plans skill is very much needed. Everyone knows that instead of asking an LLM to implement a big feature right away, it is easier to ask it to write a plan.md file with an implementation plan. Then in a new session you can ask it to execute the plan and update the status of the work in plan.md after each stage. This skill takes planning to a higher level: it clarifies the goal, the acceptance criteria, the constraints, and the important unknowns.

In total, I ended up with 18 skills. Here is the list:

| Skill | What it does |
| --- | --- |
| architecture | First fixes the goals, constraints, and key flows, and in an existing project checks its conclusions against the code and tests. Proposes module roles, interfaces, and the direction of dependencies, taking cohesion and complexity into account. Links important decisions and side effects to checks. |
| bugfix | Traces the error from the log to the relevant part of the code and the input data. Before making a change, runs a narrow regression check and records its failure. After a minimal fix, repeats the checks, studies the diff, and reports the exact results. |
| documentation | First studies the sources, settings, tests, and existing documentation. Updates the instructions and descriptions related to the task, relying on confirmed behavior. Checks links, commands, and paths, and explicitly marks unknown details. |
| domain-modeling | Reads the requirements, code, tests, and the terminology accepted in the project. Describes entities, relationships, transitions, rules, and edge cases, separating facts from assumptions. Compares the model with the current behavior and notes the questions that a decision depends on. |
| e2e-testing | Traces the path through the interface, API, background jobs, storage, and integrations. Runs the system and checks the user-visible result together with the state of the related components. Collects useful information about failures, cleans up test data, and reports the checks performed and the boundaries not covered. |
| git-worktrees | Checks the repository, the state of changes, the branch, and existing working copies. Creates a separate copy for the needed base and branch, then confirms that the work is happening exactly there. At the end reports the path, the branch, the check results, and the state of the temporary copy. |
| grill-me | Separates known facts from the unknowns that affect the decision. Asks one question at a time, one that helps choose between the possible options. Does not propose a solution and does not start work until an important uncertainty is removed. |
| handoff | Reads the task, the source materials, and any existing handoff. Records the confirmed status, findings, check results, risks, owner, and next steps, separating facts from what is unknown. Checks links and adds the update time with a time zone. |
| merge-conflicts | Studies the history, the conflicting changes, the code, and the related checks to understand the intent of each branch. Makes a small merged fix and runs the needed checks. Makes sure the conflict markers and unresolved paths are gone, then reports what was preserved. |
| performance | First measures the original performance and records the measurement conditions. Finds the bottleneck with a profiler and removes one cause at a time, preserving correctness. Repeats comparable measurements and keeps only the improvement that is larger than the usual spread of results. |
| prototype | Formulates a hypothesis, the expected success signal, and the assumptions. Implements only a small fragment that is capable of giving an observable result, and checks the normal, edge, and error scenarios. Compares the observations with the expected signal and notes what is still not proven. |
| receiving-code-review | Maps the review comment to the sources, diff, tests, and documentation. Accepts a confirmed comment, rejects an unsafe or unconfirmed one with an explanation and evidence. If the context is insufficient, asks for specific materials and does not change the code at random. |
| refactoring | Studies the conventions, call sites, tests, and existing contracts. Picks one confirmed structural problem and makes a small change. Checks that the results, errors, side effects, order, and edge cases did not change. |
| research | Clarifies the research question, its boundaries, and the requirements for timeliness. Checks the official documentation, sources, tests, and release notes when they are needed. Separates confirmed facts, conclusions, and the unknown, adding links next to the claims. |
| security-review | Checks how input data passes through authorization, validation, requests, commands, files, and external calls. Looks for common security problems in access, injections, secrets, logs, and error handling. Confirms findings against the code and settings, indicates the impact and the fix, without revealing secrets. |
| tdd | Clarifies the expected behavior and asks a question if the contract remains ambiguous. Adds a narrow check through the public interface and runs it before the implementation to confirm the expected failure. Makes the minimal change, reruns the checks, and studies the diff. |
| verification-before-completion | Picks and runs the full check related to the change made. Preserves the exact output and the exit code, studies the failures, and repeats the checks after fixes. In the report, states the commands, the results, and the remaining gaps, without claiming checks that were not performed. |
| writing-plans | Clarifies the goal, the acceptance criteria, the constraints, and the important unknowns. Studies the sources, tests, settings, and available commands to compose ordered steps with files and checks. Verifies that the links, commands, dependencies, and steps are confirmed and leave no requirement uncovered. |

The skills are collected here: [github.com/evgenyigumnov/skills100](https://github.com/evgenyigumnov/skills100/blob/main/README.md)
