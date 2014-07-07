## Automated tests

We practice test-driven development and as such write unit and integration tests during the development. As part of our [[Definition of Done]] a change done always has automated tests.

## Manual tests

In addition to the automated tests, which cover the possible failure scenarios we know about, we need additional manual testing to cover scenarios and issues we didn't anticipate. 
Always remember - these tests are intended to break it if possible: [Dilbert on testing](https://www.youtube.com/watch?v=QmhG2D2CJr0)

### Guidelines

* Every new feature gets a "QA" task for doing manual tests.
* The developer who has implemented the feature shouldn't be involved in QA for his task.
* QA is done as "pair-testing", one of the pair is testing, the other is trying to find ways to break it.
* Tests are performed in a customer-like environment using the rpm package.
* The test pair checks that the acceptance criteria are met.
* The test pair does ad-hoc testing to find issues not covered by acceptance
  criteria.
* All found bugs are reported as GitHub issues and are added to a "Bugs" check
  list on the Trello card (see [[Bug Reports]]).