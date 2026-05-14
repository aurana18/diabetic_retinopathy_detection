HOW TO RUN
================================================
1. Open DR_Classification.ipynb in Jupyter Notebook or VS Code
2. Run all cells sequentially
3. Output files will be generated in the output/ folder

================================================
KEY RESULTS SUMMARY
================================================
- Best Model: SVM (F1-score: 0.689, Accuracy: 69.9%)
- Top Features: ma1 (microaneurysms), exudate1, euclidean_distance
- Cross-validation (10-fold): SVM F1 = 0.683 (±0.040)
- PCA Impact: Reduced dimensions but slight performance drop

================================================
SOFTWARE REQUIREMENTS
================================================
- Python 3.x
- Required libraries:
  - pandas
  - numpy
  - matplotlib
  - seaborn
  - scikit-learn

Install with: pip install pandas numpy matplotlib seaborn scikit-learn