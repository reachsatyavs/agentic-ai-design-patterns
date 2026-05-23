# Learning Agentic AI Design Patterns - A Human Parallel

As a curious learner, I am always trying to understand new concepts, new technologies, now the buzz word AI and how they can be applied to real problems.

Artificial Intelligence, at its core, is a form of intelligence that mimics how humans think and learn. When I first started exploring concepts like LLMs, AI Agents, Agentic AI, and design patterns, it felt overwhelming. But the more I spent time with it, the more I realised these ideas are not far from how every human being naturally learns, grows, and solves problems.

What follows is purely my personal perception, my attempt to draw that parallel wirth human, in my own words.

Would love to know if others feel the same, or see it differently.

## Usecase I am working

I am working on a project that has a use case which requires AI to analyze a certain document and give an opinion and do some action as required. Well, In the current world, if we do not have AI as part of any solution, it is looked at with raised eyebrows, and people will ask why not use AI for this.

Coming back to my use case, today most of us use ChatGPT or Gemini or Claude etc. to upload a document and get feedback or an opinion.

If I have to do the same using a program, I will have to use an API and write code to upload the document and get the feedback. This is a very basic way of using an LLM as an API.

But what if I want to do more than that, like I want to analyze, make sure I am getting the analysis as per certain guardrails, just not some random analysis from the AI and validate it too, and then I want to take some action based on the analysis, like send an email or create a calendar event or do some other task. On top of this, throw in security, privacy, and other concerns as well.

So here is my understanding about what is AI, LLM , Agentic AI in parallel to human. Not a formal definition, just my perspective as a learner.

## What Is AI

Think of a child learning to walk.

Nobody teaches the child with the rules of balance or the very concept.

The parent or near and dear ones are probably holding a child's hand, encouraging, celebrating every small attempt, gently picking the child up after every fall. The support is warmth and gentle, not instruction. The actual sense of balance probably happens entirely within the child, through repetition, trying, falling, and adjusting, repetitively until the ability becomes automatic.

The child then takes these learnings to new situations like climbing stairs, slopes, running, dancing.

That loop and observe, recognise patterns, reinforce what works, apply to new situations, is probably how intelligence grows over a period of time rather than in one instant. And we keep growing.

AI probably works the same way I believe. As we know, an AI system is fed enormous amounts of han generated data in the form of text, voice, images, audio, video. It finds patterns. It generates an output. Then a human responds, not by writing rules or explaining theory, but simply by saying yes, that is good or no, that is not quite right.

The humans are probably saying..this is good, ooh no, this is bad.. and this loop, repeated not thousands but millions of times, is probably what I believe is Reinforcement Learning from Human Feedback, or RLHF, fondly known as. The human is not the instructor. The human is probably the encouraging parent here, responsive, and guiding through feedback rather than through rules. Over time, the system learns to produce responses that are accurate, helpful, and reliable.

The honest difference between the child and the system is probably:

The child experiences the world through senses, warmth, compassion, empathy, feedback, supervision, guidance and most importantly through human connections.

The AI system only reads, listens or sees about those experiences in the form of binary data, in the vast record of everything humanity has ever written down.

Whether this gap matters and by how much, is probably an open question honestly.

Probably this gap is what makes us human and keeps us superior :)

## What is LLM

An LLM, a Large Language Model, often named THE Brain, is what you get when we teach the system to learn from the entire written output of humanity. Every book, article, conversation, research paper, code and every other piece of information ever in the form of text, image, audio and video where it finds patterns across all of it, and probably locked and sealed forever after it has learnt.

