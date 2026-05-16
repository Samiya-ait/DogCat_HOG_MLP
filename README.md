\# 🐶🐱 Dog vs. Cat Classification with HOG + MLP



A Python-based image classification project that distinguishes between dogs and cats using \*\*Histogram of Oriented Gradients (HOG)\*\* for feature extraction and a \*\*Multi-Layer Perceptron (MLP)\*\* for classification.



\---



\# 📌 About the Project



This project was developed as part of the \*\*Image Processing Module\*\* in the field of \*\*Artificial Intelligence and Software Engineering\*\*.



The project implements a classical computer vision pipeline based on:



\- Image preprocessing

\- HOG feature extraction

\- MLP classification

\- Performance evaluation



\---



\# ✨ Key Features



✅ Image preprocessing (resize + grayscale conversion)  

✅ HOG descriptor extraction  

✅ MLP classifier using Scikit-learn  

✅ Accuracy and classification metrics  

✅ Confusion matrix visualization  



\---



\# 🛠 Technologies Used



| Tool / Library | Purpose |

|---|---|

| Python | Programming language |

| OpenCV | Image processing |

| Scikit-image | HOG feature extraction |

| Scikit-learn | MLP classifier \& metrics |

| Matplotlib | Visualization |

| Jupyter Notebook | Development environment |

| NumPy | Numerical operations |



\---



\# 📁 Project Structure



```text

dog-cat-classification/

│

├── dataset/

│   ├── train/

│   │   ├── cats/

│   │   └── dogs/

│   │

│   └── test/

│       ├── cats/

│       └── dogs/

│

├── DogCat\_HOG\_MLP.ipynb

├── dog\_cat\_classification\_report.pdf

├── README.md

└── .gitignore

```



\---



\# 📊 Results



The model achieved:



\- Accuracy: \*\*70.40%\*\*

\- HOG-based feature extraction

\- MLP classification with ReLU activation



\### Classification Report



| Class | Precision | Recall | F1-score |

|---|---|---|---|

| Cat | 0.67 | 0.80 | 0.73 |

| Dog | 0.75 | 0.61 | 0.67 |



\---



\# 🧠 Model Configuration



```python

mlp = MLPClassifier(

&#x20;   hidden\_layer\_sizes=(100,),

&#x20;   activation='relu',

&#x20;   solver='adam',

&#x20;   max\_iter=1000,

&#x20;   random\_state=42

)

```



\---



\# 📚 Dataset



Dataset used:



[kaggle.com/dogs-vs-cats-classification](https://www.kaggle.com/datasets/blourdhuraju/dogs-vs-cats-classification)



