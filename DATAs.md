# 🌌 Wiki – Data Sources and Types for Solar System and Exoplanet Research

## 📁 Data Types Used

### 1. **Spectral Data**
- **Format**: `.tbl`, `.csv`
- **Contents**: wavelength, flux (`FLUX`, `FLAM`, `FNU`), uncertainties, instrument provenance
- **Use in AI**: atmospheric analysis, biosignature detection, planet classification

### 2. **Physical and Orbital Parameters**
- **Exoplanets**: radius, mass, equilibrium temperature, eccentricity, orbital period…
- **Host Stars**: spectral type, effective temperature, mass, metallicity, surface gravity…
- **Solar System Planets**: radius, mass, density, gravity, average temperature, rotation period

### 3. **Magnitudes and Coordinates**
- Photometric magnitudes: visible, IR, WISE (V, K, J, Gaia, etc.)
- Celestial coordinates: RA, DEC and galactic position

---

## 🌐 Data Sources

### 📦 NASA Exoplanet Archive
- **Link**: https://exoplanetarchive.ipac.caltech.edu
- **Contents**: full exoplanet catalogs, parameter tables, associated spectroscopic data
- **Formats**: `.csv`, `.tbl`

### 🪐 Planetary Data System (PDS)
- **Main Site**: https://pds.nasa.gov
- **Atmospheres Node**: https://pds-atmospheres.nmsu.edu
- **Contents**: spectral and atmospheric data for planets, moons, and other solar system bodies

### 📘 Planetary Fact Sheet – NASA
- **Link**: https://nssdc.gsfc.nasa.gov/planetary/factsheet/
- **Contents**: summarized tables with standardized physical parameters of solar system planets

---

## 🧠 AI-Oriented Goals

The primary objective is to aggregate and structure this data to:
- Train AI models to detect potentially habitable conditions
- Compare exoplanetary atmospheres to known solar system profiles
- Simulate planetary systems and assess habitability

All data is stored in **MongoDB** for fast, indexed, and flexible access.

---

## 🧰 Data Processing and Integration

### Developed Scripts:
- 📥 Automatic file download via `.bat`
- 🧬 `.tbl` file parsing into MongoDB structure with `metadata + spectra[]`
- 🪐 Uncertainty normalization (`mean`, `min`, `max`)
- 📤 Insertion into MongoDB

Each dataset follows a standardized JSON structure for optimal ML/AI readiness.
