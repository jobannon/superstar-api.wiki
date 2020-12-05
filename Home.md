# Purpose / Rationale
- The purpose of this wiki is to offer a guided walkthrough of the code decisions made while testing endpoints on the OMDb API
  [link here](https://www.omdbapi.com/)
- Please reference the sidebar ➡️ 

# Project Objectives

### To demonstrate proper use of: 
#### Test techniques:
  - Happy/sad paths
  - Testing multiple criteria when appropriate
  - Good test design
#### Good code management:
  - Proper use of PR's and branching
  - Appropriate commit messages
  - Well defined PR communication
  - Good documentation practices
#### Use of appropriate tooling:
  - CircleCI to ensure test compliance in production
  - Figaro gem to appropriately protect sensitive data
  - Style adherence through a code linter

# Other Reflections

- Why a wiki?
> This was an opportunity to learn another documentation tool (as opposed to writing another GitHub Readme).

- Why use CircleCI for such a small project?
> This was a chance to practice my craft and hone my skill in using automated testing tools.

- Why use RuboCop as a linter?
> In the absence of a style guide, I selected Rubocop to enforce code quality.  Ultimately, I would follow the style recommendations of the project, if one was available.  