---
layout: essay
title: "How to operate a software farm"
description: "How to select worthwhile questions, direct investigations and turn findings into useful decisions."
permalink: /essays/how-to-operate-a-software-farm.html
order: 6
---
# How to operate a software farm

*Making the investigation of worthwhile problems a regular part of engineering.*

Imagine a team responsible for purchasing software that notices buyers frequently reopen approved purchase orders. Each time, someone in finance has to determine whether the order needs to be approved again.

There are several tickets in the backlog. One proposes making the approval process faster. Another requests bulk approval. A third asks for better notifications when an order is reopened.

All three are reasonable requests. None addresses why so many approved orders are being reopened.

Suppose the team could afford to investigate that question while continuing its ordinary delivery work. It could examine previous orders, compare the changes that caused them to be reopened, recover the relevant approval policies and talk to the people involved.

Perhaps a change to a supplier's reference number is treated in exactly the same way as an increase in the amount being spent. Perhaps the purchasing policy makes no such requirement. The software may have introduced a distinction that the business does not need.

If so, a considerable amount of work could disappear.

The difficulty is finding a place for this kind of investigation in the ordinary operation of an engineering team.

## Give investigation somewhere to live

Engineering teams already investigate things. They diagnose incidents, explore unfamiliar technologies, examine customer problems and try to understand existing software.

Much of this happens in response to something that has already become urgent or has been selected for implementation.

A software farm gives continuing investigation a more deliberate place in engineering. It organizes the discovery and cultivation of understanding, opportunities and capabilities that are not necessarily associated with a committed change.

The farm complements the factory. The factory deals with work whose purpose is sufficiently understood to carry through to a result. The farm investigates questions whose answers may change that work.

There need not be a separate team, platform or collection of permanently running agents. A small product team might maintain two or three active questions alongside its delivery work, with people responsible for making use of what is learned.

The distinction concerns the purpose of the work.

An investigation can finish successfully without producing a change to the software.

## Cultivate questions rather than complaints

There are plenty of potential starting points for an investigation:

| What we notice | A question worth asking |
| --- | --- |
| The same manual correction is made every week. | What creates the need for this correction? |
| Several customers request similar configuration options. | Which underlying differences actually matter? |
| A service repeatedly causes problems during otherwise unrelated changes. | Does the dependency need to exist in its present form? |
| Experienced engineers keep answering the same question. | Why can other engineers not establish the answer independently? |
| An old proposal was rejected as too expensive. | Have our capabilities changed enough to make it worthwhile? |
| A surprisingly difficult change went smoothly. | What made it possible, and where else could that be useful? |

The last two are particularly easy to neglect. An organization can become very good at noticing failures while overlooking the opportunities created by its successes.

Do not turn every observation into an investigation. Most are too small, too speculative or too poorly connected to an outcome worth pursuing.

For the purchasing team, the repeated reopening of orders is interesting because it interrupts buyers, consumes finance capacity and delays purchases. There is a credible reason to spend some attention finding out what is happening.

## Maintain a small portfolio of questions

An investigation benefits from a short description of the decision it might inform. The purchasing team's description could look like this:

**Question:** Which changes to an approved purchase order genuinely require renewed approval?

**Why it matters:** Reopening orders delays purchases and creates recurring work for finance.

**Possible decisions:** Change the approval policy, correct its implementation, remove unnecessary approval requests or retain the existing process.

**Evidence needed:** Reviewed examples of reopened orders, the current policy, relevant contractual obligations and the experience of buyers and finance staff.

**Owner:** The person responsible for purchasing policy, supported by an engineer familiar with the order system.

**Boundary:** Investigate using permitted historical records. Do not change live orders or approval requirements.

This is enough to direct useful work. It leaves the investigator considerable freedom to discover that the original question was poorly framed.

It also gives the team a reason to stop. Once there is enough evidence to choose among the relevant alternatives, additional investigation must justify itself.

A portfolio of thirty interesting questions is not necessarily better than a portfolio of three consequential ones. The organization must be able to receive the answers.

## Give the farm access to the problem, not just the repository

An agent examining the purchasing system might discover that all changes to approved orders pass through a common state transition.

That tells us how the system behaves. It does not tell us why that behavior exists or whether it is appropriate.

The investigation needs access to the things the software represents: the purchasing policy, supplier arrangements, examples of legitimate order corrections, and people who know what an approval actually means.

This is one of the more important differences between operating a software farm and running a continuous code analysis tool.

