# Human-centered software development - v0.1
## What is software development?  

Most software is not an objectively ideal solution to a problem, because almost no problems are well-defined, single-objective problems. Even in the simplest cases, the needs software must meet are multi-objective optimization problems, requiring decisions about trade-offs and the selection of one of many Pareto-optimal solutions. Even more often, the problem space contains a collection of subjective preference problems: an unstructured, often contradictory set of needs, wants, and feelings from various user groups.  

Thus, software development is a long-term, collaborative, and creative process combining learning, experimentation, and human expertise to create and continuously improve solutions to selected problems, specific to a certain context and user group.  

Today, advocates of semi-autonomous AI-centered software development raise - and try to answer - multiple questions about software engineering starting from real or assumed capabilities of LLM coding tools. Humans are often an afterthought, or worse, treated as a “bottleneck” to be removed.  

It’s only fitting to ask ourselves: what are the fundamental principles of human-centered software development? (Or as we used to call it until now: software development.) Some of these were initially collected over the last 60 years through cumulative experience and became well-known best practices. Other points are fundamental principles that we always adhered to, often without the need to spell them out, since they were never questioned - until they were. All of these are independent of languages, use cases, and coding tools. They survived multiple major paradigm shifts, and there’s no reason to believe they should not survive the current one.  

The following are deliberately unorganized thoughts in raw form. Collecting our collective wisdom should be a collective endeavor; thus, this initial version is intended to inspire contribution rather than serve as a finished manifesto.  

## The role of Software Engineers[^1]  
 - We still value individuals and interactions over processes and tools.  
 - Engineers should be empowered by their tools, not disenfranchised or replaced.  
 - Humans being a core part of the software development process is not a problem to solve.  
 - Deeply understanding code has a relatively fixed pace. As the amount of code to check increases, the depth of verification decreases.  
 - The developer experience of reading and verifying AI-generated code is significantly different from writing code. As such, there should be discussions around preferences before reassigning people to different roles.  
 - Tools meant to reduce work should not create more work downstream.  
 - A work environment supporting maintaining flow state has inherent value.  

## Decisions  
 - Writing code is thinking.   
 - Software development is a continuous stream of decisions implemented as code.  
 - Whoever writes the code is being confronted by the questions that need decisions.  
 - Often the surfaced decisions need further learning first.  
 - Replacing the “blocked-learning-discussing-deciding-implementing-evaluating” cycle with immediate implementation is always the wrong choice regardless of tools being used.  
 - No engineering team can take responsibility for implementations where they effectively did not take part in the learning, discussing, and deciding phases.  

## Learning  
 - Continuously learning as a Software Engineer is better than being continuously de-skilled.  
 - Being blocked, failing, and the friction of not knowing things yet are all useful parts of active learning.  
 - Domain knowledge, technical knowledge, and implementation knowledge are all valuable assets for Software Engineers.  
 - Developing software successfully is inherently tied to the organization’s speed of learning.  
 -  Learning quickly requires being focused on the smallest possible number of problems, developing hypotheses for their solutions, and validating the solutions through short feedback cycles. Short feedback cycles are only possible by shipping small batches. Shipping large batches, even if done quickly, significantly reduces learning.  
 - Humans collaborating with other humans, learning from other humans, and asking for help from other humans are a core part of organizational and individual learning.  
 - PR-based code reviews are for creating shared understanding within teams, not for verifying correctness of implementation.  

## Outcomes and measurements  
 - Lines of Code or number of PRs are not relevant metrics. Number of features shipped isn’t either.  
 - Maintainability, security, and avoiding unintended consequences are important.  
 - Typing code has not been what took long during software development for a long time now. If the amount of code being shipped during a fixed time window significantly increases, that always means that other steps of the process (learning, discussing, deciding) have been skipped.  
  
  
[^1]: In the following document, for lack of a better term, Software Engineer or Engineer is used broadly to represent every “tech” and “coding” role, including [Software | Frontend | Backend | Full-stack | Database | Data | Cloud | Platform | AI | ML | GIS ] [Engineer | Developer | Analyst | Architect | Scientist ] roles and many others. 
