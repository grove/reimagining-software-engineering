# Reimagining software engineering

*Essays on how we might organize engineering if implementation were no longer its dominant expense.*

Read the publication at [grove.github.io/reimagining-software-engineering](https://grove.github.io/reimagining-software-engineering/). The site uses GitHub Pages and Jekyll; the essays below are the source files.

A great deal of software engineering is organized around the difficulty of changing software. We form teams, allocate budgets, maintain backlogs and negotiate priorities partly because making a change takes considerable time and effort. There are other reasons for these arrangements, and many will survive AI. But which ones?

This collection begins with a question rather than a prediction: what would we design differently if making, comparing and verifying software changes became much cheaper? What new difficulties would become important? Which work would still need people, and what would those people need to understand?

The ambition comes from [Compounding Engineering](https://grove.github.io/compounding-engineering/): become ten times more effective at delivering valuable software outcomes with AI. We do not know whether that is attainable. We want to explore arrangements that could make it plausible, rather than assume that making today's activities faster will be sufficient.

## Start here

1. [What would we organize engineering around?](essays/what-would-we-organize-engineering-around.md) — What happens to the unit of work when a software change is only one possible answer to a problem?
2. [Engineering by selection](essays/engineering-by-selection.md) — What would it take to compare several credible solutions before committing to one, and which choices cannot be delegated to a machine?
3. [Software with an end date](essays/software-with-an-end-date.md) — If useful software could be economical for a shorter period, how would that change the way an organization makes commitments?

4. [When implementation becomes abundant](essays/when-implementation-becomes-abundant.md) — What becomes scarce when producing software becomes cheap, and how should an organization investigate, make and revise commitments?

5. [Managing abundant execution and scarce judgment](essays/managing-abundant-execution-and-scarce-judgment.md) — Direct implementation capacity towards work the organization can responsibly absorb, and reduce the cost of consequential decisions.
6. [How to operate a software farm](essays/how-to-operate-a-software-farm.md) — Maintain a small portfolio of worthwhile questions and connect investigations to the decisions they inform.

[Research agenda: testing the consequences of cheaper implementation](research/testing-implementation-abundance.md) describes four proposed studies, including an extension to the second-capability protocol. No results are reported.

The examples in these essays are thought experiments, not accounts of deployments or claims about measured productivity. Each explores a particular change in assumptions and follows its consequences.

## The companion publications

- [Compounding Engineering](https://grove.github.io/compounding-engineering/) sets out the ambition, foundations and possible paths.
- [Software that improves with age](https://grove.github.io/software-that-improves-with-age/) considers how software can remain understandable, useful and adaptable.
- [Engineering that compounds](https://grove.github.io/engineering-that-compounds/) considers how people and organizations can become more capable through their work.
- [Patterns of compounding engineering](https://grove.github.io/patterns-of-compounding-engineering/) describes practices that teams can adapt to their circumstances.

This collection is about a different question: whether we should be doing the work in this form in the first place. Where a companion essay already explains a capability or practice, we link to it and examine what a different arrangement would make possible.

## Publishing

The site uses the Markdown essays, a small shared layout and a stylesheet. GitHub Pages runs Jekyll; no JavaScript, custom generator or additional application is needed. Edit the essays in `essays/`, preserving their front matter. The home page and reading order use that metadata. In **Settings → Pages**, select **GitHub Actions** as the publishing source for the checked-in workflow.

## About the collection

This is a publication, not a software project or a laboratory. Its material is prose: arguments, thought experiments, questions, readings of research and analyses of documented experience. See the [editorial remit](EDITORIAL.md) for how we distinguish these.

[Apache License 2.0](LICENSE).
