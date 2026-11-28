---
layout: essay
title: "When implementation becomes abundant"
description: "What becomes scarce when producing software becomes cheap, and how should engineering organizations investigate, make and revise commitments?"
permalink: /essays/when-implementation-becomes-abundant.html
order: 4
---
# When implementation becomes abundant

*What becomes scarce when producing software becomes cheap?*

Imagine arriving on Monday to discover that your engineering organization can produce dependable implementations of well-understood changes at a fraction of their former cost. It can assemble environments, explore alternative designs and check established requirements with little intervention.

Its people, customers and budget are unchanged. By Friday, much of the implementation backlog could be ready.

What should happen next?

The opportunity is larger than clearing the queue. The organization might investigate questions it previously could not afford to ask, serve needs too small to justify a project, or remove arrangements that generate recurring work. But it could also acquire commitments faster than it can understand and sustain them.

The consequential change may be in the relationship between exploring a possibility and committing to it. If implementation becomes cheap, we can afford to make more possibilities concrete before deciding which should become part of the world.

Whether that makes engineering ten times as effective depends on what happens after the software is produced.

## Be precise about what has become abundant

Our thought experiment grants more than cheap code generation. It grants inexpensive credible implementations and reliable checking against established expectations within a defined class of work. It does not grant complete knowledge of what customers need, a correct account of every business rule, or the ability to make an unsuitable promise safe by implementing it correctly.

A system can faithfully offer a one-hour delivery window that the transport operation cannot reliably meet.

