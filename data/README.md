# Galaxy Zoo dataset

The project uses labeled galaxy images from Galaxy Zoo – The Galaxy Challenge. Volunteers answered questions about each galaxy’s shape, and their votes are represented as 37 probabilities per image. [Official Kaggle dataset](https://www.kaggle.com/competitions/galaxy-zoo-the-galaxy-challenge/data)

## Files used

| Archive | Contents |
| --- | --- |
| `images_training_rev1.zip` | JPEG images of 61,578 galaxies |
| `training_solutions_rev1.zip` | A CSV with `GalaxyID` and 37 vote probabilities for each image |

The notebook matches the labels to the image filenames using `GalaxyID`. It uses random seed 42 to split the labeled images into **49,262 for training** and **12,316 for validation**.

## Attach the dataset on Kaggle

1. Import the [project notebook](../fine-tuning-final.ipynb) into Kaggle.
2. In the notebook’s input panel, add **Galaxy Zoo – The Galaxy Challenge** as a competition data source.
3. Check that both archives appear in the notebook inputs. The notebook reads them directly from the ZIP files.

Kaggle hosts the original archives and lists the dataset license as subject to the competition rules. [Download the dataset on Kaggle](https://www.kaggle.com/competitions/galaxy-zoo-the-galaxy-challenge/data) · [Competition rules](https://www.kaggle.com/competitions/galaxy-zoo-the-galaxy-challenge/rules)
