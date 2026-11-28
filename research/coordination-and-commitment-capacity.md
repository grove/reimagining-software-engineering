# Coordination and commitment capacity

**Status: research note for review, 28 November 2026.** Conceptual argument and deterministic synthetic model, not field evidence, a completed second-capability pilot, or a claim of tenfold effectiveness. No publication navigation changes proposed.

This investigates the organizational question opened by [When implementation becomes abundant](../essays/when-implementation-becomes-abundant.md) and its [research agenda](testing-implementation-abundance.md). The question is not whether a backlog should be replaced by a more elaborate portfolio. It is whether the organization can eliminate recurring coordination without losing the ability to honor commitments or respond to change.

## The distinction worth making

Two services can be independently correct and each require six hours of specialist recovery during the same disruption. If only eight hours are available, accepting both may create an unsupportable combination. Passing the tests for each service does not establish that their combined consequences are acceptable.

A central admission decision can prevent this. But if the scarce resource is measurable and exclusively allocatable, an alternative is to assign rights to use it. Each group can act within its rights, then coordinate when rights must be transferred. This shifts coordination from each intervention to the allocation of authority.

Bailis et al., [Coordination Avoidance in Database Systems](https://www.vldb.org/pvldb/vol8/p185-bailis.pdf) (2014), give a formal criterion for coordination-free execution under their database model: independently reachable valid states must combine into a valid state. Balegas et al., [Extending Eventually Consistent Cloud Databases for Enforcing Numeric Invariants](https://perso.lip6.fr/Marc.Shapiro/papers/2015/numeric-invariants-SRDS-2015.pdf) (2015), build on escrow to distribute rights to consume a bounded resource. A local operation can use its rights without contacting another replica. O'Neil's earlier [escrow method](https://doi.org/10.1145/7239.7265) is an antecedent.

The proposed transfer to engineering organizations is ours. People, contracts, customers and operational work are not database replicas. The mathematical result does not establish organizational effectiveness. It gives us a question: which constraints can be represented so that independent actions remain acceptable in combination, and what would it cost to make those representations reliable?

## A reproducible synthetic comparison

The initial model was specified before executing it: two owners, eight capacity units, equal-value unit demands, ten rounds per workload, all admitted obligations verified fulfilled at each round end. No waiting, deadlines, strategic selection, varying resource demands or unreliable transfers. Four policies:

- Pooled: consult shared capacity on every request, accept if at least one unit remains.
- Fixed: start with four exclusive free units per owner; reject if the requesting owner has none.
- Transfer one: start 4/4; when an owner has none, request one free unit from the other owner.
- Transfer all: same, but transfer all the other owner's free units in the request.

Rights are never duplicated. Discharge returns a unit to the owner whose obligation was fulfilled, not necessarily the original allocator. No rebalancing at round boundaries. A request with no available capacity fails, and attempted transfers with no available rights count as shared requests. Pooled release operations were counted separately (one per fulfilled obligation); a capable pooled service could batch them, so they are not used in the headline comparison.

Reconstruction: for each workload below, reset state to free=(4,4), held=(0,0). Iterate the listed request sequence ten times (except alternating skew, switch owner each round). On a successful admission, subtract one free right from the requesting owner's allocation (or anywhere in the pooled case) and add one to their held count. At round end, add each held count to that owner's free count and set held to zero. After every state change assert nonnegative balances and free plus held equals eight. Record attempted admissions, accepted admissions, rejected admissions, shared requests and unsuccessful shared requests. Transfers change the distribution of free rights without changing the total. Pooled admission decisions were compared against both adaptive policies request by request; both matched on all four traces. All runs completed.

Results below are accepted / shared admission or transfer requests, not labor, elapsed time, monetary cost or observed customer outcomes. Rejected = opportunities minus accepted.

| Workload | Opportunities | Pooled | Fixed | Transfer one | Transfer all |
|---|---:|---:|---:|---:|---:|
| Balanced: A B A B A B A B | 80 | 80 / 80 | 80 / 0 | 80 / 0 | 80 / 0 |
| Persistent skew: eight A | 80 | 80 / 80 | 40 / 0 | 80 / 4 | 80 / 1 |
| Alternating skew: eight A, then eight B, repeated | 80 | 80 / 80 | 40 / 0 | 80 / 76 | 80 / 10 |
| Overload: A B repeated five times | 100 | 80 / 100 | 80 / 0 | 80 / 20 | 80 / 20 |

On overload, twenty pooled requests and twenty requests in each adaptive policy failed. Fixed rejected twenty locally. All other shared requests succeeded. Every policy respected the recorded capacity invariant. In a separate enumeration of all 64 pairs of positive integer claims from 1 to 8 made against the same stale eight-unit observation, 36 pairs exceed capacity. With disjoint four-unit rights, none of the 16 locally allowable positive pairs exceeds capacity. These are exhaustive results for the toy state space, not estimates of real failure probabilities.

The failure of fixed delegation is useful: it has no shared requests and serves half the needs in skewed traces. It would look excellent if judged only by autonomy. The one-unit transfer policy almost restores per-request coordination under alternating demand. Batching rights transfers can amortize coordination when a group has a run of demand.

### Follow-up sensitivity (chosen after the initial run)

Warm up with eight requests at A, fulfill admitted obligations, then make shared coordination unavailable and send eight requests to B. Fixed rights served four in warmup and four during unavailability. Both adaptive policies served eight in warmup and zero during unavailability because all free rights ended up with A. Pooled served eight in warmup and zero during unavailability by assumption that admission requires the unavailable coordinator. All eight units were physically free before the second burst.

Adaptive rights thus do not dominate fixed rights. Concentrating rights can remove the very local availability that justified them. A reserve, forecasting, expiry of unused rights with safe reclamation, or a different transfer rule could help; none was evaluated. In real systems, transferring or revoking rights itself needs safety under failures. Immediate reliable transfers are an assumption, not an achievement.

## The lifecycle has a different problem

A second model used immutable term versions on individual promises. An old promise consumes two units; a new one consumes one. It issued the old promise, changed future terms, issued the new promise, rejected attempted fulfillment of the old promise using the new terms, stopped new admissions on retirement, refused to treat the service as removable while either promise remained outstanding, honored each under its own version and finally allowed removal. It also rejected duplicate fulfillment and reissue of a fulfilled identifier. These assertions passed in the illustrative implementation.

Three boundary cases expose the limitations of the capacity mechanism:

| Situation | Recorded exposure | Actual exposure | Available capacity |
|---|---:|---:|---:|
| Unrecorded customer reliance | 8 | 9 | 8 |
| Loss of available specialists | 8 | 8 | 6 |
| Treat trial expiry as release without fulfillment | 0 | 2 | 8 |

The first defeats the model's completeness, the second defeats its stability assumption, and the third defeats its release semantics. The last row is an inaccurate record even though actual exposure does not exceed capacity yet. A model cannot establish that people no longer rely on an interface, a promise is genuinely discharged, or a risk estimate remains valid. External evidence and accountable judgment remain necessary. Retirement stops acquiring new promises; it does not automatically release the ones already made.

The lifecycle demonstration tests a representation, not the cost of building or adapting it, and not the compounding hypothesis.

## What this changes about organizational design

A well-managed backlog with powerful tools can use the pooled admission mechanism and automatically authorize familiar work. A farm/factory arrangement can do the same while discovering alternative interventions. Neither is inherently inferior. The third arrangement, enduring responsibility with bounded authority, is distinct only to the extent that it can eliminate recurring coordination at equivalent coverage and risk.

The alternative is not a universal commitment ledger or a quota for every decision. For example, an independently verified change to delivery notifications may alter no customer terms or shared recovery requirements. It can proceed under standing authority. Introducing a reserved delivery guarantee may consume dispatch and recovery capacity; this could require an admission decision or use preallocated rights where the exposure is understood. Changing the policy governing guarantees needs authority to alter the policy itself. Unexpected customer reliance should trigger investigation and protection, even if an experiment was never formally approved for production.

When the carrier stops providing accurate arrival data, the responsibility owner should be able to distinguish old promises from future terms and choose adaptation, substitution or retirement. A change in an underlying assumption can make earlier delegated authority unsafe. The group must be able to stop new commitments and revise the allocation while still protecting existing users.

The organizational design question becomes more exact: can we make legitimate independent actions compose safely, while keeping the cost of establishing, maintaining and reallocating that authority below the recurring coordination it removes?

An automated pooled check may be much simpler and cheaper than rights distribution when it is available and inexpensive. Local rights may be worthwhile when synchronous decisions are costly, the invariant can be observed, and resource allocations can be transferred economically. Fixed allocation may be better when local availability is valuable. Unmeasurable harms, conflicting rights, correlated shocks, competing priorities and hidden dependencies may require a different arrangement entirely. The model gives no reason to replace a cheap central check with a complicated distributed mechanism.

## Next test: capacity that can adapt

Follow one recurring request from investigation through ongoing use, changed terms and retirement. Compare a capable backlog with the same powerful tools, continuous discovery plus autonomous delivery, and bounded authority over a defined responsibility. Hold acceptance and customer population constant. Record all eligible needs including refusals and waiting, authorization and transfer interactions, intervention and support, failures, customer work and outcomes, and cost of establishing and maintaining the authority. Measure both synchronous machine interactions and human decisions separately. Compare against an automated pooled policy, not just human approval.

For the separate compounding hypothesis, extend [Does one capability help build the next?](https://grove.github.io/engineering-that-compounds/research/second-capability.html) as the research agenda proposes: first correct a defect; develop a distinct recovery verification capability; reveal revised terms applying only to new transactions; then introduce a credible retirement alternative. Keep ordinary practice unrestricted, prepare hidden tasks and independent acceptance cases before assigning four independent pairs, and fix equal round and total budgets before execution. Preserve failed and unfinished attempts. The intervention is the smallest reusable evidence of obligations, not a mandatory framework. Evaluate whether it helps construct a *different* adaptation or retirement capability after adaptation and upkeep, not whether it simply reruns a check.

No independent participant runs, budgets or external assessment were available for this note. The pilot has not been conducted. Its results could reject the hypothesis if ordinary practice does as well, inherited evidence preserves obsolete assumptions, or costs move into maintaining the representation. A lower count of shared requests is not a tenfold effectiveness result: count discovery, implementation, verification, operation, transition, coordination, customer work and compute at comparable value, coverage and risk.

## Provisional finding

The aim is not maximum autonomy. It is to make independent actions safe and useful together, with fewer costly transactions and no loss of the ability to respond to a surprise. Allocating and recovering authority is one mechanism worth investigating. The evidence so far supports only the conditional properties of a synthetic model, including its failure cases.

Keep this as a research note until the economic comparison has been tested. It changes the next question; it does not settle it.