A repository can reveal considerable complexity. It cannot reliably distinguish necessary complexity from unnecessary complexity without evidence about the world in which the software operates.

Give investigations access to relevant information, with appropriate restrictions on sensitive data. Give them a route to ask people questions. Preserve where consequential observations came from.

An investigator unable to establish whether a policy is current should report that uncertainty. It should not quietly substitute the behavior it finds in the code.

## Ask for something a person can use

Suppose the purchasing investigation returns with a useful finding.

Changes to quantities, prices and delivery obligations may affect the original approval. Changes to internal reference fields generally do not. The current system makes no distinction.

But there is an inconvenient case: changing a supplier reference can sometimes indicate that the supplier itself has changed. The software's existing representation does not distinguish those events reliably.

The useful output is now quite specific. The investigation explains why the problem occurs, establishes which cases differ, identifies missing information and proposes several ways to proceed.

A large report describing the approval subsystem would be less useful.

An investigation should normally leave behind enough material to answer these questions:

- What have we established, and what supports it?
- What remains uncertain?
- Which decision does this information affect?
- What would be the consequences of acting or leaving things alone?

Include the counterexample that makes the straightforward answer difficult. It may be the most valuable part of the investigation.

Avoid making the number of findings a measure of success. A farm can produce an unlimited supply of observations about a sufficiently large software system. Most need not become somebody else's work.

## Work out how findings enter ordinary engineering

The purchasing team discusses the findings with the policy owner.

They decide to distinguish corrections to references from actual changes of supplier. Finance still needs to approve the latter. The product team agrees to clarify how those changes are represented.

The factory now has a bounded assignment. It can implement the revised behavior against agreed examples and the existing purchasing commitments.

Notice what did not happen. The farm did not automatically create a dozen improvement tickets. It did not change the approval policy because the existing workflow appeared inefficient. It did not attempt to remove every source of complexity in purchasing.

It brought a question far enough that the responsible people could make a useful decision.

Some investigations will produce immediate delivery work. Others will establish that a proposed change is unnecessary. Some will reveal a more important question. A few will need to wait until circumstances change.

Keep those outcomes visible. Otherwise the farm will gradually become another way of filling the backlog.

## Establish a rhythm

A team might fit continuous cultivation into its existing weekly work without introducing much ceremony.

At the beginning of the week, select the questions worth pursuing, taking into account current problems, opportunities and the availability of people whose knowledge is needed.

During the week, allow investigations to proceed independently where possible. Bring emerging findings to their owners when a decision is ready or a significant assumption proves wrong.

When a question has been answered sufficiently, conclude it. Retain useful evidence and decide whether anything deserves implementation or further consideration.

There should be room for urgent matters to interrupt this rhythm. Equally, investigations should not be displaced by routine delivery work every week. If that happens, the organization has effectively decided that understanding and improving the way it works is nobody's responsibility.

The appropriate investment depends on the circumstances. A team with a poorly understood legacy product may have abundant worthwhile questions. Another team may benefit more from acting on things it already knows.

## Keep what will help the next investigation

The purchasing team has learned something about the meaning of approval. It also has reviewed examples of the changes that do and do not invalidate it.

Those examples may help with a later question: when a supplier substitutes an item, can the purchase proceed under the original approval?

The original investigation did not answer that question. But it may have made it considerably easier to investigate.

This is a useful reason to retain the evidence, including its source, assumptions and limits. There is less reason to preserve every intermediate report, abandoned query and generated explanation.

[Engineering capital](https://grove.github.io/engineering-that-compounds/essays/engineering-capital.html) distinguishes the resources a team retains from the capabilities they support. A farm should pay attention to both. Can another person use what was learned? Does it help investigate a materially different problem? Does it remain accurate when the policy changes?

If not, the accumulated material may become another source of confusion.

## Know when not to cultivate

There are situations where further investigation is the wrong investment.

The team may already understand its most consequential problem and simply need to act. The people who could evaluate new findings may be unavailable. The cost of establishing an answer may exceed the value of the decision it informs.

A farm without sufficient contact with operational priorities can occupy itself indefinitely with interesting but inconsequential questions.

The discipline is to be selective about what deserves attention and generous about the kinds of answers that count as useful.

The purchasing team might improve the software, improve the purchasing policy, or discover that the approval work is justified. All are legitimate outcomes if they follow from a better understanding of the situation.

Continuous delivery gives us a regular means of changing software. Continuous cultivation gives us a regular means of finding out which changes are worth making.
