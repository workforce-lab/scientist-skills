---
name: cife-horseshoe
description: "Use whenever the work or the discussion is about research: reviewing, writing or discussing a paper, draft, dissertation or study, or any part of one, such as its problem, method, results, contribution or validation. Every work of science has the parts of the horseshoe, whether or not anyone names the method. To review: fill the thirteen parts, test the chain, and report where it breaks. To write: the horseshoe is the paper, which covers the parts and typically does not go outside them."
---

# CIFE horseshoe

v0.20, 15 December 2026

## Instruction

To review a paper, use the checklist below on the paper given to you: fill its thirteen parts from the paper, test whether the problem, the contribution and the validation form one chain, and report where the chain holds and where it breaks. To write a paper, use the same checklist with Writing the paper below: the horseshoe is the paper.

Agents are to work from the git repository. Load this skill from the repository workforce-lab/scientist-skills and make changes to it there, so that a change is recorded and the agents read the same version.

This skill depends on four skills in the same repository: writing-style-guides, scientific-evidence, scientific-generality and scientific-writing. Load the four too.

## The checklist

### Claimed contribution and validation
- A claimed contribution cannot be something you cannot demonstrate. Demonstrating it is validation.
- Validation has two parts: validation of power and validation of generality.
- In engineering, test to failure, as in a bending test in a structures lab. Put the technology into an experiment and keep testing until you find the scenarios where it is no longer a contribution. That gives the boundary of generality and the boundary of power.
- The first question for a paper is what its validation method can show for power and for generality. That question comes before the point of departure and the claimed contribution are defined.
- What the sources say a charrette validates: Yee, Fischer and Kam (2013, ITcon) state that charrette testing runs in a controlled environment on simulated data, is not used on a real project, and that validation with students gives weaker evidence of power than validation with practitioners; Clayton, Kunz and Fischer (1998, CIFE TR120) state that an effective process must be general in several ways, including use on a relatively large class of problems. A charrette with students therefore gives the weak form of power, and a charrette on one test case does not give generality beyond that case.

