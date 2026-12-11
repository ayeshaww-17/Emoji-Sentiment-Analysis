# Sentiment Analysis of Emoji Fused Reviews Using Machine Learning and BERT.
I implemented three emoji-processing variants using five machine learning classifiers and BERT.
Three experimental variants:

Variant I: Emojis were removed during preprocessing without data augmentation.

Variant II: Emojis were converted into sentiment-related words using an existing emoji dictionary, followed by SMOTE.

Variant III: Emojis were converted using our customized EMOJIXT sentiment dictionary, followed by SMOTE.

Five machine learning classifiers (Logistic Regression, Naive Bayes, Random Forest, SVM, and BERT) were evaluated across all three variants.
# Comparative Analysis
The performance of our implemented models was compared with the results reported in the research paper Sentiment Analysis of Emoji Fused Reviews Using Machine Learning and BERT.The comparison showed the following findings:
## Comparative Analysis: Our Implementation vs. Reference Paper


| Model | Our Variant I | Our Variant II | Our Variant III | Paper Variant I | Paper Variant II | Paper Variant III | Diff. Variant I | Diff. Variant II | Diff. Variant III |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| BERT | 0.837 | 0.841 | 0.840 | 0.850 | 0.910 | 0.920 | -0.013 | -0.069 | -0.080 |
| Logistic Regression | 0.795 | 0.787 | 0.782 | 0.730 | 0.750 | 0.750 | +0.065 | +0.037 | +0.032 |
| Naive Bayes | 0.739 | 0.763 | 0.765 | 0.670 | 0.810 | 0.800 | +0.069 | -0.047 | -0.035 |
| Random Forest | 0.781 | 0.781 | 0.776 | 0.730 | 0.850 | 0.850 | +0.051 | -0.069 | -0.074 |
| SVM | 0.787 | 0.767 | 0.767 | 0.720 | 0.740 | 0.740 | +0.067 | +0.027 | +0.027 |

# ML FLOW:
<img width="938" height="388" alt="Bert" src="https://github.com/user-attachments/assets/53f6e172-1b01-4444-994a-fd1fdedd6b86" />
<img width="931" height="396" alt="ml models" src="https://github.com/user-attachments/assets/81d60539-e9c9-4e89-a066-9d7be2ae96b3" />


# Conclusion
This implementation successfully reproduced the three experimental variants and enabled a comparative evaluation against the original paper. Although some classifiers outperformed the reported results, others showed performance gaps, highlighting the importance of model selection and preprocessing techniques in emoji-based sentiment analysis.
