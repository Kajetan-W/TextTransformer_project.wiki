# Sprint 1 Retrospective

At the end of Sprint 1, the team held a retrospective to reflect on how we worked
and to define improvements for Sprint 2. We delivered all planned features, but a
few organisational problems — above all poor time management — reduced our result,
and we agreed on concrete actions to address them.

## What Went Well
- All planned text-transformation features and the REST API were implemented and working.
- The Decorator design pattern and continuous integration (GitHub Actions) were set up correctly.
- The team collaborated through feature branches and pull requests.

## Key Findings and Action Items

### 1. Poor time management
**Issue:** Too much work was left until the very end of the sprint. Tasks and
integration piled up right before the deadline, leaving almost no time to review
the final increment — at one point a member's part arrived only hours before the
presentation.

**Action:** Set an internal deadline one day before the real one, split work into
smaller tasks that start early in the sprint, and check progress mid-sprint so
nothing has to be rushed at the end.

### 2. Definition of Done not verified before release
**Issue:** The increment was tagged and submitted without checking every
Definition-of-Done item. The generated Javadoc was missing from the released
build, which failed an obligatory DoD item and cost the team all of its Business
Value points.

**Action:** Keep a Definition-of-Done checklist and go through it before tagging
any release, including building the package and confirming the Javadoc is
actually included in it.

### 3. Non-code deliverables were overlooked
**Issue:** The UML class diagram was not delivered, because diagrams and
documentation were treated as less important than coding and were dropped when
time ran short.

**Action:** Assign a clear owner to each non-code deliverable (diagrams,
documentation) during planning, and track them as normal tasks in the backlog.

### 4. Unclear task ownership and late integration
**Issue:** It was not always clear who was responsible for a given task, so some
work was assumed to be "someone else's job," and changes were merged in one large
batch at the end of the sprint.

**Action:** Assign every backlog item and task to a named person in GitHub Issues,
and integrate changes continuously through small, frequent pull requests instead
of one big merge.

## Summary

Sprint 1 delivered all planned functionality, but poor time management and an
unverified release cost the team points it had effectively earned. The main
lesson is to manage time deliberately — start earlier, verify the Definition of
Done before releasing, and own deliverables clearly. Applying these actions should
make Sprint 2 calmer and higher-scoring.
