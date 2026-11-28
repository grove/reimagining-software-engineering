---
layout: essay
title: "Managing abundant execution and scarce judgment"
description: "How to direct engineering work when implementation capacity exceeds the capacity to make good decisions."
permalink: /essays/managing-abundant-execution-and-scarce-judgment.html
order: 5
---
# Managing abundant execution and scarce judgment

*What happens when we can produce changes faster than we can make good decisions about them?*

Consider a team responsible for a subscription product. Several customers have asked for more flexible billing arrangements. Until recently, the team could afford to investigate and implement perhaps one substantial change at a time.

Now its agents can produce credible implementations of several alternatives in parallel. One supports partial months. Another introduces account credits. A third allows customers to move between billing schedules.

The implementations arrive on Thursday. By Friday, the engineer who understands the billing system is still working through what happens when a customer changes plans halfway through a disputed invoice. The product manager needs to determine which arrangements the company actually wants to offer. Someone in finance needs to establish how the changes affect reconciliation.

The team has acquired considerable implementation capacity. It has not acquired a corresponding ability to make these decisions.

Producing another six implementations over the weekend would probably make the situation worse.

## Find out what people are being asked to decide

When a senior engineer spends most of the day reviewing agent-produced changes, the natural response is to improve the review process. Better review agents, smaller pull requests and more thorough descriptions can help.

But consider what the engineer is actually doing.

Some reviews require her to recognize a violation of an established architectural rule. Others require her to reconstruct a business rule that nobody has written down. Occasionally, she discovers that the change embodies a product decision nobody has made.

These are different kinds of work.

The architectural rule might become an automated check. The business rule might need to be recovered from earlier decisions and made available to everyone working in the domain. The unresolved product question needs somebody with the authority to settle it.

Sending all three through a better code review system leaves much of the underlying problem intact.

Look at a handful of changes that recently required experienced human attention. Find the questions that occupied that attention. Which already had answers? Which could have been answered through better evidence? Which required a legitimate decision about what the software should do?

The answers suggest different investments.

## Avoid producing work that has nowhere to go

Suppose two people in the billing team can devote a combined ten hours a week to difficult billing decisions. The team reserves three hours for customer problems and unexpected findings. If an ordinary proposed change requires about forty-five minutes of their attention, the remaining capacity is enough for roughly nine such decisions.

There is little reason to routinely produce thirty changes requiring their judgment.

The numbers are illustrative. What matters is that the team knows something about the capacity available to receive the work it commissions.

This does not mean agents should sit idle whenever people are busy. They could investigate why billing decisions repeatedly require the same specialists. They could establish missing examples, improve the means of verification or examine whether some of the requested functionality is necessary.

The work should be chosen with some regard for what the organization can use.

There is a particular danger in treating agent utilization as an objective. An inexpensive agent run that produces a plausible architectural proposal can create an expensive obligation for somebody else to determine whether it is sound. Ten such proposals may represent more work for the organization than doing nothing.

## Spend judgment where it changes something

A useful distinction is between decisions that have already been made and decisions that still need making.

Consider a change to the calculation of an account credit.

If the credit policy is established, its meaning is accessible and the implementation can be checked against independently established expectations, the team should investigate why an experienced engineer needs to approve every change of this kind.

If the proposal introduces a new kind of credit that expires under particular circumstances, there is a different question. The company needs to decide whether it wants that policy and whether customers will understand it. Better implementation machinery cannot make that decision legitimate.

The first kind of work deserves investment in delegation. The second deserves good preparation for human judgment.

A decision can be prepared well without being made on somebody's behalf. An agent might recover the relevant customer agreements, identify the circumstances under which two proposed policies differ, and calculate the implications using reviewed examples. The person responsible for the policy can then concentrate on the actual choice.

This is a better use of that person's time than asking them to infer the choice from several hundred lines of generated code.

## Give different work different routes

A team need not establish an elaborate governance system. It can begin by distinguishing three routes through its existing workflow.

| Kind of work | Appropriate route |
| --- | --- |
| The intended behavior is understood, the consequences are bounded, and adequate checks exist. | Proceed within established authority. Escalate departures from those conditions. |
| The intended behavior is understood, but the evidence needed to establish correctness is missing. | Investigate or improve verification before committing to delivery. |
| The intended behavior, acceptable risk or underlying commitment is unresolved. | Prepare the relevant decision for its accountable owner. |

These routes may change during the work. An apparently routine change can reveal an unresolved question. A difficult decision, once made, can establish a rule under which many subsequent changes proceed.

The investment is in making the boundary increasingly clear.

[The ability to delegate](https://grove.github.io/engineering-that-compounds/essays/the-ability-to-delegate.html) develops this argument from the perspective of individual engineering tasks. At the organizational level, it also changes how much work teams should commission and how they allocate scarce attention.

## Make the decision smaller

Suppose the billing team wants to compare five proposed approaches to partial-month charges.

The expensive way is to build five complete implementations and ask the finance specialist to evaluate them.

A more economical approach might be to find three customer situations in which the proposed policies produce different results. Compare those results first. Perhaps two approaches violate an existing commitment. Another creates an accounting complication the company does not want to accept.

The remaining approaches may deserve more detailed implementation.

The point is to reduce the amount of material a person must understand before making a consequential choice. Sometimes that means a working prototype. Sometimes it means a table containing six numbers and an explanation of how they were derived.

For every proposed alternative, ask what somebody would need to learn from it that they could not learn from a less expensive representation.

Cheap implementation makes it easier to build convincing demonstrations. It does not make a demonstration the cheapest way to answer every question.

## Do not optimize away the opportunity to understand

There is an uncomfortable consequence of successfully reducing routine intervention.

The experienced billing engineer may have developed her judgment through years of investigating ordinary changes. If all familiar work disappears from her colleagues' days, how will they develop comparable judgment?

The team could retain manual review for educational purposes. It could also find better ways to develop understanding: working through unfamiliar customer cases, predicting the consequences of a proposed rule, diagnosing a failure without being shown the answer, or participating in decisions about the domain.

These activities consume some of the attention the team has recovered. That may be a worthwhile use of it.

The objective is not to minimize every human interaction with software. It is to avoid repeatedly spending valuable attention on work that does not require it, while developing the understanding needed when something genuinely difficult happens.

## Manage the constraint you have

An engineering manager might begin the week by asking four questions:

- Which valuable outcomes are currently waiting for a decision?
- Which recurring decisions should no longer need to be made individually?
- Which investigations would make a consequential decision easier?
- How much new work can the organization responsibly absorb?

The answers may justify commissioning fewer implementations, even when producing them is inexpensive.

They may also justify giving an agent a more ambitious assignment: establish why the same billing ambiguity keeps reappearing, or determine whether a simpler commercial arrangement would eliminate it.

The capacity to exercise judgment can improve. Better understanding, evidence, architectural boundaries and delegated authority can make subsequent decisions less expensive. Some decisions can disappear entirely.

That is where an opportunity for compounding lies.

An organization that spends its new implementation capacity creating an increasingly expensive queue of decisions has solved only part of its engineering problem. An organization that uses some of that capacity to improve how decisions are made can begin to change the economics of the whole system.