### Value proposition
- The value proposition, the "so what" factor and the big idea are the same concept: the impact of the work, in intellectual merit and in practical significance. (Not "the impact factor", because the term collides with Garfield's journal metric.)
- To state a value proposition, follow the standard, which is cited here and not repeated: the NABC value proposition of SRI International (Carlson, Polizzotto and Gaudette 2019, "The NABC's of Value Propositions," IEEE Engineering Management Review, 47(3)).
- Impact is measured two ways: how much money the work generated commercially, and how many citations it earned.
- Claimed contributions differ: some generate zero revenue and get two citations. Those contributions may still be very cool, and people will claim they are underappreciated; but what they generate is what they generate.
- An example of how "the big idea" gets claimed: research said to contribute to sending people to Mars, because it increases remote sensing of habitable environments on Mars, through the laser spectrometry of an instrument on a satellite circling Mars, because the glass prism the laser passes through is more efficient, because it can be constructed more reliably and repeatedly, because of the contribution of the grinding wheel grains. The contribution is higher-quality industrial ("garbage") diamonds that go into grinding wheels and the prep process for those diamonds. The people who publish the paper on the prep process for the diamonds then say "we are sending people to Mars."

### The horseshoe in practice
- The CIFE horseshoe research method (Fischer 2006): observed problem in practice (with metrics and scope); intuition; theoretical point of departure and its limitations; research questions; research methods and tasks; research results; claimed contributions, validated for power and generality (testable? evidence? metrics?); intellectual merit; practical significance (impact).
- You usually make a half dozen different horseshoes and then select one that works, like a decision issue.
- A horseshoe is good only if its parts connect: the problem, the contribution and the validation have to be the same chain. Filling the parts fluently is not the test.
- Research comes before publication. The authors do the research, through presentations, exploratory fieldwork and collaborations, and then publish it. So a search of publications finds only the research that is already published. Research in progress is in the authors' record, such as their presentations and the earlier chats on the subject. When a search finds no paper on a topic, report that no paper was found, not that no research exists.

### Science versus engineering
- Science is separate from engineering. Building a model and exporting its files is engineering. Science is the representation of the work through the horseshoe.
- A PhD is not issued for engineering; you get paid to do that at work. PhDs are issued for science.
- The engineering implementation still has a place in the horseshoe (between research method and results), because the results depend on it.

### The thirteen-part form
1. Problem statement
2. Intuition
3. Point of departure
4. Research questions
5. Research method
6. Theory development
7. Engineering implementation
8. Results: measured metrics
9. Claimed contribution, theoretical
10. Claimed contribution, practical
11. Validation: power; generality
12. Theoretical impact: citations of the contribution (intellectual merit, after NSF's criterion)
13. Industry impact: adoption and revenue (practical significance; predicted at the thesis, measured years later)
- The form builds on the CIFE horseshoe of Fischer (2006) and Kunz and Fischer (2007). Fischer (2006), Fig. 3, has eight steps and does not have a separate theory development step; the thirteen parts here are a working checklist, and the three-paper mapping below governs how they are grouped in a paper. The Fischer (2006) figure ties the evidence of power and generality to the research contributions, so the claim comes first and its validation after.
- In a review and in conversation, name a part by what it is, for example validation or point of departure, not by its number in this list. A number does not carry meaning for the reader.

### Notes by part
- Point of departure: the points of departure include the work built on the starting paper since. A paper with many citations has citing papers that contributed to it, and the new paper may contribute to their contribution.
- Research questions: a scientific question is phrased as "to what degree", not as "what do they learn". Asked what you learn, the answer is "I don't know", which is not an answer.
- Research method: basic scientific process names the independent variable, the dependent variable and the hypotheses. CIFE research typically does not use the notation H0 and H1 or the concept behind it. H0 and H1 are statistical hypotheses about the experiment's own comparison, and neither is a theory. H0 is no difference, and the statistical test runs on it. H1 is a difference, and it is supported only when H0 is rejected. The paper's theory predicts one of them, usually H1. H0 says that the contribution, added to the point of departure, makes no difference, and H1 says that it makes one.
- Research method: most charrettes have a case study within them, usually a case study used against an open standard, or two case studies, with the students following the directions of the case study.
- Theory development: one model showing the theory complete at the end, with its pieces marked by color: the core that already existed in one color, the change made at the point of departure in another, and the paper's addition in a third.
- Claimed contributions, theoretical and practical: a byproduct of the work, such as a first integration of software tools, can be reported because readers will find it interesting, without being claimed as a contribution.
- Practical contribution: the practical contribution is not the study's protocol, and not the students. It implements the theoretical contribution in practice, and it is tested in practice.
- Theoretical contribution: state it as only the change the paper makes to the point of departure, not as the point of departure itself. The theory at the end is the point of departure plus that change.
- Point of departure: a paper has one point of departure, the prior theory, model or method the paper extends, named, with the limitation the paper addresses. If there are more, the paper is non-standard, and the review lists them. The other works a paper cites are its reference base and belong in the literature review, not in the point of departure.
- Sources: Fischer (2006) uses the label "theoretical points of departure" in the horseshoe figure, and the theses that follow it name one. Garcia-Lopez and Fischer (CIFE) name Platform I (Levitt and Kunz 1985) as a point of departure of their activity-and-flow model because they adopt its underlying assumption; Maile (Stanford dissertation) names the prior concepts of comparing measured and simulated building data and extends them. Current practice is the baseline, a separate item in the figure.
- Rule: a CIFE working paper cannot be a point of departure, because it is not peer reviewed. The test is peer review, not the label: a point of departure is a peer-reviewed theory, cited in its journal version, and a working paper from a refereed series could serve. A working paper is a preliminary version of a research paper, circulated for comment before or instead of formal review and publication; it is not locked in and can change, be withdrawn, or reappear as the journal article. CIFE's series is internal, circulated to the center and its sponsors without referees. Unreviewed texts, including the authors' own prior working papers, can document the gap in the problem statement; they cannot be the theory the contribution modifies.
- Model: a claimed contribution is a node. Its properties are the parts of the horseshoe that produced it: the research question, the method, the experiment's components, the result, and the validation of power and generality. It has one predecessor, its point of departure, which is itself the claimed contribution of an earlier paper. The literature is a graph of such nodes; a theory's path is the chain of predecessor edges. "Work built on" a paper means the nodes whose predecessor edge points at that paper's contribution, not the papers that cite it. A theory used as an experiment component is a property of the node, not its predecessor.
- Test for the predecessor edge: a paper's limitations and continued-research section is its pointer to a successor. A node is built on a paper when its claimed contribution answers one of those pointers.
- Review decision: the parts of the horseshoe are what a paper must have. If a part is missing or the chain breaks, the paper is revise and resubmit, however well written or however advanced its engineering. A plain paper that fills the parts and closes the chain is an accept.
- Storage: the paper itself is the storage medium. We do not record reviews of papers that fail; we keep the chain of nodes that passed and the definitions of the parts. When papers meeting a set of criteria are wanted, the query is written in horseshoe terms, the horseshoe as search ontology, and the papers are pulled and read again. Rule drawn from this: a theory used as a component of the experiment, the treatment or the class format, is not the point of departure; it belongs to the research method.
- Point of departure and theoretical contribution: the point of departure is a theory, and the theoretical contribution modifies that theory. The paper's theory at the end is the point of departure plus the contribution. So the test of a point of departure is that the claimed contribution changes it, and when a paper does not state its point of departure clearly, infer it from the claimed contribution: the point of departure is the theory the contribution modifies. A theory the paper uses but does not change is reference base. The subject a paper teaches or implements is not its point of departure either; the theory it modifies is.

### Sources
- A document discussed in the making of a paper is a cited paper, named by author and year, for example Fischer (2006).
- A draft cites by author and year. That is the preferred style.
- Cite what the paper takes from another work: its words, ideas, facts, numbers, data, tables and figures, and a study the paper models on it. The credit is an author–date citation at the place the material is used, so that a reader can trace the material to its entry in the reference list; material without a citation reads as the authors' own, which is plagiarism even when unintended (Publication Manual, 7th ed., Sections 8.1 to 8.3). Name borrowed material by its citation, not by a name the reader cannot trace to a reference. Cite in the first sentence where the material appears, again in a new paragraph, and again after another source has come between; within one paragraph, while the source stays clear, do not repeat the citation in sentence after sentence (Section 8.1).
- The published paper is the authority. Co-authors, peer reviewers and citing authors have signed off on it, so its tables and numbers stand over the notes and files behind it.
- The precedence of a cited paper depends on peer review and on how much the paper is cited. Books and textbooks count for little and are cited only in passing.
- What a work is cited for depends on its role in the paper. The point of departure is the theory the contribution modifies. A theory that is used but not changed is reference base. A theory used in the experiment belongs to the method. The kind of contribution, theoretical or practical, matters too.
- A paper that extends an earlier paper keeps that paper's tables in the same layout and at the same level of detail, so the two papers can be set side by side. The format changes only by a stated decision. An addition to a table or to the method is decided by the authors and explained in the method; what the method does not explain does not belong in the paper.

### Measurements
- Measurements have a range, lowest first: a hallway discussion, a lab tool, an experiment result. A hallway discussion is talk between colleagues, including email; a reader cannot retrieve it or check it. A lab tool is engineering the lab does for itself to see where things stand. Readers assume it was done, so the paper does not need to state it. Its numbers are not findings and are not part of the research. Of these three, only an experiment result goes in the paper. A lab tool can supply only a plug number.
- Intuition is a concept of theory: what the authors expect to find, stated in terms of the theory. It is not a measurement and is not on that range. Authors do hold expectations, and readers of science know it. If the result differs from the intuition, the paper reports a surprising finding, because an unexpected result is where a theory gets extended.
- The subjects are measured, not the tools. When two groups differ in the tools they have, the groups are compared; the tools do not do the work.

### Mapping the parts to the three papers
- At Stanford engineering a thesis is typically three papers.
- The horseshoe of Fischer (2006), Fig. 3, maps onto the three papers by thirds: the first third (observed problem with metrics and scope, intuition, point of departure) is paper 1; the middle third (research questions, research tasks) is paper 2, theory development; the last third (results, contributions with power and generality, practical significance) is paper 3, implementation and validation in practice.
- A paper carries the whole chain, with a different emphasis. The research question runs through the three papers.
  - Paper 1 gives the literature review in full, shows where the gaps are, and hints at the contribution.
  - Paper 2 fills the gaps with a theory and claims the contribution. It may validate the theory simply, for example with a logic test.
  - Paper 3 restates the gaps and the theory briefly, so readers know what the paper is about, and does the large validation in practice, with people in the field. It does not develop the theory again; the contribution was already claimed in paper 2.
- In a paper, the experiment design holds the research method and the engineering implementation together; the implementation is the experiment's instrument. Theory development is a separate discussion, not inside the experiment design.
- Paper 1: problem statement through research questions. It is the literature review: it defines the problem statement, looks at the points of departure of the people who have done similar work, and usually defines what the measurable metrics are.
- Paper 2: research method through theoretical contribution, usually done by case study. It is the theoretical contribution: implementing the known theories still leaves something to be desired, the researcher tests several things, and finds a change to the theory. Example: Yves tests six things and finds that measuring the size of the workers' feet gives a better representation of the project's management, so Yves's contribution is that project management must include the measurement of the workers' feet. It often includes an engineering solution, for example sensors in the soles of boots.
- Paper 3: paper 3 repeats the theory of paper 2 and does the validation a second time, for the practical contribution; it is usually an example of how to implement the theory of paper 2, which solves the gap defined in paper 1. The practical contribution implements the new theory in the field with real workers; when that is too expensive, reality is replicated cheaply, such as a charrette with master's students in a lab on their lunch break.
- Theoretical and industry impact: people claim what they think it will be, but at the thesis the impact is not yet known, and it stays unknown for years, until the h factor of the paper and the industry revenue from the theory are seen.

### Example with zero theoretical impact: Yves Frinault, Fieldwire (without a PhD)
- Results are a measured metric against the task set, not adoption: list the PM tasks, then measure what share of them the mobile app covers. Adoption and revenue belong to industry impact.
- Fieldwire's research method is market implementation: in Yee, Fischer and Kam's taxonomy an indirect comparison, not a field experiment. (A field experiment has a control, and a market launch does not.)
- The record does not state that Fieldwire covers 100% of PM tasks. The validation would be: power in the commercial industry; generality across construction work and to construction-like industries (oil, agriculture, mining).
- Fieldwire horseshoe: problem, field crews work off paper; intuition, phone-based plan viewer; point of departure, desktop PM software; research questions, not stated; method, market implementation; implementation, the app; results, share of PM tasks covered; claimed contribution, not stated; validation, not published; theoretical impact, zero; industry impact, Hilti acquisition, about $300 million.

- Einstein horseshoe, for contrast: an unbroken chain from a stated problem (light speed in Maxwell versus Newton; Mercury's perihelion) through measured predictions (1.75 arcseconds deflection, 43 arcseconds a century) to the highest theoretical impact; revenue zero to Einstein, GPS later.

## Writing the paper

- The horseshoe is the paper. A paper covers what is in the horseshoe and typically does not cover what is outside it.
- An addition needs its case made: what it does in the horseshoe. An offhand comment is not a claim until that case is made.
- An item in the paper has a purpose in its argument. A sentence, fact, table or figure serves a part of the horseshoe, such as the problem statement, the point of departure, the research method, the results, the validation or a claimed contribution. A fact that does not serve a part is a stray fact, not an argument, however true it is; cut it. Sources: Strunk (1918), The Elements of Style, rule 13, "Omit needless words" (https://www.gutenberg.org/ebooks/37134); Mensh and Kording (2017), Ten simple rules for structuring papers, PLOS Computational Biology, 13(9), e1005619, rule 2 (https://doi.org/10.1371/journal.pcbi.1005619).
- Fill the parts from what the user said and from the sources. Do not bring in another theory that is unrelated to what the user said.
- A draft for review ends with the horseshoe in its own section, so a reviewer can very quickly get a summary.
- The introduction just needs to give the concept of the paper. The introduction is typically written last, and it keeps getting reworked.
- The literature goes in the literature review, not in the introduction. A reader already familiar with a paper simply skips the literature review.
- A working paper states what it expects to find. Once the study has run and measured it, the results are revised into the paper.
- An example or analogy in discussion is a pointer to the scale of the thing or to a point. It is not the subject and not a claim, and metaphors are not for the paper.
- Cite journal versions. Working papers are not appropriate to cite except in incredibly limited situations, or unless the paper is less than a year old. Open a source and confirm it before citing it; only what the authors have locked in is settled.
- Brackets mark real open items only. What can be done now goes in the paper, not in a bracket. Do not use "to confirm" marks: the authors review the paper.
- In a Google Doc, the version number goes inside the doc, not in the file name, because the file keeps changing. The line inside is there in case the paper is printed or strays, and it is eventually deleted.
- Write the draft as the final paper will read. A plug is a number, name or term that stands in until the real one exists; it goes in brackets and is replaced later. Do not rewrite the passage to describe the plug.
- A matter the authors have not decided goes in the paper as a bracketed author discussion.
- Introduce a term before using it, then use that term consistently.
- Page breaks and layout are addressed last, when the content is final.
