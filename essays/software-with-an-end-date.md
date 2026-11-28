---
layout: essay
title: "Software with an end date"
description: "What could become worth doing if a useful piece of software only needed to last a few weeks?"
permalink: /essays/software-with-an-end-date.html
order: 3
---
# Software with an end date

A railway line will be closed for six weeks while a bridge is repaired. The transport operator needs to arrange replacement buses. Passengers want to know which stops they should use, when a bus has left and whether a connection is likely to wait. The operator has good reasons not to commission a bespoke passenger service for every temporary closure. By the time a new system has been specified, built, checked and put into operation, much of the benefit may already have been lost.

The practical answer might be to use the normal timetable system, publish a few maps and ask station staff to help people who are confused.

But suppose an organization could provide a small, dependable service for a particular closure at a much lower total cost. It might be worthwhile to give people live information that is accurate enough to make a difficult journey manageable, even if the service has no purpose once the bridge reopens.

This is a different consequence of cheaper engineering from simply delivering a permanent system sooner. It changes the duration for which a piece of software must be useful in order to justify its existence.

## An end date is a design decision

Software made for a temporary situation still has to work. A passenger who misses a connection because of misleading information will not be consoled by the fact that the service is intended to last only six weeks. Accessibility, security, reliability and the limits of the available information matter.

But a team could make different choices if everyone knew what should happen at the end of the closure. It need not add support for every kind of disruption or construct a general-purpose transport management platform. It can rely on the fact that the route, the bus operator and the relevant interchange stations are known. This may allow the service to be much simpler.

In return the team must be clear about what it is promising. Passengers should be able to distinguish an estimated departure from a confirmed departure. The operator should know how to correct a report when a bus is diverted, and who to contact when the information is wrong. There must be a fallback if the service becomes unavailable.

The end date is not a reason to lower those standards. It is an opportunity to avoid unrelated complexity.

## Who closes the service?

Temporary arrangements have a way of acquiring dependencies. A hotel may link to the bus information page. Station staff may begin using it instead of their old information source. A local journey planner may send passengers there. If the closure is extended, the service may have to continue.

Deleting the service on the scheduled reopening date could therefore cause as much confusion as leaving outdated information online. The end of the service needs to be part of the original plan: how to establish that the ordinary timetable has resumed, how to redirect visitors and what information should be retained or removed.

Any records needed to investigate a complaint or account for a decision must outlive the temporary software, subject to appropriate retention requirements. Conversely, there is no reason to keep personal information merely because the code that collected it once existed.

A person or team must be responsible for these decisions. A temporary service whose owner disappears before the service does can create a permanent maintenance burden for somebody else.

## What an organization might retain

Consider the next bridge closure. Rather than preserve the entire passenger service in anticipation of that event, the operator might keep the things that would make a new service easier to provide: its understanding of the relevant information, the agreements with bus operators, the ability to verify that published information is trustworthy, and a way to end the service without leaving misleading pages behind.

The work that compounds could reside mainly outside the temporary application. It may even be easier to retain those capabilities if the organization does not have to carry the old application forward.

If the same service is needed frequently, a permanent product might eventually be the better answer. The decision to build one would then have the benefit of knowing which parts of the temporary arrangements actually recur and which were peculiar to the closure. On the other hand, a collection of recurring closures does not necessarily justify a universal platform; the upkeep and coordination it imposes might be more expensive than several small, bounded arrangements.

This complements [The economics of replaceability](https://grove.github.io/software-that-improves-with-age/essays/the-economics-of-replaceability.html). That essay asks which commitments must survive a replacement. Here the question is whether some commitments should be intentionally short-lived, and how the organization could make that an ordinary choice.

There is a qualification to the railway example. The cost of implementation is only part of the cost of serving passengers. If obtaining reliable bus location data, arranging operational support or ensuring that people can use the service takes months, the proposed change in economics may not materialize. The thought experiment assumes that the entire arrangement can be established and withdrawn economically, not just that software can be generated quickly.

If that assumption held, an organization might take on useful work that it previously considered too temporary to justify. It would need a way of funding and owning services whose planned conclusion is a success. Measuring its progress by the number of applications it continues to maintain would be especially unhelpful.
