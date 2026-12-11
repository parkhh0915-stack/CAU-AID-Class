# KNN Iris Classifier

This project demonstrates a K-Nearest Neighbors (KNN) classifier for the Iris dataset. It allows users to select the number of neighbors (`k`), evaluate classification performance, and predict an Iris species from two flower measurements.

## Features

- KNN classification with a user-selected `k` value.
- Model training and evaluation using accuracy and balanced accuracy.
- Console-based Iris species prediction using sepal length and petal length.

## Requirements

- Python 3.10
- pandas
- scikit-learn

Install the required dependencies using the included `requirements.txt` file.

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/parkhh0915-stack/CAU-AID-Class.git
   ```
2. Move into the project folder:
   ```bash
   cd CAU-AID-Class
   ```
3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Make sure `iris.csv` is in the same folder as the Python scripts.

## Usage

Run the console-based classifier:

```bash
python lec13_base.py
```

1. Enter the number of neighbors (`k`) when prompted.
2. Review the model accuracy and balanced accuracy.
3. Enter `sepal.length` and `petal.length` as two comma-separated numbers to predict the Iris variety.

To run the Streamlit web application instead:

```bash
streamlit run lec13_streamlit.py
```

## Example

Example console interaction (output values may vary depending on the input):

```text
Enter the number of neighbors (k) for KNN: 3
Model Accuracy: 0.97
Balanced Accuracy: 0.97
Enter the sepal.length and petal.length for the iris in the format 'sepal_length,petal_length': 5.1,1.8
Predicted Label: Virginica
```

## Notes

- The dataset is read from the local `iris.csv` file.
- The classifier uses `sepal.length` and `petal.length` as features.
- Enter both measurements as numbers separated by a comma, for example `5.1,1.8`.
- Choose a positive integer `k` no larger than the number of training samples.

## License

This project is intended for educational use as part of the Artificial Intelligence Design course. See the [MIT License](https://opensource.org/license/mit) for the referenced license terms; the repository must include an appropriate `LICENSE` file to formally declare that license.

## Author

[박현호 (parkhh0915-stack)](https://github.com/parkhh0915-stack)
