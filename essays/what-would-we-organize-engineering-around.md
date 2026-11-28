---
layout: essay
title: "What would we organize engineering around?"
description: "What happens to the unit of work when a software change is only one possible answer to a problem?"
permalink: /essays/what-would-we-organize-engineering-around.html
order: 1
---
# What would we organize engineering around?

Imagine a company that rents equipment to building contractors. Customers frequently need a machine for another day. At present they telephone the hire desk, where someone checks the next booking, agrees a new return time and adjusts the bill. A product manager has put self-service extensions on the backlog.

There is nothing particularly strange about this way of organizing the work. The change might require coordination across several services, a design, testing and a release. It competes with other expensive changes. Once the company has decided it is worth doing, a team can reasonably be given the job of implementing it.

Now suppose the cost of producing and verifying several credible changes has fallen considerably. What should the team be given?

## A question instead of a feature

The request is for an extension button, but the difficulty arises because the company has made two commitments about the same machine. The current customer wants it for longer; the next customer expects it to be available. There are other ways of resolving that conflict. The company could offer a substitution to the next customer, sell a more flexible rental period, reserve some spare capacity or ask for an earlier indication that a job is running late.

Some of these options might be much more valuable than the requested button. Some would involve changes to the company's commercial arrangements, not just its software. Giving a team a button to build gives it little reason to investigate them.

In the present arrangement, prioritization often takes place before a team knows enough about a proposed solution to say whether it is worth the effort. This is understandable when exploring an alternative means doing much of the work of building it. A sketch or a discussion is often all we can afford. If the cost of obtaining useful evidence changes, it may become sensible to postpone that commitment.

The company could give the team a question instead: how can we accommodate customers whose jobs run late without making the next customer's reservation unreliable?

That assignment might end with an extension button. It might end with a change to the terms of hire. It could even end with the discovery that the costly calls come from one depot whose booking information is frequently wrong.

## What would a team be responsible for?

A team responsible for implementing the button needs access to requirements and the parts of the system it must change. A team responsible for the question needs something more. It must be able to see the circumstances in which extensions are requested, learn what the hire desk does when a conflict occurs and understand the obligations the business has made to each customer.

It also needs a way to obtain decisions from people who are entitled to make them. An engineer can demonstrate that reserving spare machines would make extensions easier. The engineer cannot decide on the company's behalf how much idle equipment it should pay for. Nor can an AI agent decide that an existing reservation is less important than a more profitable extension.

A different organization of engineering therefore requires a different relationship with the rest of the company. A product manager who used to spend much of a week ordering proposed features might instead spend time clarifying which problems matter and settling choices exposed by the investigations. Operational colleagues would have to be involved while alternatives are still open, rather than asked to approve a completed implementation.

The team might retain responsibility for the rental problem after the initial change goes live. But it should not be entitled to keep changing the software indefinitely. Its next investigation should depend on whether the remaining problem is worth solving.

## The cost of answering questions

Giving teams questions is not a new idea, and it does not by itself make a team more effective. An investigation can consume months, produce interesting diagrams and leave the hire desk exactly as busy as before. A known change with a well-established benefit may still be best assigned as work and delivered directly.

The possibility worth examining is a change in the mix. A reliable method for comparing proposed changes could make it economical to investigate questions that are currently settled by assumption. A reliable delivery process could then carry out a decision without reopening the investigation every time the same kind of change is needed. This is one way that a software farm and a software factory might complement each other.

There is another constraint: the people whose judgment is needed to resolve the questions. If three agents present twenty plausible ways of changing a hire contract, they have not necessarily helped a busy operations manager. The team may need to eliminate dominated options, explain the differences in a form that can be understood and seek a decision only where the alternatives embody a genuine trade-off.

Imagine that the first useful improvement is not a feature at all, but a way to answer questions about the availability and commitments of the fleet. The next investigation, perhaps into transfers between depots, can begin with information that the team previously had to gather by hand. Better information may also let the team undertake changes without involving a depot manager each time.

That would be a more interesting result than faster implementation of the extension button. The work on one question would have changed the cost of answering another.

The underlying idea is developed further in [When the farm studies the factory](https://grove.github.io/engineering-that-compounds/essays/when-the-farm-studies-the-factory.html). Here the question is about the organization that would make such investigations ordinary. Would it still make sense to give permanent teams a list of features, or would some of them be better organized around parts of the business that need to be understood and improved?

The rental example is hypothetical. It assumes a substantial fall in the cost of exploring and verifying alternatives and a business willing to reconsider its own procedures. If either assumption fails, the conventional assignment may remain the economical choice.
