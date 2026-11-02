# Retrospectives

## Sprint 1 (22/07 - 04/08)

**Continue (best practices to keep):**

- Holding regular team meetings to divide tasks, review the requirements document together, and share feedback before finalizing sections.
- Keeping GitHub (wiki, weekly reports, and Project board) consistently updated according to the professor's instructions.

**Start (process improvements to implement):**

- Starting technical deliverables, such as the video, earlier in the sprint instead of close to the deadline.
- Cross-checking the Word document and the GitHub Wiki more frequently to catch inconsistencies before they accumulate.

**Stop (problems or bottlenecks to eliminate):**

- Making last-minute edits to already-validated content (e.g., translating finished English sections), which introduces new errors that need to be corrected again.

## Sprint 1 Review Follow-up

**Continue (best practices to keep):**
- Keeping business logic in `services.py` instead of piling it into views — recognized directly by the monitor's code review.
- Maintaining automated test coverage (38 passing tests) as a proof that the code works, not just an assumption.
- Following the formal requirements specification template — scored 40/40.
- Using GitHub properly for sprints, meetings, and ownership tracking — scored 20/20.
- Recording the pitch in English, which earned the team a language bonus.

**Start (process improvements to implement):**
- Adding server-side validation (not only HTML `min` attributes) to every numeric field — the monitor found that `StockMovement.quantity` can still receive negative values if a request bypasses the form.
- Extracting the repeated "does the bakery exist" check into a custom Django decorator instead of duplicating it across views.
- Rehearsing the pitch out loud several times before recording, so it doesn't need to be read.
- Using realistic sample data during live demos instead of placeholder values.
- Testing the projector and technical setup before starting a live presentation.
- Adding a `README.md` and a `requirements.txt` file, even though not required yet, to make the project easier for anyone to run.

**Stop (problems or bottlenecks to eliminate):**
- Recording video segments where a team member's face isn't visible.
- Ending the video abruptly without a proper closing.
- Building a new feature by putting all the logic directly in the view instead of following the same layered pattern used elsewhere in the project.

## Sprint 2 (05/08 - 08/09)

**Continue (best practices to keep):**

- Keeping the layered separation (models → forms → services → views) in every new requirement, which made merging four features from three different people possible without rewriting anyone's code.
- Delivering each requirement together with its automated tests: the suite grew from 38 to 98 passing tests during the sprint.
- Closing the repository gaps raised in the Sprint 1 review by adding a `README.md` with setup instructions and a pinned `requirements.txt`.
- Naming forms and views after the requirement titles in the prioritisation table, so anyone can trace a requirement from the backlog to the code that implements it.
- Using `develop` as an integration step before `main`.

**Start (process improvements to implement):**

- Integrating `develop` into feature branches every few days instead of only at the end: a branch left open for a week came back with conflicts in six files and two migrations numbered `0005`, which stops Django from running.
- Agreeing who creates a migration before creating it, so two people do not number one at the same time.
- Opening a pull request for every change, including small ones, so the team can see what is entering `develop`.
- Promoting `develop` to `main` at the end of every sprint instead of leaving it behind for weeks.
- Writing the deliverable documentation in the wiki while the sprint runs, not in the last days before the deadline.

**Stop (problems or bottlenecks to eliminate):**

- Leaving branches open without merging them: the longer they wait, the more conflicts they collect against work that has already landed.
- Merging directly into `develop` without a pull request, which breaks the review step the team agreed on.
- Leaving half of the sprint's committed requirements unstarted until the final week.

## Sprint 2 (02/09 - 08/09)

**Continue (best practices to keep):**

- Meeting virtually with the professor during the sprint to show the diagrams and the progress so far. It was a short meeting, but the corrections she gave were small and easy to apply, and it is the reason the team arrived at the Sprint 2 presentation prepared instead of finding out about problems during the review.
- Agreeing on a naming convention that ties each form and view in the code to the requirement it implements. The team had already proposed it internally and the professor recommended the same thing in that meeting, so it was adopted with the backing of both.
- Keeping the layered separation (models → forms → services → views) in every new requirement, which made merging four features from three different people possible without rewriting anyone's code.
- Delivering each requirement together with its automated tests: the suite grew from 38 to 113 passing tests during the sprint.
- Closing the repository gaps raised in the Sprint 1 review by adding a `README.md` with setup instructions and a pinned `requirements.txt`.
- Using `develop` as an integration step before `main`.

