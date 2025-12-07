Handling the dataset

Handling the dataset data in pysindy

PySINDy configuration

Optimization or correctness techniques

[Section](https://pysindy.readthedocs.io/en/latest/index.html#related-packages)
- GUI for PySINDy(SEED2.0)[https://github.com/M-Vause/SEED2.0]

[Section](https://pysindy.readthedocs.io/en/latest/examples/tutorial_1/example.html#Generating-data-and-fitting-pysindy-models.)
- pysindy requires training data, typically observations of time series data. Observation arrays follow the following axis conventions: (spatial_1, ..., spatial_n, time, coordinate). For ODEs (no spatial dependence), that means the first axis is time, the second axis is coordinate. pysindy also requires the timepoints of the observations. While there are several ways to pass this information, the most straightforward is a 1-D array of timepoints.

[Section](https://pysindy.readthedocs.io/en/latest/examples/tutorial_1/example.html#Creating-the-model-object)
### Alternate ways of passing data to `fit()`
**Uniform timestep**
If all observations are separated by a uniform timestep, you can simply pass a scalar
$dt$ in place of an array or list of observation times
```python
# %%
dt = t[1] - t[0]
model.fit(X, t=dt, feature_names=["x", "y"])
model.print()
```

**Multiple Trajectories**

Depending on your use case, you may have multiple trajectories of the same system.
It is possible to fit multiple trajectories by passing `x` and `t` as lists of arrays.
In this case, each entry of the `x` list must have a corresponding number of time points
as the same entry in the `t` list, or you need to pass the scalar `t=dt`.  To wit:

```python
_, _, t2, x2, y2, x2_dot, y2_dot = gen_data2()

X2 = np.stack((x2, y2), axis=-1)

print(f"First trajectory has {len(t)} timepoints")
print(f"Second trajectory has {len(t2)} timepoints")
print(
    f"Since time intervals are not the same (dt1={t[1]-t[0]:.4f},"
    f"dt2={t2[1]-t2[0]:.4f}), we can't just pass t=dt"
)

model.fit([X, X2], [t, t2], feature_names=["x", "y"])
model.print()
```
 **Known `x_dot`**
The final data format you can use to fit a model is explicitly passing `x_dot`.
This can be useful if you measure the derivative (e.g. doppler, accelerometer),
if you calculate the derivative manually from another package,
or if you know the true derivative values and are evaluating the performance of SINDy
in a best-case scenario.
The array format is the same for `x_dot` as for `x`, and can be combined with
the multiple trajectories approach.

```python
X2_dot = np.stack((x2_dot, y2_dot), axis=-1)
model.fit(X2, t2, x_dot=X2_dot, feature_names=["x", "y"])
model.print()
```

[Section](https://pysindy.readthedocs.io/en/latest/examples/tutorial_2/example.html#Evaluating-a-SINDy-model)
Docs suggest there are 3 main ways of validating a PySINDy model. We will focus on predict and simulate, but this section is pretty good and should be used to explain in the report our options and decision-making process for val.
- Prediction: Sometimes, there’s no simple way to evaluate the functional form of the discovered model. Some use cases, such as model predictive control, care about immediate prediction but not the analytic differences between functions. In these cases, it makes the most sense to evaluate the predictive capability.
- Simulation: f we want to understand the behavior of a system over time, there’s no substitute for simulation. However, nolinear models of the type of SINDy are not guaranteed to have trajectories beyond a certain duration. Attempts to simulate near or beyond that duration may bog down or fail the solver. Here’s an example of a system that explodes in finite time, and cannot be simulated beyond it:

There is no straightforwards way to guarantee that a system will not blow up or go off to infinity, but a good prediction or coefficient score is a decent indication. The second problem with simulation is that the simulated dynamics may capture some essential aspect of the problem, but the numerical difference suggests a poor model. This simultaneous correctness and incorrectness can occur if the model recreates the exact period and shape of an oscillation, but is out of phase (e.g. confusing the predator and prey in lotka volterra). It can also occur in chaotic systems, which may mirror the true system very well for a time but must eventually diverge dramatically. 

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#A-note-on-solve_ivp-vs-odeint-before-we-continue)
- A note on solve_ivp vs odeint before we continue. The default solver for solve_ivp is a Runga-Kutta method (RK45) but this seems to work quite poorly on a number of these examples, likely because they are multi-scale and chaotic. Instead, the LSODA method seems to perform quite well (ironically this is the default for the older odeint method). This is a nice reminder that system identification is important to get the right model, but a good integrator is still needed at the end!
```
Initialize integrator keywords for solve_ivp to replicate the odeint defaults
integrator_keywords = {}
integrator_keywords["rtol"] = 1e-12
integrator_keywords["method"] = "LSODA"
integrator_keywords["atol"] = 1e-12
```

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Optimization-options)
### Optimizers
In this section we provide examples of different parameters accepted by the built-in sparse regression optimizers STLSQ, SR3, ConstrainedSR3, MIOSR, SSR, and FROLS. The Trapping optimizer is not straightforward to use; please check out Example 8 for some examples. We also show how to use a scikit-learn sparse regressor with PySINDy.
- STLSQ
- SR3
    - SR3-with trimming: SR3 is capable of automatically trimming outliers from training data. Specifying the parameter trimming_fraction tells the method what fraction of samples should be trimmed.
    - SR3 regularizers: The default regularizer with SR3 is the L0 norm, but L1 and L2 are allowed. Note that the pure L2 option is notably less sparse than the other options.
    - SR3-with variable thresholding: SR3 and its variants (ConstrainedSR3, TrappingSR3, SINDyPI) can use a matrix of thresholds to set different thresholds for different terms.
    - ConstrainedSR3: We can impose linear equality and inequality constraints on the coefficients in the SINDy model using the ConstrainedSR3 class. Below we constrain the x0 coefficient in the second equation to be exactly 28 and the x0 and x1 coefficients in the first equations to be negatives of one another. 
- MIOSR (a lot of options, avoid unless absolutely necessary): Mixed-integer optimized sparse regression (MIOSR) is an optimizer which solves the NP-hard subset selection problem to provable optimality using techniques from mixed-integer optimization. This optimizer is expected to be most performant compared to heuristics in settings with limited data or on systems with small coefficients.
- SSR-greedy algorithm: Stepwise sparse regression (SSR) is a greedy algorithm which solves the problem (defaults to ridge regression) by iteratively truncating the smallest coefficient during the optimization.
- FROLS-greedy algorithm: Forward Regression Orthogonal Least Squares (FROLS) is another greedy algorithm which solves the least-squares regression problem (actually default is to solve ridge regression) with norm by iteratively selecting the most correlated function in the library. At each step, the candidate functions are orthogonalized with respect to the already-selected functions. The selection criteria is the Error Reduction Ratio, i.e. the normalized increase in the explained output variance due to the addition of a given function to the basis.
- LASSO

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Ensemble-methods)
### Ensemble methods
One way to improve SINDy performance is to generate many models by sub-sampling the time series (ensemble) or sub-sampling the candidate library (library ensemble). The resulting models can then be synthesized by taking the average (bagging), taking the median (this is the recommended because it works well in practice), or some other post-processing.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Differentiation-options)
### Differentiation options
Rather than using one of PySINDy’s built-in differentiators, you can compute numerical derivatives using a method of your choice then pass them directly to the fit method. This option also enables you to use derivative data obtained directly from experiments.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Drop-end-points-from-finite-difference-computation)
- Drop end points from finite difference computation: Many methods of numerical differentiation exhibit poor performance near the endpoints of the data. The FiniteDifference and SmoothedFiniteDifference methods allow one to easily drop the endpoints for improved accuracy.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Differentiation-along-specific-array-axis)
- Differentiation along specific array axis: For partial differential equations (PDEs), you may have spatiotemporal data in a multi-dimensional array. For this case, the FiniteDifference method allows one to only differential along a specific axis, so one can easily differentiate in a specific spatial direction.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Smoothed-finite-difference)
- Smoothed finite difference: This method, designed for noisy data, applies a smoother (the default is scipy.signal.savgol_filter) before performing differentiation.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#More-differentiation-options)
- More differentiation options: PySINDy is compatible with any of the differentiation methods from the [derivative](https://pypi.org/project/derivative/) package. They are explored in detail in [this notebook](https://github.com/dynamicslab/pysindy/blob/master/examples/5_differentiation.ipynb).

PySINDy defines a SINDyDerivative class for interfacing with derivative methods. To use a differentiation method provided by derivative, simply pass into SINDyDerivative the keyword arguments you would give the [dxdt](https://derivative.readthedocs.io/en/latest/api.html#derivative.differentiation.dxdt) method.

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Feature-libraries)
- Feature libraries:
- Custom feature names: 
- Custom left-hand side when printing the model:
- Customize polynomial library-
- Fourier library
- Fully custom library
- Identity library
- Concatenate two libraries
- Tensor two libraries together
- Generalized library

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#Implicit-ODEs)
- Implicit ODEs

[Section](https://pysindy.readthedocs.io/en/latest/examples/1_feature_overview/example.html#PDEFIND-Feature-Overview)
- PDEFIND Feature Overview
PySINDy now supports SINDy for PDE identification (PDE-FIND) (Rudy, Samuel H., Steven L. Brunton, Joshua L. Proctor, and J. Nathan Kutz. “Data-driven discovery of partial differential equations.” Science Advances 3, no. 4 (2017): e1602614.). We illustrate a basic example on Burgers’ equation:

Note that for noisy PDE data, the most robust method is to use the weak form of PDEFIND (see below)!

- Weak formulation system identification improves robustness to noise: PySINDy also supports weak form PDE identification following Reinbold et al. (2019).
- GeneralizedLibrary: The GeneralizedLibrary is meant for identifying ODEs/PDEs the depend on the spatial and/or temporal coordinates and/or nonlinear functions of derivative terms.

Often, especially for PDEs, there is some explicit spatiotemporal dependence such as through an external potential. For instance, a well known PDE is the Poisson equation for the electric potential in 2D

[Section](https://pysindy.readthedocs.io/en/latest/examples/4_scikit_learn_compatibility/example.html#Working-with-Scikit-learn)

- Custom IVP integrator

- Cross-validation: PySINDy supports Scikit-learn-type cross-validation with a few caveats.
We must use uniform timesteps using the t_default parameter. This is because the fit and score methods of SINDy differ from those used in Scikit-learn in the sense that they both have an optional t parameter. Setting t_default is a workaround.
We have to be careful about the way we split up testing and training data during cross-validation. Because the SINDy object needs to differentiate the data, we need the training and test data to consist of sequential intervals of time. If we randomly sample the data, then the computed derivatives will be horribly inaccurate. Luckily, Scikit-learn has a TimeSeriesSplit object for such situations. If we really want to randomly sample the data during cross-validation, there is a way to do so. However, it’s more complicated.

Note that we need to prepend optimizer__, feature_library__, or differentiation_method__ to the parameter names.
- Cross-validation with TimeSeriesSplit
- Cross-validation without TimeSeriesSplit
- Sparse optimizers: Any of Scikit-learn’s [linear models](https://scikit-learn.org/stable/modules/linear_model.html) can be used for the optimizer parameter of a SINDy object, though we only recommend using those designed for sparse regression.

[Section](https://pysindy.readthedocs.io/en/latest/examples/5_differentiation/example.html)
- Differentiators in PySINDy






 - How to easily set initial conditions? UPPAAL Test cases?
 - Using probability SMC instead of classic or TiGa to avoid using the discretised version
 - Find limits of safe region for model using probabilistic reachability
 - One column or two column style? It would look too much like a paper


- Focus only on the positives, torchdiffeq
- Keep the report short
- Push the failure attempts to the end of the report (rework methodology)
- Highlight the novel ideas
    - Connecting a high quality nn model to uppal
    - Analysing the nn model with mechanistic interpretability through stochastic probability analysis (hypothesis testing + UPPAAL SMC). The point is that classic ODEs are analyzable and we want that type of insight into our black box model


Thoughts:
- When talking about training the model explain why it was not trained as a F(x) -> x+1, but rather as a rolling window. This is important because a model with the first approach tended to simply return the same value as the input and that would produce a high accurate model in theory as we have stiff dynamics and inertia.


More questions for Marco:
- Given the research style, structure and writing style, we are striving not to be schematic and try to write everything in flow, much like a paper. Do you want or prefer a lot of sections and subsections for the sake of readability?
- How formal should the writing style/tone be? As in it should sound like we are students, or a much more polished language
- Ask for permission for showing screenshots of Scheider Electric BMS web portal