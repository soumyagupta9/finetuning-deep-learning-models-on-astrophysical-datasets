# Finetuning Deep Learning Models on Astrophysical Datasets

This project uses pictures of galaxies to predict features such as whether a galaxy looks smooth or has a disk. It starts with a pretrained ResNet-50 and learns to predict 37 probabilities from the votes of Galaxy Zoo volunteers. [Dataset and setup](data/README.md)

The question was how much of the model we need to train to get good predictions. Full fine-tuning gave the lowest error. LoRA on the last two stages trained **91% fewer parameters** and finished **8% faster**, with **9.2% higher validation error**.

## How it works

```mermaid
flowchart TD
    A["Galaxy images and human votes"] --> B["Split into training and validation sets"]
    B --> C["Start from a pretrained ResNet-50"]
    C --> D["Measure error before training"]
    C --> E["Fine-tune all model weights"]
    C --> F["Train LoRA adapters and the prediction layer"]
    D --> G["Compare prediction error on the same validation images"]
    E --> G
    F --> G
    E --> H["Compare training and validation time"]
    F --> H
```

**Full fine-tuning** updates every model weight. **LoRA** adds small trainable layers called adapters. The pretrained weights stay frozen, and only the adapters and the final prediction layer are trained. I tested four ways of placing those adapters.

## Results

Each method trained for three passes through the same **49,262 training images** on a Kaggle Tesla T4. I measured error on the same **12,316 validation images** after every epoch. **RMSE** measures how far the predicted probabilities are from the human votes. Lower is better.

$$
\mathrm{RMSE} = \sqrt{\frac{1}{N}\sum_{i=1}^{N} (\hat{y}_i-y_i)^2}
$$

Here, $\hat{y}_i$ is the model’s predicted probability, $y_i$ is the human vote probability, and $N$ is the total number of predictions. Each validation image contributes 37 predictions.

| Method | LoRA convolutions | Trainable parameters | Best validation RMSE | Training + validation |
| --- | ---: | ---: | ---: | ---: |
| Before training | N/A | N/A | 0.43170 | N/A |
| Full fine-tuning | N/A | 23.58M | **0.09113** | 12m 51s |
| LoRA across the network | 53 | 2.62M | 0.09384 | 20m 54s |
| LoRA on the last three stages | 42 | 2.48M | 0.09596 | 15m 05s |
| LoRA on the last two stages | 29 | 2.14M | 0.09949 | 11m 50s |
| LoRA on the final stage | 10 | 1.12M | 0.11029 | **10m 57s** |

LoRA across the network came closest to full fine-tuning on RMSE and took longer. Limiting adapters to the final stage gave the fastest run. Adding one more stage improved RMSE from **0.11029** to **0.09949** and added about **53 seconds**.

## Run on Kaggle

1. Import [the notebook](fine-tuning-final.ipynb) into Kaggle.
2. Attach the [Galaxy Zoo competition dataset](https://www.kaggle.com/competitions/galaxy-zoo-the-galaxy-challenge/data). Enable a GPU and internet access in the notebook settings.
3. Set `EXPERIMENTS` to one or more of `full`, `lora_all`, `lora_last_3`, `lora_last_2`, and `lora_last_1`. For example, use `EXPERIMENTS = ("full", "lora_last_2")` to run the two methods highlighted above.
4. Run all cells. For a quick setup check, set `SMOKE_TEST = True`.

The numbers in [the results CSV](results/benchmark.csv) are from the completed three-epoch Kaggle runs. Full results are saved in Kaggle version 4 for full fine-tuning and the original LoRA, version 6 for final-stage LoRA, version 7 for two stages, and version 8 for three stages. [Kaggle notebook and version history](https://www.kaggle.com/code/soumyagupta9/fine-tuning-final)
