# LW4_Improving-CNN-Performance

 .[Heres the Google Colab link for LW4 )](https://colab.research.google.com/drive/1XJRl4950JNzgBHP_KdNUrxRK1HaJAuGz#scrollTo=S4kCmwSrcd8m)


 GUIDE QUESTIONS (Student Explanation & Reflection)
 A. Model Evaluation Analysis

1. What were the weakest-performing classes based on the confusion matrix?
The weakest-performing classes were those with the highest number of misclassifications, meaning they were often confused with other classes. These classes showed low true positives and high false negatives in the confusion matrix.

2. How did Precision, Recall, and F1-score vary across classes?
Precision, Recall, and F1-score varied depending on how well each class was predicted. Some classes had high precision but low recall, indicating correct predictions but many missed instances, while others showed balanced scores, indicating consistent performance.

3. What does a low recall indicate in your model?
A low recall indicates that the model failed to identify many actual positive instances. This means the model has a high number of false negatives and is missing important data points.

4. How does AUC score reflect model performance compared to accuracy?
AUC provides a better measure of performance than accuracy because it evaluates the model’s ability to distinguish between classes across all thresholds, while accuracy only measures overall correctness and can be misleading in imbalanced datasets.

B. Model Improvement

5. How did data augmentation affect validation accuracy?
Data augmentation improved validation accuracy by increasing the diversity of the training data, helping the model generalize better and reduce overfitting.

6. Why is Batch Normalization important in CNNs?
Batch Normalization stabilizes and speeds up training by normalizing inputs to each layer, reducing internal covariate shift and allowing higher learning rates.

7. What role did Dropout play in improving your model?
Dropout helped prevent overfitting by randomly disabling neurons during training, forcing the model to learn more robust and generalized features.

8. How did Early Stopping prevent overfitting?
Early Stopping monitored validation performance and stopped training once the model stopped improving, preventing it from memorizing the training data.

C. Performance Comparison

9. What improvements were observed after modifying the model?
After modification, the model showed higher validation accuracy, improved F1-scores, and reduced loss, indicating better generalization.

10. Which enhancement contributed the most to performance improvement? Why?
Data augmentation contributed the most because it exposed the model to more varied data, significantly improving its ability to generalize to unseen samples.

11. Did the gap between training and validation accuracy decrease? Explain.
Yes, the gap decreased, indicating reduced overfitting. The model became more consistent in learning patterns that apply to both training and validation data.

D. Explainability (Grad-CAM Integration)

12. How did Grad-CAM help in understanding model predictions?
Grad-CAM provided visual heatmaps showing which parts of the image influenced the model’s decision, making the prediction process more interpretable.

13. Did the improved model focus on more relevant regions? Provide evidence.
Yes, the improved model focused on more relevant regions, as shown by clearer and more concentrated heatmaps on important features of the object, rather than background noise.

14. Why is explainability important in real-world AI applications?
Explainability is important because it builds trust, helps detect errors or bias, and ensures that decisions made by AI systems are transparent and accountable.
