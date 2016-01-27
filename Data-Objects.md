## This page will be divided into smaller "per object" pages for more convenient access

### Answer
status: [under discussion]
* id - GUID. Uniq identifier in system.
* author - String. Id of user, who created this assessment.
* created - Timestamp. Point in time when this assessment been created.
* value - string, markdown. Text of the answer.

### Assessment 
status: [under discussion]
* id - GUID. Uniq identifier in system.
* author - String. Id of user, who created this assessment.
* title - String. Title of the assessment, it should represent the topic of this assessment in few words
* created - Timestamp. Point in time when this assessment been created.
* summary - String, Markdown. Brief description of assessment topic and purpose, what should validate this assessment.
* averageTime - Number, integer. Amount of seconds that needed to perform this assessment in average.
* description - String, Markdown.Full description of the assessment.
* intro - String, Markdown. Information that will be shown when user starts the test, but before first question.
* questions - Array of [Questions]. List of questions that assessment consist of.
* scenarioAlgorithm - String. The name of algorithm, registered in the system, to generate concrete test scenario.
* resultAlgorithm - String. The name of the algorithm, registered in the system, to calculate evaluation result.
* tags - Array of strings. Set of some sort of meta information for general purpose. 
* categories  - Array of strings. Set of topics that this assessment related to. Can be used for filtering, grouping, informing or other purposes. 
* notes - Array of [Notes]. Set of informations related to this assessment produced by users. It can be some explanation by author, or feedback from users, or ideas how to improve this test.

### Note
status: [under discussion]
* id - GUID. Uniq identifier in system.
* author - String. Id of user, who created this question.
* created - Timestamp. Point in time when this assessment been created.
* value - String. Test of the note.

### Question
status: [under discussion]
* id - GUID. Uniq identifier in system.
* author - String. Id of user, who created this question.
* created - Timestamp. Point in time when this assessment been created.
* question - String, markdown. Question (smile)
* type - String. One of the defined question types. For example question with single answer or question with multiple answers.
* answers - Array of [Answers]. List of available answers for this question.
* correctAnswer - Array of answers id. List of answers id's, that are correct.
* tags - Array of strings. Set of some sort of meta information for general purpose. 
* categories  - Array of strings. Set of topics that this question related to.
* notes - Array of [Notes]. List of notes for this question produced by users.

### Evaluation question
status: [under discussion]
Used in evaluation process, it consist only information needed to render question. It doesn't have information about correct answers or additional information. Also this object should be taken not from main question repository, but from the concrete evaluation scenario.
* id - GUID. Uniq identifier in system.
* question - String, markdown. Question (smile)
* type - String. One of the defined question types. 
* answers - Array of [Answers]. List of available answers for this question.

### Question types
 - single correct answer
 - multiple correct answers