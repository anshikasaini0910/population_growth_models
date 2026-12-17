# Population Growth Models in Python

This project models bacterial population growth over a 24-hour period using Python in Google Colab. It implements exponential and logistic growth equations, compares simulated doubling times with the analytical formula, and fits a logistic model to a simulated noisy dataset using `scipy.optimize.curve_fit`.

## Project Tasks Completed

1. **Growth Functions:** Implemented functions for exponential growth (`N(t) = N0 * exp(r * t)`) and logistic growth (`N(t) = K / (1 + ((K - N0) / N0) * exp(-r * t))`).
2. **24-Hour Simulation:** Simulated bacterial population growth over 24 hours starting at `N0 = 100 cells` with a carrying capacity `K = 5000 cells` across three growth rates (`r = 0.25, 0.30, 0.35 h^-1`), with all plot axes labelled with units (`hours`, `cells`).
3. **Doubling Time Comparison:** Calculated the doubling time directly from the simulated curves and verified it against the theoretical formula `ln(2) / r`.
4. **Curve Fitting:** Generated a simulated dataset by adding random Gaussian noise to a logistic growth curve (`r = 0.35 h^-1`) and fitted the logistic model using `scipy.optimize.curve_fit`, reporting the estimated parameters (`N0` in `cells`, `r` in `h^-1`, and `K` in `cells`).

## Biological Meaning of Parameters

* **Intrinsic Growth Rate (`r`, unit: `h^-1`):** Represents the maximum per-capita rate at which a bacterial population divides under ideal conditions with abundant nutrients and no space restrictions. A higher `r` means faster cell division and a shorter doubling time.
* **Carrying Capacity (`K`, unit: `cells`):** Represents the maximum population size that a given environment or culture medium can sustainably support. As the population approaches `K`, the birth rate equals the death rate due to nutrient depletion, limited space, and metabolic waste build-up.

## When Exponential Growth Stops Being Realistic

Exponential growth is only realistic during the early log (exponential) phase when cell density is low and resources are effectively unlimited. It stops being realistic as soon as the population grows large enough for density-dependent limiting factors to take effect—specifically when nutrients start running out, physical space becomes crowded, or toxic by-products accumulate in the medium. Beyond this point, the growth rate slows down and diverges from the exponential curve.

## Limitations of Each Model

* **Exponential Growth Model:** Assumes unlimited resources and an unchanging environment, predicting infinite population growth without ever reaching a plateau or declining.
* **Logistic Growth Model:** Assumes a fixed carrying capacity (`K`) and an instantaneous response to crowding; it does not capture the initial lag phase (adaptation period before division starts) or the eventual death phase caused by nutrient exhaustion and toxin accumulation.

## Tools and Libraries Used

* Python 3 (Google Colab)
* NumPy
* Matplotlib
* SciPy (`scipy.optimize.curve_fit`)
