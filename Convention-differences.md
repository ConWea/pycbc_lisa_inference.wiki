# Conventions

Here I briefly outline the understanding between convention of Micheals code and the LDC.

## LDC:
* Mass1 - Solar mass
* Mass2 - Solar mass (Mass1 > Mass2)
* Spin1 - Mass Squared (Magnitude of spin1)
* Spin2 - Mass Squared (Magnitude of spin2)
* CoalescenceTime - Seconds
* Distance (luminosity) - Mpc (The manual actually claims Gpc, but I think this is an error)
* EclipticLatitude - Radian (SSB coords)
* EclipticLongitude - Radian (SSB coords)
* PolarAngleOfSpin1 - Radian
* PolarAngleOfSpin2 - Radian
* PhaseAtCoalescence - Radian
* InitialPolarAngleL - Radian
* InitialAzimuthalAngleL - Radian

The orbit of the LISA crafts are defined (in SSB) by: \
xn = acos α + ae(sin(α)cos(α)sin(βn) − (1 + sin2(α))cos(βn)) \
yn = asin(α) + ae(sin(α)cos(α)cos(βn) − (1 + cos2(α))sin(βn)) \
zn = −√3 ae cos(α − βn) 

where 

βn = (n − 1)2π/3 + λ \
α(t) = 2πt/(1 year) + κ 

and κ = 0, λ = 0 define the initial conditions. n defines one of the three craft. The parameter `a` is equal to
1 AU (Astronomical Unit). The orbital eccentricity is computed based on the
armlength: e = L/(2a√3).

## BBHX:
* m1 - Mass1 (Solar mass)
* m2 - Mass2 (Solar mass, Mass1 > Mass2)
* a1 - Spin1*cos(PolarAngleOfSpin1) (Dimensionaless spin of m1)
* a2 - Spin2*cos(PolarAngleOfSpin2) (Dimensionaless spin of m2)
* distance - meters
* inc (inclination) - arccos(-cos(InitialPolarAngleL)sin(EclipticLatitude) - cos(EclipticLatitude)sin(InitialPolarAngleL)cos(EclipticLongitude - InitialAzimuthalAngleL))

* psi (polarization) - arctan2(-sin(EclipticLatitude)sin(InitialPolarAngleL)cos(EclipticLongitude - InitialAzimuthalAngleL) + cos(InitialPolarAngleL)cos(EclipticLatitude), sin(InitialPolarAngleL)sin(EclipticLongitude - InitialAzimuthalAngleL))

* tc - CoalescenceTime (Seconds)
* lam - EclipticLongitude (Radians SSB coords)
* beta - EclipticLatitude (Radians SSB coords)
* t_ref - CoalescenceTime (Seconds)
* f_ref - Still testing how this works
* phi_ref - PhaseAtCoalescence (Radians)