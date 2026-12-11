<div align="center">

# ⚡ HyperTune ML Studio
**Interactive machine learning · Hyperparameter tuning · Streamlit**

**Portfolio owner & maintainer: [Shubham Tandale](https://github.com/tandaleshubham21)**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square&logo=streamlit&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat-square&logo=scikitlearn&logoColor=white)

[Application](app.py) · [Datasets](Dataset/) · [License](LICENSE)

</div>

## Project objective
Explore how model choice and hyperparameters affect classification and regression results through an interactive experimentation interface.

## What you can explore
- Built-in scikit-learn datasets and included CSV files.
- Classification and regression models with adjustable parameters.
- Model evaluation and visualizations.
- Preprocessing and dimensionality reduction.

| Model family | Algorithms |
| --- | --- |
| Linear | Linear and logistic regression |
| Distance-based | K-nearest neighbors |
| Margin-based | SVM and SVR |
| Tree-based | Decision trees and random forests |
| Probabilistic | Gaussian Naive Bayes |

## Run locally
Python 3.11 is specified in [runtime.txt](runtime.txt).

```bash
git clone https://github.com/tandaleshubham21/HyperTune-ML-Studio.git
cd HyperTune-ML-Studio
python -m pip install -r requirements.txt
streamlit run app.py
```

Open the local URL printed by Streamlit. The dependencies are version-pinned; a clean install and public deployment have not yet been verified.

## Repository guide

| Path | Contents |
| --- | --- |
| [app.py](app.py) | Application and model logic |
| [Dataset/](Dataset/) | Included CSV datasets |
| [Preprocessing/](Preprocessing/) | Preparation notebooks and supporting data |
| [requirements.txt](requirements.txt) | Pinned dependencies |
| [runtime.txt](runtime.txt) | Python runtime |
| [LICENSE](LICENSE) | MIT license |

## Evaluation & roadmap

The train/test split uses a fixed random seed (42), and the Fit Intercept control now correctly respects both True and False settings. The code changes have been committed but application runtime has not been independently tested.

The previous [Azure deployment](https://github.com/tandaleshubham21/HyperTune-ML-Studio/actions/runs/25912207674) failed during the build stage; historical logs are unavailable. A Streamlit Community Cloud deployment is a suitable alternative.
The application supports accuracy and regression error metrics. Performance depends on the data, preprocessing, split and parameters; the app is an experimentation tool, not a universal model benchmark.

Next: verify a clean install, add reproducible splits and cross-validation, include screenshots and publish a working demo.

---

**Maintained by Shubham Tandale** · [More analytics projects](https://github.com/tandaleshubham21) · [MIT License](LICENSE)