This distinction matters when we examine actual evidence. [Three randomized field experiments](https://www.microsoft.com/en-us/research/publication/the-effects-of-generative-ai-on-high-skilled-work-evidence-from-three-field-experiments-with-software-developers/) involving 4,867 developers estimated a pooled 26.08 percent increase in completed tasks with coding assistance, with substantial uncertainty and variation across experiments. [METR's early-2025 study](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/) found that 16 experienced developers working on familiar repositories took 19 percent longer with the tools tested. Those are different populations, tools and measures, not numbers to average into a universal verdict.

More recent evidence also separates activity from outcomes. A [2026 NBER working paper](https://www.nber.org/papers/w35275) using a matched observational design estimates cumulative increases across tool generations of 240 percent in commits but 30 percent in releases. [METR's November 2026 assessment](https://metr.org/anthropic-ai-rd-acceleration-assessment-oct-2026.pdf) suggests roughly twice the historical rate of model capability progress on well-specified tasks at one AI research organization, while emphasizing uncertainty and important redacted evidence. Neither establishes general implementation abundance.

The question remains useful without such a general claim. In a particular domain, what would change if producing another credible implementation ceased to be the expensive part of deciding what to do?

## The first customer request

Consider a company that delivers equipment and materials to building sites. A customer asks for a narrower delivery window. Its staff are spending too much time waiting for a vehicle.

Under the existing arrangement, a product manager assesses the request, a team estimates the work, and the proposal competes for implementation capacity. A likely solution is a more precise arrival estimate.

With abundant implementation, the team could prepare several alternatives. One predicts arrival more accurately. Another gives earlier notice that a delivery is likely to be late. A third lets the customer choose a reliable broad window or pay for reserved delivery capacity.

They can all work as software. They embody different commercial arrangements.

The first requires useful predictive information. The second may solve the customer's problem with less precision. The third changes how the company allocates vehicles and charges customers. A fourth possibility is that the customer would prefer deliveries before work begins, requiring a change to dispatching rather than a new product feature.

This is a hypothetical company. Nothing in the example establishes which alternative would win.

It does establish why abundant implementation could change prioritization. Instead of allocating most effort after selecting a solution, the company could spend more of it obtaining evidence before making a consequential commitment. The investigation may end with software, an operational change, or a decision to leave the arrangement alone.

That is already part of the argument in [What would we organize engineering around?](./what-would-we-organize-engineering-around.html). The further question is what prevents this expanded capacity for investigation from becoming an expanded inventory of things the company must support.

## A possibility becomes a promise

Suppose the team demonstrates the arrival predictor. A salesperson shows it to the customer, who begins scheduling staff around its estimates. Other customers hear about it. Operations staff start consulting its dashboard.

The prototype has acquired users before anyone has decided what service the company is providing.

The software was inexpensive. Its new obligations are not necessarily inexpensive. Someone must determine what the estimates mean, respond when they are wrong, preserve necessary records and support the people now depending on them.

An organization can therefore have an abundance of implementations without an abundance of capacity to make dependable commitments.

Commitments are valuable. Customers buy reliable services, not demonstrations. More demand can reveal worthwhile opportunities that expensive engineering previously excluded. The problem arises when the person requesting a change sees its construction cost while somebody else carries its continuing consequences.

[The economics of replaceability](https://grove.github.io/software-that-improves-with-age/essays/the-economics-of-replaceability.html) already makes this distinction at the component level: replacing a quote calculator does not erase a price the company has promised to honor. At the organizational level, we need to investigate how commitments enter the system, who can authorize them and how their continuing value is reconsidered.

This suggests a different discipline for abundant implementation. Make it inexpensive to investigate a possibility without accidentally promising to maintain it.

For the delivery company, an initial comparison might use historical journeys. A customer trial might have an agreed duration, a clear statement of what the estimate means, and an established fallback. Before wider adoption, someone entitled to make the promise must decide whether the service is worthwhile and supportable.

These arrangements also cost money and attention. In a small, familiar change, a direct implementation may be cheaper than an elaborate experiment. The distinction should make useful work easier to undertake, not create a new ceremony around every patch.

## A lower exception rate can create more exception work

The difficulty becomes more interesting when several teams adopt the same approach.

Each team can demonstrate that its changes are usually straightforward. Each has a reasonable argument for proceeding. Together, they may create more work than the organization can absorb.

Consider an illustrative calculation. A workflow handling 100 changes a week with a 10 percent intervention rate produces ten interventions. If volume rises to 1,000 changes and the rate improves to 2 percent, twenty interventions remain. At the same average effort per intervention, the workload has doubled despite substantially better automation.

These are assumed numbers, not measurements. The additional work may be a worthwhile exchange for many more valuable outcomes; the organization still needs capacity to do it. Some changes add obligations and others remove them. What matters is their combined effect on the work and consequences the organization must sustain.

The same issue applies to customer attention. Individually useful improvements can collectively require too much retraining. Independently reasonable product variants can create an unmanageable combination of dependencies. A release that is acceptable alone may be unsuitable alongside several other changes.

Consequently, authority to act needs a scope and a scale. A workflow can be authorized to handle a class of changes while remaining constrained by total operational exposure, concurrent migrations or the capacity to investigate surprising outcomes.

This need not put a senior engineer back into every transaction. Some constraints can become explicit policies, automated checks or architectural boundaries. Others require an accountable decision. Their form should follow the consequence being managed. Human attention and verification are themselves capabilities that better tools and arrangements can improve; neither needs to remain a fixed bottleneck.

The [Theory of Constraints](https://www.goldrattresearchlabs.com/introduction-to-toc/) points towards a similar discipline: improving one activity should serve the chosen outcome, and surrounding work should respect the current constraint. Running an implementation system below its maximum output can be the economically sensible choice.

## Which demand should disappear

The delivery investigation reveals that some customers need special arrangements because the company's normal promise is poorly suited to how they work.

One option is to implement every variation cheaply. Another is to offer a smaller set of understandable service choices. A third is to change the underlying operation so that certain exceptions cease to arise.

The engineering demand is partly a consequence of decisions the company can reconsider.

But eliminating requests is an ambiguous result. Customers might have obtained a better service. They might be doing the configuration themselves. Warehouse staff might be handling the exceptions manually. Customers might simply have stopped asking.

A reduction in the engineering queue cannot distinguish these outcomes.

Simplification has a similar ambiguity. Removing an unnecessary dependency can make autonomous work more reliable. Deleting the representation of a real customer difference can make the software appear simpler while making the service worse.

[Ashby's work on regulation](https://www.ashby.info/Ashby-Introduction-to-Cybernetics.pdf) gives us a reason to be careful: a system's available responses have to be adequate for the disturbances it must handle. Our organizational inference is that removing distinctions helps only when the organization no longer needs those distinctions, or can respond adequately through another arrangement. The theorem does not prescribe a particular team structure.

For the delivery company, a standardized service might be a substantial improvement. It might also exclude a profitable group of customers with unusual needs. That trade-off belongs in the decision.

The tenfold ambition cannot be met by quietly narrowing the population served, transferring work to customers, or removing protections while preserving the old label for the outcome.

A stronger result would be to redesign the offer so that customers obtain what they need and an entire class of recurring engineering work becomes unnecessary.

## Discovery also has a cost structure

Cheap implementation makes some investigations affordable. It does not make every additional experiment informative.

The company can generate a hundred arrival-prediction interfaces without learning whether customers prefer earlier warning to greater precision. It can simulate many routes while reproducing the same mistaken assumption about how loading delays occur.

The scarce resource may be access to a representative journey, a customer's willingness to participate, or a comparison that separates two explanations.

[Thomke's research on experimentation](https://doi.org/10.1287/mnsc.44.6.743) examines how different experimental methods, including simulation and prototyping, can be combined economically. Applied here, the implication is to choose the least expensive investigation capable of changing the decision. Sometimes that is a prototype. Sometimes it is a conversation or an examination of existing records.

Evaluation must also have grounds independent of the candidate. The established [test-oracle problem](https://philmcminn.com/publications/barr2015.pdf) concerns how we know what the correct behavior should be. If the implementation and its tests inherit the same mistaken expectation, agreement is weak evidence about the world.

The team could compare delivery policies against reviewed historical cases, then examine what those cases fail to represent. Before commissioning another variant, it should be able to say which uncertainty that variant could resolve.

There is a limit to preserving alternatives, too. An unused implementation drifts as dependencies and business conditions change. Keeping several candidates ready can cost more than reconstructing one when a real choice arises.

The economical thing to preserve may be the question, the evidence, the reason a candidate was rejected and a way to recreate the comparison. Sometimes even those materials deserve retirement.

An organization capable of generating options cheaply also needs to become good at discarding them.

## Organizing around knowledge and commitments

Who should do this work?

Cheaper implementation does not settle whether the company should centralize engineering, distribute it into operational groups or preserve its current teams.

[Coase's account of organizational boundaries](https://siliconflatirons.org/documents/initiatives/IRLEdayone/Coarse_Prize_Lecture.pdf) asks us to compare the costs of alternative arrangements. Reducing one cost does not reveal which arrangement now has the lowest total cost. A centralized capability may spread expensive assurance machinery across many users. A local group may avoid repeated transfers of difficult operational knowledge.

[Von Hippel's work on sticky information](https://dspace.mit.edu/entities/publication/d3f6d7ab-4466-4653-a82f-768e234c1d9a) identifies several possible responses to information that is costly to transfer: move problem solving towards the information, partition the problem, iterate between locations, or invest in making the information easier to transfer. It does not imply that every department should become an independent software supplier.

For our company, one plausible arrangement is a persistent group responsible for the delivery service. It brings together knowledge of customers, dispatching and software. It can commission investigations and authorize changes within agreed boundaries. Shared capabilities provide environments, verification and delivery.

Its responsibilities extend beyond a repository. If a promise becomes impossible to keep, the group must be able to change the service and involve those entitled to decide its commercial consequences.

Stable teams can remain valuable as places where that understanding develops. Some implementation handoffs may disappear while shared learning and accountability become more important.

Funding changes accordingly. The company could give the group a bounded investigation budget, fund an adopted service over its expected life and reserve resources to maintain the capabilities on which it depends. Continuing funding would still require evidence that the work deserves to continue.

An experiment's success would not automatically authorize a permanent service. A useful service would not automatically justify indefinite investigation. Known commitments, urgent defects and dependencies would still need plans and queues.

The question is which decisions need to be made before work starts, which can wait for better evidence, and which may proceed under established authority.

## Architecture that limits the consequences of change

The delivery group chooses to trial earlier warning rather than narrower promises. First it identifies who has come to rely on the predictor and agrees how those users will move to the new service. Some may need the existing behavior during a transition. Calling the old system a prototype does not remove those dependencies.

The decision creates an architectural requirement: the new service must observe delivery progress without changing the commitments already made to customers.

Later, it may compare several prediction methods. Those implementations can be replaceable while the meaning of an accepted delivery commitment remains stable.

This is a reason to distinguish what may change from what must retain continuity. Data, customer expectations and outstanding promises can outlive the code that created them.

Cheaper construction may make several narrow implementations economical where a general framework previously seemed necessary. It can also make it dangerously easy to duplicate an obligation that ought to have one authoritative meaning.

The appropriate boundary depends on the thing being shared. Reusing an implementation to avoid writing it again is different from maintaining a consistent account of who has been promised which delivery.

The next investment might therefore be an explicit representation of delivery commitments, together with the evidence needed to compare alternative ways of fulfilling them. That investment would have to justify its maintenance cost. A universal model of every possible promise could become more difficult to change than the software it replaces.

Replaceability creates choices; exercising every choice would be wasteful. The company can retain a stable component whose operating cost is low, even when generating a replacement is easy.

The architectural opportunity is to make consequential changes smaller, more understandable and easier to withdraw. A shorter implementation is valuable when it contributes to those properties.

## Maintaining expertise under autonomy

The delivery service works well. Routine changes increasingly proceed without intervention. Fewer people now examine each implementation in the course of routine work.

Then a vehicle disruption produces an unfamiliar failure. The automated checks pass, but customers receive misleading warnings.

Who can work out why?

Bainbridge's [Ironies of Automation](https://tc.ifac-control.org/4/1/newsletter/ironies-of-automation/view) identifies a difficulty in leaving people responsible for rare, demanding situations while removing the routine activity that developed their skills. The original discussion concerns industrial automation; its application to AI-assisted engineering is a hypothesis we should test.

It nevertheless exposes a missing cost in a simple argument for autonomy. The organization may be drawing on expertise acquired before the work was automated. A successful first year can conceal the absence of a way to develop the next generation of capable engineers.

The response need not be to preserve every manual task. Routine activity can be a poor teacher. Prediction exercises, investigations of surprising outcomes, supervised changes and recovery practice may develop understanding more effectively.

Those activities consume resources and deserve evaluation. Can someone who did not build the service explain its promises, recognize an assumption that no longer holds and recover from an unfamiliar failure?

A person signing off an output has not necessarily learned to answer those questions.

Some apparent savings from elimination may therefore need to be reinvested in learning. The relevant comparison is the cost of dependable autonomy over time, including the competence required to exercise its remaining responsibilities.

## When the mechanisms reinforce one another

We can now describe a possible transformation without assuming it succeeds.

The investigation improves the group's understanding of what customers need. That learning reveals a simpler service arrangement. The simpler arrangement reduces the number of interacting exceptions. More changes become suitable for autonomous delivery, and clearer boundaries allow some investigations to proceed independently.

If the company deliberately uses part of the released capacity to investigate the next recurring difficulty, it may discover work that can be eliminated.

A later question concerns transfers between depots. The group can draw on the earlier account of delivery commitments, reviewed situations and comparison methods. If those investments reduce the cost or improve the quality of developing this new capability after adaptation and upkeep, there is evidence for the particular [compounding connection](https://grove.github.io/compounding-engineering/foundations.html#compounding).

Every step can fail.

Simplification can hide a necessary distinction. Autonomy can reduce the practice needed to recognize it. Parallel investigation can overwhelm the same few decision-makers. Eliminated work can reappear elsewhere. Retained evidence can make an obsolete rule easier to enforce.

[March's exploration and exploitation model](https://doi.org/10.1287/orsc.2.1.71) explains why increasingly effective use of established knowledge can coexist with declining ability to discover alternatives. A self-improving engineering arrangement needs a way to question its objectives and evidence, as well as its execution.

The proposed operating arrangements can coexist here. The farm investigates; selection compares alternatives; the factory carries out understood changes; exception policies allocate authority; renewal governs what can be replaced or ended; and improvement work examines the arrangement itself.

Their names do not establish an operating model. The concrete decisions, costs and responsibilities do.

## The next change should test the organization

Six months later, the customer's building project ends. Other customers still use the warning service, but their needs differ. Meanwhile, the company changes its dispatching policy.

The original evaluation cases no longer settle whether the service is worthwhile.

One organization responds by extending the product. More customer variations become inexpensive patches. The old comparison suite keeps passing because its assumptions remain untouched. The service becomes increasingly effective at supporting the circumstances under which it was invented.

Another organization asks which commitments still exist, what customers now need and which evidence must change. It might revise the service, narrow its scope or retire it. Useful knowledge can survive even when the implementation does not.

The second arrangement incurs the cost of reconsideration. It will not always be cheaper. If the situation is stable and the existing service works well, repeated investigation may be needless overhead.

The proposition worth testing is more specific: when conditions change, can explicit investment in understanding and revisability improve adaptation at a worthwhile total cost? The comparison should be against capable existing practice, including its ordinary discovery and maintenance work, with the additional cost of continuous reconsideration included.

The existing [second-capability protocol](https://grove.github.io/engineering-that-compounds/research/second-capability.html) already proposes testing whether retained work helps develop another capability. A further study could introduce a changed obligation for new orders while requiring old promises to be honored, or a credible opportunity to retire the service. That would test whether earlier investment helps the organization change direction.

## What would count as tenfold effectiveness

Ten times as many changes would not establish the result.

A tenfold claim needs a defined comparison: the same valuable outcome with one-tenth of the total resources, ten times the outcome with comparable resources, or an equivalent improvement in the relationship between the two, under comparable quality and risk conditions. Development, evaluation, operation, customer effort and the upkeep of the new machinery all belong in the account.

The existing [10× argument](https://grove.github.io/engineering-that-compounds/essays/where-could-10x-come-from.html) illustrates why coverage matters: a dramatic improvement available only to easy cases can leave the expensive remainder dominating the portfolio.

Newly feasible work matters as well. The delivery company might provide a dependable temporary service for a small construction project that would never have justified a conventional software investment. Its success would be a real expansion of capability, although it would need its own assessment of value rather than an invented productivity multiplier. [Software with an end date](./software-with-an-end-date.html) explores this possibility.

The organization must also be able to stop. A cheaper implementation that produces no worthwhile service is a cheaper implementation. An attractive operating model that adds investigation and governance without improving outcomes should be revised or abandoned.

The investigation can begin with one recurring need. Follow it through the decision to explore, the decision to commit and the later decision to retain, change or withdraw. Compare materially different arrangements, including one that removes the need for new software. Count the work wherever it occurs.

Then introduce a circumstance that the successful arrangement did not anticipate.

If the organization can respond by drawing on what it learned, without being trapped by what it built, we will have found something more consequential than faster construction.

Abundant implementation would give us many more things we could make. The engineering achievement would be learning how to turn that freedom into services worth sustaining, while preserving the ability to choose differently next time.

---

[Research agenda: testing the consequences of cheaper implementation](../research/testing-implementation-abundance.html) describes four proposed studies and what would weaken the arguments made here. No results are claimed.
