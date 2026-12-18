## 1. Create the Conda environment

Run these commands in **Anaconda Prompt**.

```bash
# create env
conda create -n fmri python=3.12 pip -y
conda activate fmri
python -m pip install "nilearn[plotting]" nibabel matplotlib numpy ipykernel
python -m ipykernel install --user --name fmri --display-name "Python (fmri)"
```

## 2. Run the notebook in the fmri environment

1. Place `homework_rongqi_lin.ipynb`, `anatomical.nii.gz` and `visual attention_uniformity-test_z_FDR_0.01.nii.gz` in the same folder.
2. Open the notebook in Jupyter Notebook, select the **Python (fmri)** kernel and click **Run All**.
3. When the **MRI File Selection** window opens, check both file paths. If needed, click either button to select the corresponding file manually.
4. Click **Confirm** to continue. The brain map and histogram will appear in the notebook.
