# Project Structure Overview
The project structure tree is shown below. This structure is designed in a way to easily develop ML projects. Feedback / PRs are always welcome about the structure.

```
.
├── .github                           # Github actions CI pipeline
|
|── images
|   |── label-distributions           # .png image plots portraying label distribution with and without outliers
|   |── numeric-correlations          # .png image plots showing numeric correlations and observations
|   |── categorical-correlations      # .png image plots showing categorical features and their correlations
|
├── data                
│   ├── external                      # third party data
│   |── interim                       # transformed intermediate data, not ready for modelling
│   ├── processed                     # processed data, ready for modelling
│   ├── raw                           # immutable original data
│   ├── predictions                   # predictions data, calculated using the model
|
├── models              
|   ├── GradientBoostingRegressor     # store a serialized and well fitted GradientBoostingRegressor model
|   ├── RandomForestRegressor         # store a serialized and well fitted RandomForestRegressor model
|   ├── linear-regression             # RMSE > 7, model cannot be used❌
|
├── notebooks                         # Store prototype or exploration related .ipynb notebooks
|
├── reports                           # Store textual or visualisation content, i.e. pdf, latex, .doc, .txt 
|
├── src                               # folder containing project source code
|
└── tests                             # Unit tests
```
