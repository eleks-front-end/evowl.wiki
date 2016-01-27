# Assessment

Set of questions, algorithm to generate evaluation scenario, algorithm to calculate score, meta information (assessment description, related topics etc.)

status: [under discussion]

## Properties
 - id (guid) - the unique identifier of the assessment in system(guid, uuid, objectId, etc.).
 - author (string) - Id of user, who created this assessment.
 - title (string) - Title of the assessment, it should represent the topic of this assessment in a few words
 - created (timestamp) - Point in time when this assessment was created.
 - summary (string, markdown) - Brief description of assessment topic and purpose, what should validate this assessment.
 - averageTime (number)(int) - Number, integer. Amount of seconds that needed to perform this assessment in average.
 - description (string, markdown) - Full description of the assessment.
 - intro (string, markdown) - Information that will be shown when user starts the test, but before first question.
 - questions (array[Question]) - List of questions that assessment consist of.
 - scenarioAlgorithm (string) - The name of algorithm, registered in the system, to generate concrete test scenario.
 - resultAlgorithm (string) - The name of the algorithm, registered in the system, to calculate evaluation result.
 - tags (array[string]) - Set of some sort of meta information for general purpose.
 - categories (array[string]) - Set of topics that this assessment related to. Can be used for filtering, grouping, informing or other purposes.
 - notes (array[Note]) - Set of informations related to this assessment produced by users. It can be some explanation by author, or feedback from users, or ideas how to improve this test.
