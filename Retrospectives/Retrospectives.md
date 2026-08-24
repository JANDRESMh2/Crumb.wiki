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