---
title: Upgrade my own Spec Development
description: I was learning spec development here and there, and here's my take after listening to deeplearning.ai spec development.
pubDate: 2024-12-03
tags:
  - project
---

# My current Spec Development

## Components: 
- project skills: `add-user-stories`
- global skills: 
	- `plan-gen-evaluate`
	- `karpathy-guidelines`
- SPECS: 
	- AGENTS.md : this is where I document
		- preparations: 
			- read `PROGRESS.md`, `DECISIONS.md`, 
			- confirm the environment is working
			- review recent commits
		- project documentation: 
			- `tech-stack.md`
			- `architecture.md`
			- `verification.md` - formatting, lint, build, unit test, ui test
			- `product.md` - list of all the features. 
		- Working agreements: 
			- always plan first
			- value simplicity, readability, easy maintenance, challenge complexity
			- ... etc
		- validation
		- definition of done
		- session end checks: 
			- test, lint, 
			- update `PROGRESS.md`
	- FEATURE-LIST.json
		- I define here the behaviour, definition of done, state, and evidence
		- its like the list version of the feature's `requirement.md` and `validation.md`
	- `Design/BUTTON_DESIGN_README.md`
		- I do have specific readme files for designs, that I like to put under a specific folder, so that its progressive revealed to the agent. 

## My take 
after using it intensively for 2 months for my meowtivation app development... 
### What I like: 
- lazy prompting. It works! I just say: check whats the next feature that is not_started in the feature-list.json and it plans, wait for my approval, implement, validate, evaluate, fix itselfs. 
- using herdr + worktree, i was able to implement 2-3 features at the same time! But I hit my token limit every 5 hrs, thats annoying. 
	- I think I can replace them with branching + smaller commits, so I can just switch branches? No, it wont work since the terminall will be using the same folder, and 1 folder is stuck with one branch. 
- really durable, the agent will literally wait until the test are finished, and the app can build successfully before stop

### What I don't like: 
- I have to move my ideas from trello kanban board to the FEATURE-LIST.json... I think its making things slow. 
- slow, one change could be 30-60 mins. 
- feature list can be more refined with the help of agent questions. 
- It doesnt work well with design, sometimes I have to vibe with the agent and tell it what I want. 
# deeplearning.ai SDD
[samples github](https://github.com/https-deeplearning-ai/sc-spec-driven-development-files)
My note about spec driven development: [Spec Driven Driven Development](/unpublished-note/)

- `specs\`
	- `constitution\`
		- `mission.md`
		- `tech-stack.md`
		- `roadmap.md`
	- `YYYY-DD-MM-feature-name`
		- `plan.md`
		- `requirement.md`
		- `validation.md`
	- `backlog\`
		- `YYYY-MM-DD-database-choices`

and in every feature, every decision is recorded in the requirement. 
And during replanning, you check again the constitution. 
## My take: 
### What I like about the theory
- it automatically adds anything that you decided into the repo documentations. 
- Its also central with the constitution
- Since the roadmap is here, I dont need trello anymore for my **kanban board**! 
### What I dont like about the theory: 
- you can change decision in the future, so your old feature acts like a **context decay**.
- your bigger, more general decisions can be drown in the one of the feature requirement's md


# Their main differences 

- I put the Mission in the README.md. 
- my spec is more restrictive: im telling the agent how to do things, as deeplearning.ai especially told me not to do that. 
- mine dont save the `plan.md` of every feature, thats just junk imo. 
- I documented all my imporant decisions in `DECISIONS.md` while deeplearning document them in the feature's requirement. Im making my decision general, while the decision in deeplearning.ai is feature specific. 
- I am missing the `backlog\` where I can store there the research that I discussed with agents before.
