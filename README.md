# Credit card customer segmentation

Cluster cardholders by spending and account behaviour with K-means, then visualise the four segments using PCA.

[View notebook](customer-segmentation.ipynb) · [Open in Google Colab](https://colab.research.google.com/github/chaudhariganesh2004-creator/credit-card-customer-segmentation/blob/main/customer-segmentation.ipynb)

## Cardholder segments

This notebook uses [credit card behaviour data](https://www.kaggle.com/datasets/arjunbhasin2013/ccdata) for 8,950 accounts. K-means groups customers by balance, purchases, cash advances, credit limit, payments and tenure. The notebook assigns descriptive names using the observed cluster averages.

![Four customer clusters projected onto the first two principal components](assets/results.png)

The two plotted components capture **61.96%** of the variance in the saved run. K-means uses all six standardised features, so points that overlap here can still belong to different segments. The largest group in this run had low activity.

## Get started

Open the notebook in Colab with internet access and run the cells in order. For a local run, use a fresh Python environment.

```bash
git clone https://github.com/chaudhariganesh2004-creator/credit-card-customer-segmentation.git
cd credit-card-customer-segmentation
python -m pip install -r requirements.txt
python -m jupyterlab customer-segmentation.ipynb
```

---

MBA FinTech · GTU FT 08 · Educational exercise
