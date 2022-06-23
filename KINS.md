## Theory

[KINS: knowledge injection via network structuring.](https://apice.unibo.it/xwiki/bin/view/Publications/KinsCilc2022)

KINS is a SKI algorithm based on ___structuring___. This means that the injection step consists in creating ad-hoc layers (modules) from the prior symbolic knowledge which mimic the behavior of the provided formulae. One can decide at which layer from the starting predictor inject the new modules.

![kins architecture](https://raw.githubusercontent.com/psykei/psyki-python/main/wiki/figures/kins/architecture.svg)

___X___ is the network input, ___H<sub>i</sub>___ are hidden layers of the network, ___Y___ is the output layer.
Blue boxes are modules created from logic rules representing the prior knowledge.

![kins api](https://raw.githubusercontent.com/psykei/psyki-python/main/wiki/figures/kins/api.svg)