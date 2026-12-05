# Data for Task B3

Dataset: Women's E-Commerce Clothing Reviews (Kaggle), by nicapotato.
Link: https://www.kaggle.com/datasets/nicapotato/womens-ecommerce-clothing-reviews
File: `Womens Clothing E-Commerce Reviews.csv` (23,486 reviews, 10 columns + index).

The dataset is NOT stored in this repository. To run the notebook:

1. Log in to Kaggle (free account) and open the link above.
2. Click **Download** (top right) and unzip the file.
3. Put `Womens Clothing E-Commerce Reviews.csv` next to `B3_notebook.ipynb`
   (in Google Colab: left side folder icon -> Upload).

Alternative with the Kaggle API:

    kaggle datasets download -d nicapotato/womens-ecommerce-clothing-reviews --unzip -p data/

Note: the column `Recommended IND` is not used as an input (leakage, see the report).
Source note: the data is anonymised review data from a women's clothing e-commerce retailer.
