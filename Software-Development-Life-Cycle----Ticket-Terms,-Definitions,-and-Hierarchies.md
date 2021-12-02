Jira, ADO, Git Oh My!!!

What does the three have to do with ticket terms, definitions, and hierarchies. In each, Agile tickets are defined and represented slightly differently. While a correlation can be made between a ADP BPI and a Epic, the work that is describe can vary.

My goal is to define terms, definitions and hierarchies that can be applied to any Project Management software. 

# Epics
- A large body of work that can be broken down in to smaller pieces. 
- Has a clearly defined deliverable or goal [[2]](#references).
- May involve several teams and sprints to complete. 
- Should have a stakeholder or owner who can:
  - Be able verify that the epic requirements have been meet.
  - Be able to answer or find the answer to question involving the Epic
  - Be able to make decision or get a decision when needed for the Epic

## When is an Epic done?
An Epic is done when the stakeholder or owner verifies that all requirements have been meet. The environment to which this verification takes place may differ depending on the environment set up of the team, but is best done in a Staging or QA environment (_See [Environments]() for details_).  

When a stakeholder or owner is not part of the Epic, the Development should considered an Epic to be completed once all stores under the have been completed. Its best that a Team Lead or Manager verifies the competition of the Epic.

## Notes & Thoughts
Reading through some of the resource listed below, Epics comes from a Theme or Initiative of the company. Some examples of an initiative or theme may be as followed:
- Meet Oregon Department of Education Regulation for 2023
- Increate Move ticket sales by 10%
- Hire more college applicants across all engineering fields.

In these example, Initiatives are large and may contain more then one epic from different departments or teams. The epic describes a body of work that is a tangible goal to meet a incentive or theme.

### Hierarchy
```
|-- Theme / Initiative
  |-- Epics
    | -- ?
```

## Example
Meet Oregon Department of Education 2023 regulations for a secure student portal.

**Regulation Requirements**
- Student data must be stored securely.
- Secure Student Portal must have an uptime of 95%.
- Secure Student Portal content should have translations in native languages if a student population is over 60% of the native language. 
- Information regarding a student performance should be individualizes and only viewable between the student and the teacher of the subject.
- Parents of students (under the age of 6) should be able to view student performance through a parent account associated to a student. 
- Secure Student Portal must be viewable of phone and tables, with minimal support for the follow devices .....



# References: 
1. [Agile Epics: definitions, examples, and template](https://www.atlassian.com/agile/project-management/epics)
2. [Epics, Features and User Stories](https://medium.com/webill/epics-features-and-user-stories-21be70d1ac17)