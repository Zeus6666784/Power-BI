# Business Intelligence Practicals

![Excel](https://img.shields.io/badge/Excel-397251?style=flat-square) ![scikit-learn](https://img.shields.io/badge/scikit--learn-305B86?style=flat-square)

Business intelligence coursework with written practicals, an Excel workbook, and an executable K-means clustering example.

| Resource | Use |
| --- | --- |
| `BI Practical` PDFs | Read the exercises and worked material |
| [Excel workbook](P1A%262A.xlsx) | Inspect the accompanying spreadsheet |
| [Clustering script](clus.py) | Plot Iris observations by sepal length and width |

## Generate the plot

```sh
python -m pip install scikit-learn matplotlib
python clus.py
```

The script loads Iris from scikit-learn, fits three clusters using all four measurements, and colors the two-dimensional scatter plot by cluster assignment. The BI material is distributed as PDF and Excel files.
