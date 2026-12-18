
![TiMBA Dates Logo](https://github.com/TI-Forest-Sector-Modelling/TiMBA_Additional_Information/blob/main/images/timba_dates_assets/timba_dates_logo.png?raw=true)  

-----------------

# TiMBA Dates

A data repository where input and output data from [TiMBA](https://github.com/TI-Forest-Sector-Modelling/TiMBA) simulations are stored.

## Repository Structure

```text
datasets/
├── default/
│   ├── TiMBA_Input/
│   ├── TiMBA_Output/
│   └── data-info.yaml
│   └── CHANGELOG.md
│   └── README.md
├── project1/
│   ├── TiMBA_Input/
│   ├── TiMBA_Output/
│   └── data-info.yaml
│   └── CHANGELOG.md
│   └── ProjectREADME.md
└── project2/
│   ├── TiMBA_Input/
│   ├── TiMBA_Output/
│   └── data-info.yaml
│   └── CHANGELOG.md
│   └── ProjectREADME.md
```

## Versions

Datasets are versioned independently of the software package.

| Dataset | Input data | TiMBA version |
|---------|---------|---------------------|
| default | v1.0.0 | v1.4.2 |
| project1 | vx.x.x | vx.x.x |
| project2 | vx.x.x | vx.x.x |

Each dataset release represents an immutable snapshot of the corresponding input and output data.

## Usage

Download the required dataset release from [GitHub](https://github.com/TI-Forest-Sector-Modelling/TiMBA_Dates) or [Zenodo](ZENODO_URL).

Refer to the respective `data-info.yaml` for metadata and software compatibility.

## License

The datasets are released under the
Creative Commons Attribution 4.0 International (CC BY 4.0).

If you use these datasets, please cite the corresponding
Zenodo version [DOI] and provide appropriate attribution to the original authors.
