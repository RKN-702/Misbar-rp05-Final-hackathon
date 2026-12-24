# Hackathon Team Sign-up

## About

Hackathon Team Sign-up is a rule checker for hackathon organisers that decides whether a new team is allowed to register and what happens to a team that drops below three members after sign-up.

## How to use it

1. Call `can_register(members, has_designer, hours_before_start)` to check a new team; it returns `True` only for a team of 3 to 5 members with at least one designer, registered 48 hours or more before the hackathon starts.
2. Call `team_status(members, hours_since_drop)` after a member leaves; it returns `"active"` if the team still has 3 or more members, `"waiting"` while the team is short and the 24-hour grace period is not over, and `"cancelled"` once the 24 hours are over.
3. Run `pytest` to check all the test cases in `test_rules.py`.

## How to add a change

1. Create a new branch from the issue you are solving, and give it your name, for example `tests-rakan`.
2. Change the files on your branch, commit with a clear message that says what changed, and push the branch.
3. Open a pull request that fills in the template, ask a teammate to review and approve it, and let the reviewer press Merge; never merge your own pull request.

## Team

- **Rakan Alzahrani (`RKN-702`) — Product Owner:** Speaks for the user and leads the problem statement, requirements, user stories and README.
- **Rakan Alzahrani (`RKN-702`) — Software Developer:** Leads the design, the one-line bug fix in `rules.py`, and the `v1.0.0` release.
- **Zaid Al-Zuwaid (`zaidooo290`) — QA Tester:** Finds bugs and reports them clearly. Leads bug discovery and the labelled bug issue.
- **Ziyad Al-Yahyai (`250426-tech`) — QA Engineer:** Turns test cases into code in `test_rules.py` and re-tests after the fix.
- **Abdulaziz Al-Qahtani (`azzoooozzz`) — Software Developer:** Maintains the design, `rules.py` and releases.
