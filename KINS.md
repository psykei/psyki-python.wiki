## Theory

[KINS: knowledge injection via network structuring.](https://apice.unibo.it/xwiki/bin/view/Publications/KinsCilc2022)

KINS is a SKI algorithm based on ___structuring___. This means that the injection step consists in creating ad-hoc layers (modules) from the prior symbolic knowledge which mimic the behavior of the provided formulae. One can decide at which layer from the starting predictor inject the new modules.

![kins architecture](https://raw.githubusercontent.com/psykei/psyki-python/main/wiki/figures/kins/architecture.svg)

___X___ is the network input, ___H<sub>i</sub>___ are hidden layers of the network, ___Y___ is the output layer.
Blue boxes are modules ___R<sub>j</sub>___ created from logic rules representing the prior knowledge.
Modules can be trainable or not, depending on the user's choice.

## API

To create a new KINS injector the user must provide a prior neural network built with _tensorflow_:
```python
injector = NetworkComposer(my_neural_network)
```
By default the _fuzzifier_ of this injector is __SubNetworkBuilder__.
This means that the provided formulae will be encoded into ad-hoc layers following a well defined mapping from crisp logic rules into a continuous interpretation in such a way that each module outputs a value close to 1 if the evaluation of the formula is true, 0 otherwise.
For more details about this fuzzification we suggest to read the [paper](https://apice.unibo.it/xwiki/bin/view/Publications/KinsCilc2022).

The user can inject a set of __Formula__e and obtain a new predictor:
```python
new_predictor = injector.inject(my_formulae)
```

![kins api](https://raw.githubusercontent.com/psykei/psyki-python/main/wiki/figures/kins/api.svg)