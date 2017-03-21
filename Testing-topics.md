## STLC
Following steps are involved in Software Testing Life Cycle (STLC). Each step is have its own Entry Criteria and deliverable.

- **Requirement Analysis**. 
Understand the requirement in terms of what we will testing & figure out the testable requirements. The requirements can be either Functional or Non-Functional like Performance, Security testing. Also requirement and Automation feasibility of the project can be done in this stage (if applicable)

- [ ] List of questions with all answers to be resolved from business i.e. testable requirements
- [ ] Automation feasibility report (if applicable)

- **Test Planning**
Test Planning is most important phase of Software testing life cycle where all testing strategy is defined. This phase also called as Test Strategy phase. In this phase typically Test Manager involved to determine the effort and cost estimates for entire project.
The Result of Test Planning phase will be [Test Plan](http://www.softwaretestingclass.com/test-plan-template/) or Test strategy & [Testing Effort estimation](http://www.softwaretestingclass.com/software-estimation-techniques/) documents.

- [ ] Test Plan or Test strategy document.
- [ ] Testing Effort estimation document.

- **Test Case Development**
This is the phase of STLC where testing team write down the detailed test cases. Along with test cases testing team also prepare the test data if any required for testing. Once the test cases are ready then these test cases are reviewed by peer members or QA lead.
Also the Requirement Traceability Matrix (RTM) is prepared. The Requirement Traceability Matrix is an industry-accepted format for tracking requirements where each test case is mapped with the requirement. Using this RTM we can track backward & forward traceability.

- [ ] Test cases.
- [ ] Test data.
- [ ] Test Automation Scripts (if required).

- **Environment Setup**
Basically test environment decides on which conditions software is tested. This is independent activity and can be started parallel with Test Case Development. In process of setting up testing environment test team is not involved in it. Prepare the smoke test cases to check the readiness of the test environment setup.

- [ ] Test Environment will be ready with test data.
- [ ] Result of Smoke Test cases.

- **Test Execution**
Once the test case is passed then same can be marked as Passed. If any test case is failed then corresponding defect can be reported to developer team via bug tracking system & bug can be linked for corresponding test case for further analysis.
If any of the test cases are blocked due to any defect then such test cases can be marked as Blocked, so we can get the report based on how many test cases passed, failed, blocked or not run etc. 

- [ ] Test case execution report.
- [ ] Defect report.

- **Test Cycle Closure**
Call out the testing team member meeting & evaluate cycle completion criteria based on Test coverage, Quality, Cost, Time, Critical Business Objectives, and Software. Discuss what all went good, which area needs to be improve & taking the lessons from current STLC as input to upcoming test cycles, which will help to improve bottleneck in the STLC process. Test case & bug report will analyze to find out the defect distribution by type and severity. Once complete the test cycle then test closure report & Test metrics will be prepared. Test result analysis to find out the defect distribution by type and severity.

- [ ] Test Closure report
- [ ] Test metrics