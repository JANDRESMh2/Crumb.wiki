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