It is probably not wrong to say that an LLM is like a student who has read every book in the library, and can answer any question based on the information he/she has read. But on the contrary, the student is locked in a room and cannot go out to experience the world, cannot talk to people, cannot learn from real life experiences, and once he has learned everything, he cannot learn anymore, until the next version of it is released with more data and more learning. But next version is not him/her :(, it is a new student all over again. And one can talk to the student only through a window, the interface that we are all used to like ChatGPT Web interface, or API, or some other interface.

The example of that obedient student is the various models like ChatGPT 5.4, GPT 4.0, Gemini 1.5, Gemini Pro, Claude 2.0, Claude Pro etc.

## What Is an AI Agent

Going back to my problem statement, I just do not need an answer from the LLM. I need it to:

- Analyse a document against certain guardrails
- Make sure the analysis is repeatable, trustable and validatable
- Then act, send an email, create a task, trigger a workflow

And an Agent is a program that just does this.

Similar to any human professional, a doctor, a lawyer or an analyst, who is trained to do a specific job, an AI Agent is a program designed to perform a specific task or set of tasks autonomously. But just as a doctor draws on years of medical knowledge before making a decision, an AI Agent does not reason on its own. It talks to an LLM, the knowledge and reasoning engine behind the scenes, sends it the relevant input, gets back an analysis or a decision, and then acts on that. The agent is the professional. The LLM is the expertise the professional consults before every move.

## What Is Agentic AI

When multiple such agents work together, each with a specific goal and role, coordinated toward a larger goal, that is Agentic AI.

It is like a team of professionals working together to achieve a common goal. Like we have a scrum master, development manager, developers, testers, designers, etc working together to deliver a software product. Each has a specific role and responsibility, but they work together to achieve the common goal of delivering a high quality software product.

Now, the next question is, how do we make sure that agents are doing the right thing, following the guardrails, and not doing something that we do not want them to do.

This is where Agentic Design Patterns come into picture. Agentic Design Patterns are basically design patterns that help us to design and build AI Agents and Agentic AI systems in a way that they are safe, reliable, and aligned with human values and goals.

## The Design Patterns — And Why They Feel Familiar

Instead of asking the AI to give us an answer in one shot, we use agentic workflows (or design patterns), like Reflection or Planning or ReAct (Reasoning + Acting) to give the AI the ability to think, test, and refine its work before delivering a final result.

At first it was a bit confusing to understand why we need these design patterns, but then I realised that these patterns are not new, they are just a formalisation of how we humans naturally think and solve problems.

ReAct and Reasoning looked the same to me as Planning and Tool Use too looked similar to me..

But as I tried to reason more, I have a feeling that, they are not new ideas invented by engineers, rather they are the same principles that thoughtful humans have followed for centuries.

Now, below table is my attempt to draw a parallel these few design patterns and how humans for centuries have been using the same principles to solve problems, make decisions, and achieve goals.

## Agentic AI Design Patterns — Human Philosophy and Examples


| Pattern     | What the agent does                                                            | The human equivalent                                                          | Real-world example                                                                                                                                                 |
| ----------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Reflection  | Generates a draft, has a critic review it, rewrites until approved             | A student who always shows work to a guru before submitting                   | Writing a Python function → critic LLM reviews for bugs and edge cases → agent rewrites → approved                                                                 |
| Tool Use    | Reaches for the right external resource when its own knowledge is insufficient | A wise person who knows when to consult an expert or use the right instrument | "What is NVIDIA's stock price today?" → agent calls a live stock API → gets current price → answers                                                                |
| Planning    | Writes the full plan before touching anything                                  | Breaking down a big goal into small ordered steps before beginning            | "Research Python jobs and salaries and write a report" → agent writes: Step 1 search jobs, Step 2 search salaries, Step 3 synthesise → executes each step in order |
| ReAct       | Reasons first, takes one action, observes the result, then reasons again       | Think before you act, and let every result shape your next move               | "Compare GDP of India vs USA and calculate the ratio" → search India GDP → observe result → search USA GDP → observe → calculate ratio → answer                    |
| ReWOO       | Gathers all information upfront, then executes decisively                      | Do your research thoroughly before you commit, then act without hesitation    | "Find Python TIOBE rank, job count, and India salary" → planner emits all 3 searches at once → all run in parallel → solver writes the report                      |
| Multi-Agent | Delegates to specialists, each doing what they do best                         | Reach out to the right experts, no single person can master everything        | "Write a market report on Python" → Research Agent gathers facts → Analyst interprets → Writer drafts → Reviewer approves → Coordinator publishes                  |


