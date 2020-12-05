## Design Decisions

- Provided messages in the assertion failures -allowing for more robust real-time feedback to the tester/programming team.
- Encapsulating required values in a variable for future modularity or adjustment

## Style

- Opted to have code style enforced by `Rubocop` style rules.
- Typically followed `assert_equal expected, actual` pattern per unit test

## Test Setup

- Opted for no test setup method in the suite
    - Kept readability high within each unit test at the cost of D.R.Y. code.
    - Given a greater context/larger codebase, could have opted for some code to be contained within a setup method
    - Additional test teardown was not necessary given the limited scope of the project but may become needed as the project expands.

## Other Assumptions

- That page one would be based on search term `thomas`
- This test suite is based on testing version `one` of this API per the documentation below.  If this version changes, this test suite will need updating.

  ![Untitled 3](https://user-images.githubusercontent.com/16090626/96175452-27ed5980-0ee8-11eb-9eab-d9b6b1554676.png)