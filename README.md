# geoai-xco2-canada
Transformer-based GeoAI framework for reconstructing high-resolution atmospheric CO₂ (XCO₂) over Canadian poultry regions using OCO-2 data, wavelet analysis, and multimodal geospatial integration.

### Key Features

- **Multi-Source Data Integration**: Combines OCO-2/3 satellite observations with 31 auxiliary features from Google Earth Engine
- **Wavelet Transform**: Continuous Wavelet Transform (CWT) for spectral-temporal feature extraction
- **Vision Transformer Architecture**: Leverages self-attention mechanisms for spatial pattern learning
- **Google Earth Engine**: Automated extraction of ERA5-Land, MODIS, SRTM, ESA WorldCover, and AAFC data
- **High Performance**: Achieves R² > 0.95, RMSE < 0.5 ppm

```
├── README.md                 - Main documentation
├── LICENSE                   - MIT License
├── training_config.json      - Model hyperparameters & configuration
├── GEE_extractor.py          - Google Earth Engine data extraction
├── GEE_setup.md              - GEE setup instructions
├── data_source.md            - Detailed data documentation
├── methodology.md            - Technical methodology
├── preprocessor.py           - Data preprocessing utilities
├── wavelet_transform.py      - Wavelet spectrogram generation
├── st_viwt_model.py          - Complete model architecture
├── train.py                  - Training script
└── evaluate.py               - Evaluation script
```

## Citation

If you use this code or methodology in your research, please cite:

```bibtex
@article{stviwt2024,
  title={AI-Driven Carbon Monitoring: Transformer-Based Reconstruction of Atmospheric CO₂ in Canadian Poultry Regions},
  author={Prajesh,PJ and Ragunath,Kaliaperumal and Gordon,Miriam and Rathgeber,Bruce and Neethirajan,Suresh},
  journal={International Journal of Applied Earth Observation and Geoinformation},
  year={202},
  volume={149},
  doi={https://doi.org/10.1016/j.jag.2026.105248}
}
```

## Contributing

Contributions are welcome! Please feel free to submit a Pull Request. For major changes, please open an issue first to discuss what you would like to change.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

For questions or collaborations, please contact:
- **Email**: mooanalytica@gmail.com

---

**Note**: This implementation is for research purposes. For production deployment, additional validation and optimization may be required.
