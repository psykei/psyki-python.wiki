## Overall design

The design of PSyKI is inspired by a common SKI workflow that has been derived analyzing SKI algorithms from the literature.
There are 4 macro stages during SKI:
- the first one is straight forward and it consists in __parsing__ the symbolic knowledge into some data structure like an AST (abstract syntax tree);
- then there is the need to pass from crispy logic rules (they can be either true or false, there is no in-between) to a continuous interpretation (usually into [0, 1] range) to later inject them into a sub-symbolic predictor, we call this step __fuzzification__;
- the __injection__ stage is algorithm-specific, however the vast majority of literature works fall back into three macro families (_constraining_, _structuring_, _embedding_). The output of this step is a predictor capable of exploiting the prior knowledge;
- finally __training__ is virtually always required.

![SKI workflow](https://raw.githubusercontent.com/psykei/psyki-python/main/wiki/figures/psyki/ski-workflow.svg)

## Design

Following the previous workflow, we designed PSyKI in such a way to offer support (an abstraction) to each stage of the workflow.
The main entity of PSyKI is the __Injector__. An __Injector__ is a SKI algorithm for a specific predictor. The user can _inject_ prior symbolic knowledge encoded in a set of __Formula(e)__ and obtain a new predictor that is able to exploit the knowledge during the training (and after it). An __Injector__ requires a __Fuzzifier__ to map crispy logic formulae into a continuous interpretation.

![PSyKE class diagram](https://www.plantuml.com/plantuml/svg/XP9FJy904CNl_HIJdXJ3mIlnW68q9iIOS3GUXktIZDq_PFz80Fdkrcu7Q6tmqdJVlDtNz-jEVK0NebRP6aM5fGHV4Uop381Ca6w5GiAB-PGYMBUlLO0RM3jPqAymWJT-RKVKMAzMrkceK4vWJZwyFwNbntLtmw4RqxhsVJdkThGYUOp_8a-N8kxDzk_XCsjyS4Y6J7awyT3nB8AB8aJNizGUeT1xcADU5ZZ7RLT-bM5ZNJMpUcqzZvWPZ24VvTmjo-eXarQs995OirHWm5fEuaak7MgDBG2EVKpU4pM0jlNnUsE5dkI6nAuPi_vi2wawoY8ksnOFaLJ19G2Qnx7BtVTutA_RE1XNiWp37Z8oyRvlw0JUSzRg7sigsfY6WfAdNptbjrIJfKjw0CdPnMYcPsiOrVFyDh_0f0UKTmp3uPlDLsC4zQywP5DfYgZL3m00)

A __Formula__ is a visitable data structure that encodes one logic rule written in a specific logic formalism.
Right now there is support for Datalog formulae (with negation but without function symbols, aka no recursion).
A __Fuzzifier__ transforms a __Formula__ into a sub-symbolic object (e.g., ad-hoc layers of neural networks, continuous functions, etc.).

![Formula structure](https://github.com/MatteoMagnini/ski-extraamas-2022/blob/87fc48ed4f306e7688caf6f0f754904e1c9959f4/figures/grammar.svg)