📌 What is PCA and What Does It Do?

Principal Component Analysis (PCA) is a dimensionality reduction technique that:

• projects features into a lower-dimensional space
• maximizes variance along principal components
• removes redundant & correlated features

It helped me understand:

• feature correlation structure
• variance contribution per component
• when dimensionality reduction improves generalization

PCA was especially useful for:

• high-dimensional datasets
• noise reduction
• visualization and exploratory analysis

✔ PCA Workflow Across Projects

• Standardized features before projection
• Computed principal components
• Analyzed explained variance ratios
• Selected optimal number of components
• Re-trained models on reduced feature space

This helped evaluate:

• performance before vs after PCA
• effect on runtime & model stability
• trade-offs between compression and accuracy

✔ Advantages Observed

Hyperparameter Tuning:

• improved model accuracy and F1-Score
• reduced overfitting
• enabled fairer model comparison

PCA:

• reduced dimensionality and noise
• improved efficiency on high-feature datasets
• highlighted feature redundancy patterns

✘ Limitations and Practical Considerations

Hyperparameter Tuning:

• increased training time
• computationally expensive for large models

PCA:

• reduces interpretability of transformed features
• not always beneficial when original features are meaningful

Both require careful judgment instead of blind application.
