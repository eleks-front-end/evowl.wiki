## This page will be divided into smaller "per object" pages for more convenient access

### Answer
status: [under discussion]
* id - GUID. Uniq identifier in system.
* author - String. Id of user, who created this assessment.
* created - Timestamp. Point in time when this assessment been created.
* value - string, markdown. Text of the answer.

### Evaluation question
status: [under discussion]
Used in evaluation process, it consist only information needed to render question. It doesn't have information about correct answers or additional information. Also this object should be taken not from main question repository, but from the concrete evaluation scenario.
* id - GUID. Uniq identifier in system.
* question - String, markdown. Question (smile)
* type - String. One of the defined question types.
* answers - Array of [Answers]. List of available answers for this question.
