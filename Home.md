# Introduction
This wiki page provides an overview of the velocity calculation of an absorption feature of broad-line Type Ic, along with the equations and methodologies used for fitting Gaussian models to absorption features in supernova spectra.

# Problem Description
Gamma-ray bursts (GRBs) are one of the most energetic and violent cosmic explosions. However, we lack understanding of the explosion mechanism and their progenitors. Long-duration GRBs have been observationally linked to a particular class of stellar explosions known as broad-lined Type Ic supernovae (SNe Ic-bl)(Modjaz et al., 2016). SNe Ic-bl supernovae mark the death of massive stars that have lost their outer hydrogen and helium layers, either through stellar winds and/or interaction with a binary companion.
A detailed analysis of the spectra of SNe Ic-bl gives insight into the explosion and progenitor system, which eventually contributes to broader knowledge of stellar evolution. 

Studying photospheric velocity of a supernova ejecta can provide information about kinematics, such as explosion energy and ejecta mass, and thus information about the progenitor before explosion. One of the standard methods for calculating photospheric velocity is to track the Fe II λ 5169 line in optical spectra
of a supernova, as suggested by Branch et al. (2002). However, it is not trivial to identify the Fe II λ 5169 line in SNe Ic-bl because Fe II λλ 4924, 5018 lines are blended into the Fe II λ 5169 line due to very high expansion velocity. 

The goal of this work is to fit a Gaussian model to an absorption feature of SNe Ic-bl and calculate velocity from and associated uncertainty from the Gaussian fit. It is worth mentioning that choosing the Gaussian model only assumes Doppler broadening; however, this is a simplified assumption for an absorption feature in SNe Ic-bl because there are usually other broadening mechanisms at play. 

# Model Definition
We are fitting a Gaussian model to the absorption feature. There are three parameters in the fit: 

a = amplitude of the absorption feature

$\lambda_{o}$ = central wavelength of the absorption feature

$\sigma$ = standard deviation, determining the spread or width of the absorption

$f(x) = a\times e^{-\frac{(\lambda - \lambda_{o})^2}{2\sigma^2}}$


where $\lambda$ = wavelengths at which the absorption is measured.

# Prior Distribution
probability distribution that represents the initial beliefs or assumptions about the parameters of a model before observing any data.

We assume uniform prior distribution for a, $\lambda_{o}$, and $\sigma$ following Modjaz et al. 2016. 

Uniform Probability Distribution:

$f(x|a, b) = \frac{1}{b - a}$

x = parameter

a = lower bound of the variable

b = upper bound of the variable

# Prior Choices following Modjaz et al. 2016:
a: a number between 0.05-0.6

$\lambda_{o}$ in terms of observed wavelength, $v_{o}$: Typical velocity range for absorption features in a high velocity core-collapse supernovae is 8,000-40,000km/s

$\sigma$ in terms of observed wavelength, $v_{o}$: 5000-20,000 km/s, where positive
values refer to wider kernels. In Doppler broading, $\sigma_{\lambda} = \lambda_{s} \cdot \frac{\sigma_v}{c}$; $\lambda_{s}$ is the rest wavelength.

# Likelihood Function
Likelihood function tells how well the proposed parameters fit the observed data. Since we are fitting a Gaussian model to the absorption feature, the natural choice of the likelihood function would be the probability density function of a Gaussian distribution.  The likelihood function for a Gaussian distribution is:
$L(\mu, \sigma^2) = \prod_{i=1}^{n} \frac{1}{\sqrt{2\pi}\sigma} \exp\left(-\frac{(x_i - \mu)^2}{2\sigma^2}\right)$
where $\mu$ is the mean, $\sigma^2$ is the variance, $x_{i}$ are the observational data. 

# Posterior Distribution
In the Metropolis-Hastings algorithm, after proposing new parameter values, we need to decide whether to accept or reject these proposed values. This decision is based on an acceptance ratio.
acceptance ratio, $\alpha$: determines whether to accept or reject the proposed $\theta'$. Acceptance ratio $\alpha$ is defined by,
$\alpha(\theta,\theta') = min(1,\frac{p(\theta'|D)\cdot q(\theta|\theta')}{p(\theta|D)\cdot q(\theta'|\theta)})$
where $p(\theta'|D)$ is the posterior probability of the current parameters given the data, $q(\theta'|D)$ is the posterior probability of the proposed parameters given the data, $q(\theta'|\theta)$ is the probability of proposing $\theta'$ given $\theta$ from the proposal distribution, and  $q(\theta|\theta')$ is the probability of proposing $\theta$ given $\theta'$ from the proposal distribution.

# Test Cases
1. Chi-square value: to assess the goodness of a Gaussian fit to observed data. 
2. LMFit Python Package: code results are compared with the results from LMfit. 
3. Compared with results from Modjaz et. al. 2016: 
![Velocity of SN 2012ap](https://github.com/Noshin26/ASTR5470_final_project/blob/main/2012ap.png)
4. Python Unittest to test key functions: python script gaussian_mcmc_fit_tests.py is available. 

Uncertainty in Modjaz et al. 2016 comes from both the uncertainty from the MCMC and the uncertainty in the mean template of SNe Ic, thus the uncertainty is much larger than what we get from the code. I currently do not know how to do get the uncertainty in the mean template of SNe Ic, so the uncertainty comparisons are not valid. 

Although the velocity measurements from my mcmc code and the LMfit are reasonable, they are systematically higher than the velocity measurements in the paper. I think this is happening because we only consider Doppler broadening here. 

# Comments
My code is doing a terrible job right now. This problem is originally a downgraded version of the method described in Modjaz et al 2016 paper to calculate velocity of an absorption of SNe Ic-bl. The original method adopts a template-fitting approach in
which we found the best fit between a convolved and blueshifted SN Ic template and the SN Ic-bl spectrum under consideration, at similar phases, for the wavelength region of the feature under consideration. However, for the purpose of learning MCMC from the scratch and time constraint, I just downgraded the problem to fit a Gaussian model to the absorption feature, which is not very good to mimic the line blending in very high velocity ejecta. Additionally, it was challenging to find appropriate prior distribution and initial guesses for the parameters. Right now, Python library LMfit is doing a slightly better job than my code. 