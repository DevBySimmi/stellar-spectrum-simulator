# 🌟 Stellar Spectrum Simulator

A modern Python-based astrophysics simulation that generates stellar absorption spectra using **Voigt profiles** and incorporates **Doppler broadening** effects.

The project visualizes realistic stellar spectral lines with a professional astronomy-style interface.

---

## ✨ Features

- 🌟 Stellar absorption spectrum simulation
- 🌡️ Temperature-dependent Doppler broadening
- 📈 Voigt profile implementation
- 🎨 Modern dark-themed visualization
- 🌈 Visible spectrum background
- 📊 Spectral line annotations and information box
- 🔬 Realistic observational noise simulation
- 💻 Built entirely in Python

---

## 🧠 Physics Background

The simulation models stellar spectral lines using a **Voigt profile**, which combines:

- **Gaussian Broadening** → caused by thermal Doppler motion.
- **Lorentzian Broadening** → caused by natural and pressure broadening.

The Doppler width is given by:

\[
\sigma = \nu_0 \sqrt{\frac{k_B T}{m c^2}}
\]

where:

- \( \nu_0 \) = Central frequency
- \( k_B \) = Boltzmann constant
- \( T \) = Temperature
- \( m \) = Atomic mass
- \( c \) = Speed of light

---

## 🛠️ Installation

Install dependencies:

```bash
pip install numpy matplotlib scipy
```

---

## ▶️ Usage

Run the simulation:

```bash
python stellar_spectrum.py
```

---

## 📦 Dependencies

- NumPy
- Matplotlib
- SciPy

Install all dependencies:

```bash
pip install -r requirements.txt
```

---

## 📂 Project Structure

```text
stellar-spectrum-simulator/
│
├── stellar_spectrum.py
├── requirements.txt
├── README.md
├── LICENSE
└── images/
    └── spectrum.png
```

---

## 🔭 Future Improvements

- Multiple spectral lines
- Rotational broadening
- Interactive Plotly visualization
- Stellar classification (O, B, A, F, G, K, M)
- Time-evolving spectra animations
- Redshift and blueshift simulations

---

## 🤝 Contributing

Contributions are welcome! Feel free to fork the repository and submit pull requests.

---

## 📜 License

This project is licensed under the MIT License.