## Sprint 3 — Follow-up meeting with the professor (29/09)

**Continue (best practices to keep):**

- Meeting virtually with the professor in the middle of the sprint. The conversation was short and to the point, and it let the team clear doubts before the delivery instead of discovering them at the review.
- Using that meeting to go over the diagrams. They were reorganised during the conversation and ended up complying with what was asked.
- Saying out loud the problems each member was having, so the professor knew the real state of the team and not only the finished work.

**Start (process improvements to implement):**

- Clarifying inside the team which requirements belong to the sprint and who owns each one. There was confusion about the FRs that took part of the meeting to untangle.
- Having a backup plan for hardware problems. Two members had trouble with a laptop charger during a week when the team had to show reports and progress in code.

**Stop (problems or bottlenecks to eliminate):**

- Arriving at the follow-up meetings with doubts about the requirements that the team could have resolved on its own beforehand.


## Sprint 3 — Sprint Review 3 (13/10)

**Continue (best practices to keep):**

- Delivering the committed requirements on time. Juan Manuel Ramírez and Isabella Hernández completed theirs for this delivery.
- Reporting blockers openly during the review instead of hiding them, which let the professor give the team a clear way forward.

**Start (process improvements to implement):**

- Finishing the committed requirements before the review date, so the delivery does not depend on a second chance.
- Raising a blocker as soon as it appears and not at the review, when there is no time left to help.

**Stop (problems or bottlenecks to eliminate):**

- Leaving part of the sprint's requirements unfinished until the day of the review.

**Outcome:** two members reported problems that kept them from finishing their requirements. The professor asked both of them to resolve those issues and complete the delivery, and the definitive Sprint 3 grade will be given afterwards.

## Sprint 4 — Final retrospective (03/11)

**Continue (best practices to keep):**

- Keeping the layered separation in every requirement: the database constraints in the models, the input checks in the forms, the business rules in the services and only the HTTP handling in the views. Four sprints in, a new requirement still has an obvious place to go, and that is why features written by different people merge without rewriting each other's code.
- Delivering each requirement together with its tests. The suite grew from 38 in Sprint 1 to 250 in Sprint 4, and it is what lets the team change shared code without being afraid of it.
- Reusing a rule instead of copying it. The loss report takes the expiration rule from FR06 and the unsold calculation from FR14, so when one of those definitions changes, it changes in one place.
- Naming forms, views and screens after the requirement titles in the prioritisation table, which is what makes a requirement traceable from the backlog to the code that implements it.
- Finding a structure for the diagrams and keeping it. This sprint there were almost no doubts about them: the three diagrams have a fixed convention for what is built and what is committed, and updating them became part of finishing a requirement instead of a task at the end.
- Asking the professor during the sprint instead of waiting for the review. The Sprint 3 problem was resolved that way, and the project moved forward.

**Start (process improvements to implement):**

- Keeping one visible place with the state of the sprint. The team worked well but tracked it badly: what was finished, what was merged and what was still open lived in different heads, and it took effort every week to reconstruct it.
- Merging pull requests while the sprint runs. Two stayed open for a week, which left work that was already finished and reviewed out of `develop`.
- Promoting `develop` to `main` at the end of every sprint. It has been written down as an improvement since Sprint 2 and was only done at the end.
- Committing and pushing work the same day it is written. Work that lives only in one machine is work the team cannot see, and it can be lost by a single branch change.

**Stop (problems or bottlenecks to eliminate):**

- Leaving requirements without a named owner. The ones that did not close this sprint are the ones nobody had clearly taken.
- Branching new work off a branch that has not been merged yet, which forces the pull requests to be merged in a fixed order.
- Arriving at the delivery week with sprint requirements still unstarted.

**What the four sprints leave us**

The project started well and the technical decisions held up: the same architecture that was designed in Deliverable 2 is the one running today, and the diagrams match the code. What cost the team was never the code, it was the organisation around it — the Sprint 3 delivery was the clearest case, and although it was resolved and the project moved forward, the pattern repeated in a smaller way in Sprint 4. The lesson is that a team can write good code and still arrive short, if nobody is keeping the state of the work visible.