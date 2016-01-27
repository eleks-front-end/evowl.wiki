List of terms to describing certain entities:

* Assessment - Entity. Set of questions, algorithm to generate evaluation scenario, algorithm to calculate score, meta information (assessment description, related topics etc.)
* Evaluation - Entity. Session of evaluation of concrete test scenario by concrete user.
* Evaluation scenario - Entity. Each Assessment contains algorithm to generate test scenario, it means that we can have different forms for the same Assessment, for example we can randomize answers, or change somehow question order, provide some variation of the same assessment. Evaluation scenario is a concrete result of such algorithm - representation how user see scenario in specific evaluation session.
* Evaluation session - the same as Evaluation.
* Question - Entity. Specific question with set of possible answers, indication which answers a correct and meta information: additional information, that can be useful to identify root of this question, calculate evaluation score etc.
* Test scenario - the same as Evaluation scenario