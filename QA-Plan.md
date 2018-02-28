Workflows used during pre-production, alpha and beta. Software to be used, milestone
delivery protocol, bug properties. Process for Quality Testing (is it fun?).

# QA Workflow

During de development of the game we’ll make a release every two weeks to make internal tests, with the objective of finding bugs. A part of playing for looking for general bugs we’ll make five tests, which will be the next ones:

- **Unitary test**: Test every module individually.

- **Strees prove**: Send an excessive number of inputs to the game to make it crash (it’s used to test the resistance of the game).

- **Integration test**: Test the modules already tested in the unitary test but this time as a group.
- **Functionality test**: We test if the game has all the functionalities that it’s supposed to have.

- **Acceptation test**: This test is to prove if the game can satisfy the users.

A part of using those releases to search for bugs we’ll use them also to balance the game and avoid overpowered items or abilities and underpowered items or abilities.

# Software Used

To store all the problems we find we'll use the Issues tool of Github version 1.0.13

# Bug Properties

We’ll classify the problems we find with a scale of severity and priority. The severity scale will be separated in:
-Critical
- **High**
- **Low**
- **Blocker**
- **Trivial**

The priority scale will be numbered from 1 to 5, where 5 will be the less important to solve and 1 the problems that must be solved immediately.

We’ll also note how to reproduce the bug, the test used to find it and how often it appears in the game.

# Milestone Delivery Protocol

About 5 days before every milestone we’ll make a release that will be tested as all the others, but we’ll also ask for external testing, with the objectives of finding all the problems we can to be able to solve them before the date we have to accomplish the milestone.

As with the problems of all the releases we'll list them the same way so we can have all of them documentated.
