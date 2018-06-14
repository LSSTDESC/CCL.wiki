CCL has automated tests in place which compare CCL outputs to a set of benchmarks. These are documented in the CCL note. Here, we list the benchmarks used and the contacts responsible for producing them.

### Benchmarks from the Theory and Joint Probes (TJP) group Code Comparison
Benchmarks for the following quantities: 

a) Growth factor at z = 0,1,2,3,4,5.

b) Comoving radial distance [Mpc/h] at z = 0,1,2,3,4,5,

c) Comoving radial distance [Mpc/h] and growth factor at z=10, 20, 50, 100, 200, 500, 1000

d) Linear matter power spectrum (from BBKS) [(Mpc/h)^3] at z = 0,2; 1.e-3 h/Mpc <= k <= 10, 10 bins/decade

e) \sigma(M,z=0)

f) Projected galaxy clustering tomography power spectra, density term only (no magnification, RSD, etc.) with non-evolving linear bias b(z) = 1, 10 < l < 10000

g) Angular convergence tomography power spectra, leading order convergence term only (no magnification), 10 < l < 10000

h) Angular galaxy clustering tomography correlation function, 0.01 deg < theta < 5 deg, 5 bins/decade

i) Angular shear tomography correlation functions (\xi_+,\xi_-), 0.01 deg < theta < 5 deg, 5 bins/decade

All of these originated from a code-comparison project in which several members of TJP collaborated, comparing several codes. The private webpage that gives further details can be accessed by DESC members [here](https://confluence.slac.stanford.edu/display/LSSTDESC/TJP+Code+Comparison). For f)-i), both analytic and binned redshift distributions were used. The final files used specifically in the CCL checks were produced by David Alonso.

### Benchmarks for CMB lensing correlations

Produced by Sukhdeep Singh.

### Benchmarks for the BCM model 

Produced by David Alonso.

### Benchmarks for the Cosmic Emulator (no neutrinos)

The automated test for power spectrum emulation within CCL compares the smoothed simulated power spectra provided by the paper authors (Lawrence et al. ,2017) to the CCL output of the power spectrum via the emulator. This test corresponds to Figure 6 of the emulator paper, for a specific subset of the cosmologies: {1,3,5,6,8,10}. Other cosmologies are not allowed because CLASS fails when w(z) crosses -1 and we need the linear power spectrum from CLASS in general for sigma_8 computation.

### Benchmarks for distances and power spectra in cosmologies with neutrinos

These were produced by Danielle Leonard.

In addition, the Cosmic Emulator also produces power spectra for cosmologies with neutrinos. The CCL test compares the smoothed simulated power spectra provided by the paper authors to the CCL output of the power spectrum via the emulator. This test corresponds to Figure 5 of the emulator paper, for a specific subset  of the cosmologies: {38,39,40,42}.

### Benchmarks for the halo mass function

Produced by David Alonso.

### Benchmarks for the Eisenstein & Hu power spectrum

Produced by David Alonso with comparison against Jeremy Neveu's code.

### Benchmarks for the 3d correlation function

Produced by John Ellison and Zilong Du using code from Tom McClintock to do a precise numerical P(k) -> xi(r) transform.
Uses cosmology models 1-3 CCL non-linear Halofit P(k) with z=0,1,2,3,4,5 (see CCL Note). 

### Angpow & non-Limber benchmarks

The computation of angular power spectra beyond the Limber approximation has been benchmarked against CCL's own outputs at the high multipole limit. For sufficiently high multipoles, the two methods for computing angular power spectra are required to agree within a certain tolerance. 

The Angpow computation of angular power spectra is benchmarked on the CCL computation with high precision parameters. Externally, Angpow was produced and benchmarked against CLASS.