# 2020-16-12
Attendees: Michal Chromčák, Pavel Křížek, Markus Löning
## Agenda
1. `sktime` HCrystalBallWrapper
    - Current state in [PR 485](https://github.com/alan-turing-institute/sktime/pull/485)
    - Minimal working version (no support for in-sample predictions, prediction intervals, or index types other than date-time)
    - Next steps
        - Merge the pull request with this minimal form
        - If any feedback comes, react respectively
1. NeuralProphet
    - Promising new model built on top of PyTorch, with a very similar interface to the prophet
    - Already Opened [ISSUE 515](https://github.com/alan-turing-institute/sktime/issues/529) at `sktime`
    - Next steps
        - TBD
1. CyclicBoostingRegressor
    - No code available - would need to implement it by the [paper](https://arxiv.org/abs/2002.03425)
    - Next steps
        - If to implement - create it in a different library and make a wrapper for it here
1. Detrend and deseasonalize transformers
    - Problem: Tree-based models do not cope well with unseen range, which is often a case of series with a strong trend.
    - Next steps
        - Have a look at `sktime`'s [implementation] of detrenders (https://www.sktime.org/en/latest/examples/01_forecasting.html#Tuning) and whether to re-use it or do a custom implementation