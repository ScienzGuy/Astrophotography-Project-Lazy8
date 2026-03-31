# Analemma: Chronophotography & Solar Dynamics (Project Lazy-8)

Project Lazy-8 is a year-long computational photography initiative designed to capture the solar analemma—the figure-eight curve representing the Sun's changing position in the sky—from a fixed terrestrial coordinate in Wilmington, Delaware. 

This project bridges the gap between observational astronomy, precision hardware engineering, and digital image synthesis.

## Project Mission

The primary objective is to document the "Equation of Time" and the Earth's axial tilt by capturing the Sun at the exact same mean solar time over the course of 365 days. The project commenced on the Summer Solstice of 2026 and is scheduled for completion in June 2027.

## Technical Specifications

To achieve the sub-millimeter positional consistency required for a successful analemma, the following hardware and software stack is utilized:

* **Optics:** OM SYSTEM Olympus Tough TG-7 equipped with a conversion lens adapter.
* **Mounting Solution:** Custom-engineered, vibration-dampened fixed mount, environmentally hardened for multi-season exposure.
* **Precision Timing:** Synchronized via NTP (Network Time Protocol) to ensure shutter triggers occur at the precise mean solar second.
* **Environmental Monitoring:** Integrated with the **Theia** observability framework to track ambient temperature, humidity, and atmospheric pressure during capture events.

## Methodology

1.  **Solar Calculation:** Leveraging solar position algorithms to determine the optimal daily capture window relative to the local meridian.
2.  **Fixed-Point Acquisition:** Utilizing a "Set and Forget" hardware configuration to maintain a consistent Field of View (FOV) across extreme temperature fluctuations.
3.  **Image Processing:** Post-capture alignment and stacking using specialized astrophotography software to composite the final 365-point curve.

## Scientific Context

The resulting "Lazy-8" curve serves as a visual representation of two key astronomical phenomena:
* **Obliquity of the Ecliptic:** The 23.5° tilt of the Earth's axis.
* **Orbital Eccentricity:** The elliptical nature of Earth's orbit around the Sun, which causes the Sun to appear "fast" or "slow" relative to a clock.

## Ecosystem Integration

While primarily a photographic endeavor, the project utilizes the broader "ScienzGuy" laboratory infrastructure:
* **Theia:** Logs environmental data during each capture.
* **Jupiter Cluster:** Provides the computational overhead for high-resolution image stacking and archival.

---
*Status: In Progress (Commencing Summer Solstice 2026)*
