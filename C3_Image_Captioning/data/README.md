# Data for Task C3 (Flickr8k)

The dataset is not stored in this repository.

- Source: Kaggle, adityajn105/flickr8k (https://www.kaggle.com/datasets/adityajn105/flickr8k)
- Contents: Images/ (8,091 images) and captions.txt (40,455 captions, 5 per image)
- Original paper: Hodosh, Young and Hockenmaier, JAIR 47, 2013.

## How to download
1. Create a Kaggle API token (Kaggle > Settings > Create New Token) and upload kaggle.json next to the notebook (Colab: files panel).
2. Run the dataset cell of C3_notebook.ipynb. It downloads the data into data/flickr8k/.

Or by hand:
kaggle datasets download -d adityajn105/flickr8k --unzip -p data/flickr8k

The notebook also saves cached CNN features (features_*.pt). They are large and are not committed.
