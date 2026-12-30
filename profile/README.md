# astroai

Code, models, and runtime tooling for machine learning on astronomical data.

We work on learning directly from telescope observations, separating astrophysics from instrument and atmospheric effects across images, spectra, visibilities, and catalogues, and on the data I/O, uncertainty quantification, and distributed tooling on the [CANFAR Science Platform](https://www.canfar.net/) that make survey-scale research practical.

---

### core libraries

* **[torchsky](https://github.com/astroai/torchsky)** ([docs](https://astroai.github.io/torchsky/)): Sky coordinates, FITS-WCS, HEALPix, spherical harmonics, catalogue crossmatch, image coadds, spectral cubes, and observation operators in PyTorch.
* **[torchgaiaxp](https://github.com/astroai/torchgaiaxp)**: Calibrate Gaia DR3 and DR4 BP/RP spectra and generate synthetic photometry in PyTorch, with DR4 epoch modelling and simulation.
* **[torchregress](https://github.com/astroai/torchregress)** ([docs](https://astroai.github.io/torchregress/)): Predictive distributions, proper scoring rules, robust losses, and conformal prediction intervals for PyTorch regression.
* **[weightmask](https://github.com/astroai/weightmask)**: Generate per-pixel weights, quality masks, inverse-variance maps, and sky estimates from FITS and MEF images.
* **[xmatcher](https://github.com/astroai/xmatcher)**: Crossmatch local, remote, and HATS astronomical catalogues with epoch propagation and likelihood-ratio or Bayesian association, from a laptop to distributed full-sky Ray runs.

### fast scientific i/o

High-throughput readers from scientific and astronomical file formats straight into PyTorch, JAX, and NumPy tensors. `torchfits` is on PyPI; the [bolide](https://github.com/astroai/bolide)-based Rust readers and [torchhats](https://github.com/astroai/torchhats) are early-stage and not yet on PyPI.

* **[torchfits](https://github.com/astroai/torchfits)** ([docs](https://astroai.github.io/torchfits/)): Read and write FITS images and tables as PyTorch tensors or Arrow tables, with cutouts, `where=` filters, and dataset loaders.
* **[bolide](https://github.com/astroai/bolide)**: Shared Rust core for fast scientific file readers: zero-copy PyTorch, JAX, and NumPy arrays, codecs, range reads, and safe writes.
* **[torchhdf5](https://github.com/astroai/torchhdf5)**: HDF5 and netCDF-4 files as PyTorch, JAX, and NumPy arrays, written in Rust without `libhdf5`.
* **[torchvisibility](https://github.com/astroai/torchvisibility)**: Radio visibilities (Measurement Sets v2/v4, UVFITS, UVH5) as PyTorch, JAX, and NumPy arrays, without `casacore`.
* **[torchasdf](https://github.com/astroai/torchasdf)**: ASDF files, such as Roman Space Telescope images, as PyTorch, JAX, and NumPy arrays with partial cutout decoding.
* **[torchzarr](https://github.com/astroai/torchzarr)**: Zarr v2 and v3 arrays and groups as PyTorch, JAX, and NumPy arrays.
* **[torchhats](https://github.com/astroai/torchhats)**: HATS and Parquet sky catalogues as PyTorch tensor batches, including ragged light curves and spectra.
* **[torchpulsar](https://github.com/astroai/torchpulsar)**: Pulsar and fast radio burst recordings (SIGPROC filterbank and PSRFITS) as PyTorch, JAX, and NumPy arrays.

### canfar science platform and workbench

* **[canfar-lab](https://github.com/astroai/canfar-lab)**: In-session workbench CLI for CANFAR: project environments, save and resume, autoscaling Ray clusters, and agent setup.
* **[canfar-containers](https://github.com/astroai/canfar-containers)**: Lean CANFAR session images for astronomy, spectroscopy, interactive development, and distributed computing.

### validation harnesses

* **[torchfits-harness](https://github.com/astroai/torchfits-harness)**: Benchmarks, upstream parity against Astropy and fitsio, and CANFAR test matrices for `torchfits`.
* **[torchsky-harness](https://github.com/astroai/torchsky-harness)**: Scientific validation, upstream parity, benchmarks, and real-data comparisons for `torchsky`.
* **[torchregress-harness](https://github.com/astroai/torchregress-harness)**: External-software parity and benchmarking suite for `torchregress` on tabular and image datasets.
* **[io-harness](https://github.com/astroai/io-harness)**: Bit-level parity checks and speed benchmarks across FITS, HDF5, and visibility readers on real public archive files.

### foundation models

* **[masked-stellar-autoencoder](https://github.com/astroai/masked-stellar-autoencoder)**: Foundation model for Galactic archaeology: masked autoencoding of Gaia BP/RP spectra and photometry for stellar representation learning and parameter prediction.

### instrumentation

* **[dancecam](https://dancecam.info/)**: Wide-field atmospheric turbulence mitigation and image reconstruction from short-exposure video streams ([paper](https://arxiv.org/abs/2405.05250)).
* **[cfhtcast](https://astroai.github.io/cfhtcast/)**: Observing-condition analysis and forecasting for ground-based imaging.
* Adaptive optics work: [wavefront forecasting](https://arxiv.org/abs/2112.01437), [pyramid wavefront sensor nonlinearities](https://arxiv.org/abs/2305.09805), and [self-coherent camera imaging](https://ui.adsabs.harvard.edu/abs/2026SPIE14150E..1LH).

### previous work

* **[ssl-unions](https://github.com/astroai/ssl-unions)**: Self-supervised representation learning and similarity search for galaxies in the UNIONS survey.
* **[starnet](https://github.com/astroai/starnet)**: Deep learning to predict stellar parameters from spectra.
* **[starnet-notebooks](https://github.com/astroai/starnet-notebooks)**: Notebooks for exploring stellar spectra features with machine learning.
* **[cycle-starnet](https://github.com/astroai/Cycle_SN)**: Generative learning and domain transfer between stellar spectra.
* **[starnet-ssl](https://github.com/astroai/StarNet_SS)**: Self-supervised learning of stellar parameters and chemical abundances from spectra.
* **[starunlink](https://github.com/astroai/StarUnLink)**: Detect and remove satellite contamination in stellar spectra.

---
Visit [astroai.github.io](https://astroai.github.io/) for our research projects, team, and openings.
