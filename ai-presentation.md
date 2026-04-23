## Goal
The goal is to create an AI presentation. short and sweet that captures attention. no bullshit, but generic hands on tips that will maybe open the apetite of the audience to learn more. don't want to focus on specific tools, like how to use antigravity or how to integrate model X into workflow, because tools are evolving and want to focus on the basics that stay relevant and produce a mental shift in how ppl approach llms. also, maybe the main theme is to treat the llm how you would treat a human: new conversation -> giving all the context. have a large complex problem, don't tackle it.. split it into smaller pieces first. have a vague idea? refine it, talk about it with your friends before jumping in to implement it.

## Context
I am going to present it in person at an automotive IT company. I have a one hour slot I deal it'll be like a 30 minute presentation maybe maybe some interactive demo for five minute and the Q&A.

### who am i
I myself am a developer that uses AI for used it for the past 2 years now integrates it in almost anything that I do

I am keen on making things efficient and making this scalable with ai

I don't want to position myself as expert mainly because there's no way to measure Ai expertise now and because I want to be close to the people.  I do want to say that I'm a normal person, someone that it's Within Reach so basically I'm just like you.. I learned something new and I want to share it and let's talk about it.

### audience
the audience is mixed. there wil be 50-70 ppl, both technical (dev, tech leads) and non technical (management). Some of the technical ppl are skilled and maybe deep into ai stuff, but most are basic users, maybe that have just used a web based chat gpt copy-pasting strategy until now. they, as a company, have access to copilot (integrated in vscode). they have their own ai tool/agent (with all the bells and whisels, like creating your own subagents) called "vio", and they can customise agents that they can then use within copilot in vscode.

## topics
 - llm -> what are they?
 - context
 - efficiency
 - interview approach
 - artefact strategy
 - agent.md


## LLMs
I want to say that it is not deterministic. if you ask the same question in 10 different sessions, you might get different answers. maybe add a stupidly exagerated example here (like 2+2=4, but in 10% of cases it can equal 5, or maybe one of the examples with counting the letters in the word). for the 2+2 a google search with autocompmlete will highlight that the best suggestion is 2+2=5 by radiohead.
 - key take aways:
  - non deterministic. it's not "right". it does pattern maatching. definitely sohuld be the pillar for "no one shot strategy".
  - the simpler the prompt, the more accurate the answer. more complex prompt -> more variety and more ways to scrue up.-> this leads to the next "memory" topic, where the actual prompt is the sum of all your previous conversation.

## Context
I want to highlight that llm's have no "memory". when chatting with it and sending the 10th message, it has to read all of the messages in order to have context. I didn't understand this at the beginning myself. 
normal funny examples/analogy:
 - like talking to an alzheimer guy. he woudln't remember the previous message, so you always have to give them all the context. (or a better funny real world analogy if you find)

limitation: context spoofing. the bigger the context -> the actual prompt is more complex -> the answer can be more off.
maybe a funny example (screenshot, or full demo) of the google autocomplete searh bar. if you search for something simple like "can I" and let google give suggestions. if you enter more than 20 words, there will most likely won't be any suggestions, because the prmopt is too complex.

bulding on top of this, ppl usually use the same conversation/context for more than one things. the mental model is that. you're in a whatsapp chat with the llm and don't realise that you should end the chat and open a new one for each different topic you are "discussing" with it.
can have an example where you're using chatgpt to plan your rome trip. you start by setting the dates, then continuing with hotels, then you set highlgihgts, and then you ask it "what if I go to paris istead?". it works, it has some context about you wantig a vacation, maybe it remembers the dates, but also, it made the context more complex and maybe a new session from the ground up with the new data would be more accurate.

 - key take away: fresh session is always better, because there is no context spoofing.
 - question: if you want to ask about paris, why do you also ask it about rome? -> highlighting unnecessary data that is being send that cossts more. moving into the next chapter

 ## tokens
 tokens are the measurement units. to simplify it, we can think of 1 tokekn = 1 word. 
 it's not only for "words", it's also for actions that it can do for you. like searching the web, or parsing a document, or creating an image.
 dos and donts:
  - instead of feeding it large docs, you can either manually copy-paste only the right paragraphs, or you can provide it with a tool/script/skill so that it doesn't need to read all of it. example: instead of saying "read this contract and see if it's ok" you can be more accurate in terms of prompting and in terms of context: "using the search tool, identify the paragraphs in this contract that refer to payment. summarise them in a bullet point list and then highlight the red flags". less tokens, better results.


## interview approach
a very simple thing that you might already do. some tools have already integrated this into the normal flow, some have created skills for it, but the simple mindset is this: when I have an idea, it's usually best to talk about it, ping back ideas and maybe explore alternatives along the way in order to consolidate it. use the "interview" approach to tell the llm to ask you more info about the knowns and unknowns of your idea. instead of "I want to build a house. let's do it!", you can say "I want to build a house. help me create and refine an implmenetation plan. first, ask me all the questions you need in order to get all the context." - it can be as simple as that and it makes a great difference.

## artefact strategy
since the llms have no memory, you might want to preserve your context. a very good idea is to have the chat sessions to generate an artefact. usually this would be a markdown file, since it's easy to read/write by both humans and llms and takes less space (tokens). this can be an implementation plan for example. this way, you can close the chat session, open a new one, feed it the artefact and the new session has all the needed info in a fresh context.
usually, you can refine the artefact in order to get it in the best shape possible before "saving".

## shifting to planning
the more clear the plan is, the easier is for the llm to not halucinate and to do what you want it to do
it's more important to create a plan - that actually transfers your thinking/logic to the llm - that to execute. the execution can be trivial if all the requirements/details are set.
you should evolve your initial idea with the interview approach. then, create an implementation plan artefact. after that, feed that implmenetation plan into other modes to refine it. after a couple of iterations, you have the bullet-proof plan that you can the use for implementation. Changing requirements mid development is costly and chaotic.

## agents.md - (only if it can be related to the other topics and only if we have time)
llms can read/search the entire codebase of a project to get context. but it's costly. it's not fast, it can have different results. what if there was a way of adding a map of the project for the llm? like a readme for llms? an artefact that can be shared across llm sessions and that is a part of the project. it's not a part of the agent, it's not part of the system prompt, it's part of the project. and it is team owned. it evolves with the project.
it can describe the project, the tech, the tools used, even map decision that guide development (like we're using framework X and not version Z. don't use anything else) 