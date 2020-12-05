## VCR/Fixture/Mock API calls
#### Intentionally Not Implemented

- Given the limited scope and the generosity of the rate limit, this was not required.  If this was a production-level test, it could be considered in the planning stages.
- The OMDb docs indicate a free API key has a rate limit of 1,000
- In a production scenario it may not be necessary to always test against live data
    - One would need to weigh any performance costs/benefits of testing against a live API vs. using a fixture/VCR recording in your testing

## Collection Enumeration

- Some of the tests enumerate thru entire collections.  There may be ways, as the purpose of the test suite is expanded, to speed up certain groupings of tests that iterate through similar collections
    - For this exercise, I opted to keep the iteration simple and clear.