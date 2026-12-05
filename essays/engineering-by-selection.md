---
layout: essay
title: "Engineering by selection"
description: "Compare credible solutions before committing to one. What would selection require, and which choices must remain with people?"
permalink: /essays/engineering-by-selection.html
order: 2
---
# Engineering by selection

A community theatre has a problem with sold-out performances. People cancel their reservations on the day, yet seats remain empty. The box office maintains a waiting list and spends the afternoon telephoning people who may no longer be interested.

The theatre wants to improve the situation without making people watch their phones all day. An engineer could ask how the waiting list should work and then implement the answer. But the theatre has several plausible answers, and the differences between them matter.

Suppose it were cheap enough to develop credible alternatives before choosing among them.

## What would we compare?

One possibility is to offer each freed seat to the first eligible person on the list and give them a short period to accept. This has an appealing notion of fairness, but a series of unanswered offers could leave a seat empty.

Another is to notify several people and let the first to respond have the seat. That may fill seats more quickly, but gives an advantage to people who can interrupt their day and respond immediately.

A third is to ask waiting customers in advance whether they would take a seat at short notice. The theatre can then allocate some seats without waiting for another response. This might be convenient for local customers but unsuitable for someone who needs to arrange transport or childcare.

The theatre could also do something simpler: offer returned seats for sale at a predictable time each day and stop maintaining a waiting list for certain performances.

If the relative cost of designing and verifying these arrangements changed, a team might compare their behavior rather than spending most of its available time building one. Some comparisons would need no software. Old booking records might establish how often seats are returned late. A conversation with customers might reveal that an offer received an hour before a performance is of little use. A model could compare how different allocation policies respond to the same sequence of cancellations.

Only where the choice depends on actual interactions would it be worth making something that people can try.

## Selection is part of engineering

It is tempting to imagine asking an AI system to produce several implementations and then choosing the one that passes the most tests. That can be useful when the differences are technical and the intended behavior is already established. In the theatre example, however, the alternatives embody different ideas of what a good outcome is.

What happens if the theatre fills more seats but systematically disadvantages people who work shifts? What if a policy reduces the box office's work by transferring the inconvenience to customers? What if the most efficient arrangement makes people less willing to join the waiting list in the first place?

The person choosing among the alternatives needs to know these things. The choice cannot be made credible simply by making all the alternatives pass tests written to their own specifications.

There must be some basis for comparison independent of the alternatives themselves: the theatre's commitments to its customers, observed cancellation patterns, agreed rules for allocation and examples of difficult situations. The same questions should be put to every proposal, including the option of doing nothing.

Even then the answer may not be determinate. The theatre may have to decide that it would rather leave an occasional seat empty than favor people who can reply to a notification within seconds. That is a legitimate choice. It should be made by the people accountable for the service.

The theatre need not authorize three production systems in order to learn which allocation rule is promising. It could first investigate what people actually need, then compare small credible representations of the alternatives under a few agreed scenarios. A comparison may expose a question of fairness that only the theatre can settle. Someone must decide which rule the theatre will commit to before engineering takes responsibility for delivering it.

[Adaptive Agentic Software Engineering](https://github.com/grove/adaptive-agentic-software-engineering) describes how to carry an authorized outcome through delivery, preserving acceptance and the evidence needed to recover unfinished work. [Self-Steering Software Engineering](https://github.com/grove/self-steering-software-engineering) explores how technical findings can lead to a better route to that outcome. Neither eliminates the need to distinguish an exploratory assignment from a commitment. [Adaptive Value Creation](https://github.com/grove/adaptive-value-creation) considers what happens when the engineering findings and product decisions arrive at different times. If the theatre changes the allocation rule, affected prototypes and their comparisons need reconsideration; a passing check against the old rule settles nothing about the new one.

## The burden of alternatives

Selection is work. Producing five plausible candidates instead of one can be a poor bargain if each needs a week of expert scrutiny. It is worse if the organization subsequently maintains all five.

The promising arrangement would involve spending progressively more attention on progressively fewer candidates. Eliminate options that violate clear commitments. Use inexpensive evidence to separate those that are materially different. Examine the survivors closely where uncertainty could affect the decision. Retain a reason for the choice, not an inventory of everything that could have been built.

An experienced engineer would still have plenty to do. Establishing a useful comparison, spotting an overlooked obligation and understanding why a candidate is unsafe or needlessly complicated all require judgment. A beautifully finished alternative can be more misleading than a crude sketch when the assumption on which it depends has not been checked.

The longer-term possibility is that selection becomes cheaper too. If the theatre preserves the important booking scenarios, the reasons for its allocation rules and a reliable way of comparing different policies, the next proposal need not reconstruct those things. It could investigate group bookings or accessible seating with a better understanding of what the service already promises.

There is a relationship here to [The value of forgotten alternatives](https://grove.github.io/engineering-that-compounds/essays/the-value-of-forgotten-alternatives.html) and [Designing for decisions we haven't made yet](https://grove.github.io/engineering-that-compounds/essays/designing-for-decisions-we-havent-made-yet.html). The organizational question is whether it makes sense for some teams to devote more of their attention to forming alternatives and making good choices among them, rather than constructing a single solution.

The example is a thought experiment. Its conclusion depends on the cost of producing credible alternatives falling further than the cost of evaluating them, or on the organization learning to evaluate them more efficiently. If neither happens, building several solutions simply creates more work.
