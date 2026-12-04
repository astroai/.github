# astroai

Code, models, and runtime tooling for machine learning on astronomical data.

We work on practical challenges in survey science and astrophysics: reading astronomical data into tensors, differentiable sky modelling, pixel-level weight maps, uncertainty quantification, and reproducible workflows on the [CANFAR Science Platform](https://www.canfar.net/).

---

### Core libraries and data processing

* **[torchfits](https://github.com/astroai/torchfits)** ([docs](https://astroai.github.io/torchfits/)) — Read and write FITS images and tables as PyTorch tensors or Arrow tables, with cutouts and dataset loaders.
* **[torchsky](https://github.com/astroai/torchsky)** — Sky coordinates, WCS, HEALPix, catalogue matching, and mapmaking as PyTorch tensor operations.
* **[torchgaiaxp](https://github.com/astroai/torchgaiaxp)** — Calibrate Gaia DR3 and DR4 BP/RP spectra and generate synthetic photometry in PyTorch, with DR4 epoch modelling.
* **[torchregress](https://github.com/astroai/torchregress)** — Regression losses, metrics, and calibration tools for uncertainty, robustness, and conformal prediction in PyTorch.
* **[weightmask](https://github.com/astroai/weightmask)** — Generate pixel weights, quality masks, inverse-variance maps, and sky estimates from FITS images.
* **[xmatcher](https://github.com/astroai/xmatcher)** — Crossmatch local and remote astronomical catalogues, from a single machine to distributed full-sky surveys.

### CANFAR Science Platform and workbench

* **[canfar-lab](https://github.com/astroai/canfar-lab)** — Manage project environments, save and resume work, run Ray clusters, and set up agents inside CANFAR sessions.
* **[canfar-containers](https://github.com/astroai/canfar-containers)** — CANFAR session images for astronomy, spectroscopy, interactive development, and distributed computing.
* **[canfar-skills](https://github.com/astroai/canfar-skills)** — Agent skills for working with CANFAR sessions, storage, data, and platform tools.

### Survey models and representation learning

* **[ssl-unions](https://github.com/astroai/ssl-unions)** — Self-supervised representation learning and similarity search for galaxies in the UNIONS survey.
* **[starnet](https://github.com/astroai/starnet)** — Deep learning to predict stellar parameters from spectra.
* **[cycle-starnet](https://github.com/astroai/Cycle_SN)** — Generative learning and domain transfer between stellar spectra.
* **[starnet-ssl](https://github.com/astroai/StarNet_SS)** — Self-supervised learning of stellar parameters and chemical abundances from spectra.
* **[masked-stellar-autoencoder](https://github.com/astroai/masked-stellar-autoencoder)** — Masked autoencoding of Gaia spectra and photometry for stellar parameter prediction.
* **[starunlink](https://github.com/astroai/StarUnLink)** — Detect and remove satellite contamination in stellar spectra.
* **[dancecam](https://github.com/astroai/DanceCam.github.io)** — Project website for wide-field atmospheric correction and image reconstruction.

---
Visit [astroai.github.io](https://astroai.github.io/) for our research, team, and open projects.
