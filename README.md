# IS 455 · Winter 2027

Course worksheets and datasets for IS 455 at Brigham Young University. Links to each week's worksheets are posted on Canvas.

## Open a worksheet

Click the **Open in Colab** badge at the top of any worksheet, then choose **File → Save a copy in Drive** so your work is saved to your own Google Drive. Changes you make without saving a copy are lost when you close the tab.

## Datasets

Both datasets are synthetic and were created for this course. Neither contains real customers.

| File | Business | Rows | Data dictionary |
| --- | --- | --- | --- |
| `data/canyon_fitness_members.csv` | Canyon Fitness, a fictional chain of Utah gyms used in every A worksheet | 2,000 | [canyon_fitness_data_dictionary.md](data/canyon_fitness_data_dictionary.md) |
| `data/peakview_subscribers.csv` | Peakview Streaming, a fictional video-streaming service used in every B worksheet | 2,400 | [peakview_data_dictionary.md](data/peakview_data_dictionary.md) |
| `data/canyon_fitness_members_2027-01-01.csv` and `data/canyon_fitness_members_outcomes_2027-02-01.csv` | Canyon Fitness members on January 1, 2027, and their January outcomes, for Module 10 | 2,226 | [canyon_fitness_data_dictionary.md](data/canyon_fitness_data_dictionary.md) |
| `data/peakview_subscribers_2027-01-01.csv` and `data/peakview_subscribers_outcomes_2027-02-01.csv` | Peakview subscribers on January 1, 2027, and their January outcomes, for Module 10 | 2,576 | [peakview_data_dictionary.md](data/peakview_data_dictionary.md) |

To load a dataset in Python, read its raw link with pandas.

```python
import pandas as pd
members = pd.read_csv("https://raw.githubusercontent.com/skous2/is455-w2027/main/data/canyon_fitness_members.csv")
```

## Worksheets

| Module | Worksheet A (optional prep, Canyon Fitness) | Worksheet B (required, Peakview Streaming) |
| --- | --- | --- |
| 1 · Jupyter and Python | [1A](module_01/Worksheet_1A_Jupyter_and_Python.ipynb) | [1B](module_01/Worksheet_1B_Jupyter_and_Python.ipynb) |
| 2 · pandas | [2A](module_02/Worksheet_2A_pandas.ipynb) | [2B](module_02/Worksheet_2B_pandas.ipynb) |
| 3 · Business understanding | [3A](module_03/Worksheet_3A_Business_Understanding.ipynb) | [3B](module_03/Worksheet_3B_Business_Understanding.ipynb) |
| 4 · Getting and cleaning data | [4A](module_04/Worksheet_4A_Getting_and_Cleaning_Data.ipynb) | [4B](module_04/Worksheet_4B_Getting_and_Cleaning_Data.ipynb) |
| 5 · Exploratory data analysis | [5A](module_05/Worksheet_5A_EDA.ipynb) | [5B](module_05/Worksheet_5B_EDA.ipynb) |
| 6 · Data preparation | [6A](module_06/Worksheet_6A_Data_Preparation.ipynb) | [6B](module_06/Worksheet_6B_Data_Preparation.ipynb) |
| 7 · Regression | [7A](module_07/Worksheet_7A_Regression.ipynb) | [7B](module_07/Worksheet_7B_Regression.ipynb) |
| 8 · Trees, ensembles and explaining models | [8A](module_08/Worksheet_8A_Trees_and_Ensembles.ipynb) | [8B](module_08/Worksheet_8B_Trees_and_Ensembles.ipynb) |
| 9 · Evaluation | [9A](module_09/Worksheet_9A_Evaluation.ipynb) | [9B](module_09/Worksheet_9B_Evaluation.ipynb) |
| 10 · Deployment and monitoring | [10A](module_10/Worksheet_10A_Deployment_and_Monitoring.ipynb) | [10B](module_10/Worksheet_10B_Deployment_and_Monitoring.ipynb) |
