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

- **Rakan Alzahrani — Product Owner & Software Developer:** Represents the user, defines the product vision and requirements, writes user stories, maintains the README, contributes to software development, and oversees the project implementation.
- **Zaid Al-Zuwaid — QA Tester:** Identifies bugs, reports issues, tests functionality, and verifies that fixes work correctly.
- **Ziyad Al-Yahyai — QA Engineer:** Designs and writes test cases in `test_rules.py`, evaluates test coverage, and performs regression testing after fixes.
