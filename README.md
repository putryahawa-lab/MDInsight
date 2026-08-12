# MDInsight

**Automated Molecular Dynamics Post-processing for Reproducible Statistical Analysis and Reporting**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Python 3.8+](https://img.shields.io/badge/python-3.8+-blue.svg)](https://www.python.org/downloads/)

## Overview

MDInsight is an open-source Python package that automates routine molecular dynamics (MD) post-processing workflows. Rather than manually combining multiple analysis tools with custom scripts, MDInsight integrates data loading, production-phase filtering, statistical analysis, visualization, and structured result export into a single reproducible pipeline.

The software provides both command-line and Python interfaces, enabling flexible integration into interactive notebooks, automated pipelines, and batch processing workflows.

## Features

- **Automated Analysis Pipeline**: Processes MD simulation outputs automatically from start to finish
- **Six Standard Analyses**:
  - Root Mean Square Deviation (RMSD) - structural stability
  - Root Mean Square Fluctuation (RMSF) - per-residue flexibility
  - Radius of Gyration (RoG) - molecular compactness
  - Solvent Accessible Surface Area (SASA) - solvent exposure
  - Secondary Structure Evolution - structural element tracking
  - Hydrogen Bond Analysis - protein-ligand interactions

- **Publication-Ready Outputs**:
  - High-resolution PNG figures (300 dpi) with standardized layouts
  - Machine-readable CSV files for downstream analysis
  - Comprehensive statistical summaries

- **Dual Interfaces**:
  - Command-line interface (CLI) for batch processing and automation
  - Python API for integration into custom workflows and notebooks

- **Reproducible Workflows**: Standardized execution ensures identical results regardless of interface or execution context

## Installation

### From PyPI (Recommended)

```bash
pip install mdinsight
```

### From Source

```bash
git clone https://github.com/putryahawa-lab/mdinsight.git
cd mdinsight
pip install -e .
```

### Requirements

- Python 3.8 or higher
- numpy >= 1.19
- pandas >= 1.1
- scipy >= 1.5
- matplotlib >= 3.3

## Quick Start

### Command-Line Interface

```bash
# Basic analysis with default parameters
mdinsight --input ./simulation_data --output ./results

# Custom equilibration time (in nanoseconds)
mdinsight --input ./simulation_data --output ./results --equil-ns 5.0

# Skip certain analyses for faster processing
mdinsight --input ./simulation_data --output ./results --no-figures
```

### Python API

```python
from mdinsight import MDAnalyzer

# Initialize analyzer
analyzer = MDAnalyzer(
    input_dir='./simulation_data',
    output_dir='./results',
    equil_ns=9.3
)

# Run complete analysis
analyzer.run_analysis()

# Or run specific analyses
analyzer.load_data()
analyzer.generate_statistics()
analyzer.generate_figures()
```

## Input File Formats

MDInsight accepts analysis output from GROMACS (versions 2018–2023):

- **RMSD**: `01.rmsd-COM_*.dat`, `01.rmsd-PROT_*.dat`, `01.rmsd-LIG_*.dat`
- **RMSF**: `02.rmsf-PROT_*.dat`
- **Radius of Gyration**: `03.radgyr-*.dat`
- **SASA**: `13.sasa-*.dat` or `13.sasa-*.csv`
- **Secondary Structure**: `14.Jumlah_SS-*.dat`, `14.Persentase_SS-*.dat`
- **Hydrogen Bonds**: `04.hbond-fraction-*.dat`, `04.hbond-lifetime-*.dat`

File format: Whitespace-delimited .dat files with comment lines starting with '#', or comma-delimited .csv with headers.

## Output Files

For each analysis, MDInsight generates:

- **Statistical summaries** (CSV): Mean, standard deviation, median, min, max, SEM for each observable
- **Time-series data** (CSV): Frame-by-frame measurements for plotting and analysis
- **Publication figures** (PNG): Multi-panel layouts with consistent formatting
- **Summary report** (TXT): Analysis parameters and execution metadata
- **Organized directories**: Structured output for reproducibility and project management

## Supported Operating Systems

- Linux (Ubuntu 18.04+, CentOS 7+, Debian, Fedora)
- macOS (10.13+)
- Windows (10, 11 with Python installed)

## Documentation

- **User Manual**: See `docs/user_manual.md` for comprehensive usage guide
- **API Documentation**: See `docs/api_documentation.md` for detailed API reference
- **Example Workflows**: See `examples/` directory for sample analyses
- **Troubleshooting**: See `docs/troubleshooting.md` for common issues and solutions

## Performance

Typical execution statistics (GSTP1-GSH system, 100 ns trajectory):
- Execution time: ~3 minutes on standard desktop
- Memory usage: <2 GB RAM
- Output size: ~12 MB for complete analysis

## Limitations

- Designed for post-processing trajectory analysis outputs, not raw trajectory files
- Currently supports GROMACS output; AMBER/NAMD support planned for future releases
- Optimized for protein-ligand systems; may require customization for RNA or membrane proteins
- Six standard analyses supported; extensibility via Python API for custom analyses

## Testing

Run the test suite with pytest:

```bash
pytest -v --cov=mdinsight tests/
```

Tests cover:
- File I/O and validation
- Statistical calculations
- Figure generation
- End-to-end workflows
- Output consistency across Python versions

## Citation

If you use MDInsight in your research, please cite:

```bibtex
@software{hawa2024mdinsight,
  author = {Hawa, Putrya},
  title = {MDInsight: Automated Molecular Dynamics Post-processing for Reproducible Statistical Analysis and Reporting},
  year = {2024},
  version = {1.0.0},
  url = {https://github.com/putryahawa-lab/mdinsight},
  doi = {10.5281/zenodo.XXXXXXX}
}
```

Or in text format:

Hawa, P. (2026). MDInsight: Automated Molecular Dynamics Post-processing for Reproducible Statistical Analysis and Reporting. Version 1.0.0. https://doi.org/10.5281/zenodo.XXXXXXX

## License

MDInsight is released under the MIT License. See LICENSE file for details.

## Contributing

Contributions are welcome! Please:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/improvement`)
3. Make your changes and add tests
4. Commit with clear messages
5. Push to your fork
6. Submit a pull request

For major changes, please open an issue first to discuss proposed modifications.

## Support & Issues

- **Bug Reports**: Open an issue on [GitHub Issues](https://github.com/putryahawa-lab/mdinsight/issues)
- **Questions**: Create a discussion or email dr.putrya@gmail.com
- **Documentation**: See `/docs` directory and inline code documentation

## Acknowledgments

MDInsight was developed at the Faculty of Military Medicine, Indonesian Defense University. The package builds upon the Python scientific computing ecosystem, including NumPy, Pandas, SciPy, and Matplotlib.

## Related Publications

For the scientific foundations and methodology:
- Michaud-Agrawal et al. (2011). MDAnalysis: A toolkit for the analysis of molecular dynamics simulations. *Journal of Computational Chemistry*, 32(10), 2319–2327.
- McGibbon et al. (2015). MDTraj: A modern open library for the analysis of molecular dynamics trajectories. *Biophysical Journal*, 109(8), 1528–1532.
- Abraham et al. (2015). GROMACS: High performance molecular simulations through multi-level parallelism. *SoftwareX*, 1–2, 19–25.

## Author

**Putrya Hawa**  
Faculty of Military Medicine, Indonesian Defense University  
Email: dr.putrya@gmail.com

---

**Last Updated**: 2026  
**Version**: 1.0.0  
**Status**: Active Development & Maintenance
