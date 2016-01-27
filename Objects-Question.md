# Question

status: [under discussion]

## Properties
 - id (guid) - Uniq identifier in system.
 - author (string) - Id of user, who created this question.
 - created (timestamp) - Point in time when this assessment been created.
 - question (string, markdown) - Question stem
 - type (enum[QuestionType]) - One of the predefined question types. For example question with single answer or question with multiple answers.
 - answers (array[Answer]) - List of available answers for this question.
 - correctAnswer (array[guid]) - List of answers id's, that are correct.
 - tags (array[string]) -  Set of some sort of meta information for general purpose.
 - categories (array[string]) - Set of topics that this question is related to.
 - notes (array[Note]) - List of notes for this question produced by users.
