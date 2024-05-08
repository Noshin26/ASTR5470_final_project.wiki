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


where $\lambda$ = wavelengths at which the absorption is measured