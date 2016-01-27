List of terms to describing certain entities:

* **Assessment** _Entity_ - Set of questions, algorithm to generate evaluation scenario, algorithm to calculate score, meta information (assessment description, related topics etc.)
* **Evaluation** _Entity_ - Session of evaluation of concrete test scenario by concrete user.
* **Evaluation scenario** _Entity_ - Each Assessment contains algorithm to generate test scenario, it means that we can have different forms for the same Assessment, for example we can randomize answers, or change somehow question order, provide some variation of the same assessment. Evaluation scenario is a concrete result of such algorithm - representation how user see scenario in specific evaluation session.
* **Evaluation session** - the same as Evaluation.
* **Question** _Entity_ - Specific question with set of possible answers, indication which answers a correct and meta information: additional information, that can be useful to identify root of this question, calculate evaluation score etc.
* **Test scenario** - the same as Evaluation scenario
* **Evaluation Result** - result of _Evaluation_ of a concrete user