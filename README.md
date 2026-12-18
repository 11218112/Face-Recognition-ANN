11218112俞思帆、11218109薛妤芸

# Face Recognition Using ANN

## Project Description

ANN (Artificial Neural Network) face recognition project using ORL Face Database.

## Environment

- Google Colab
- Python
- NumPy
- Matplotlib
- Scikit-learn
- Pillow
- Joblib

## Model

- Algorithm: ANN (Artificial Neural Network)
- Classifier: MLPClassifier
- Hidden Layer: 200 neurons
- Activation Function: Logistic
- Optimizer: Adam
- Batch Size: 32
- Maximum Iterations: 500

## Dataset

- Dataset: ORL Face Database
- Number of People: 40
- Total Images: 400
- Original Image Size: 92 × 112
- Processed Image Size: 46 × 56
- Image Format: PGM
- Training Data: 80%
- Testing Data: 20%

## Project Objective

本專案使用 Google Colab 作為雲端運算環境，透過 ORL Face Database 建立人臉辨識模型。利用 Python 進行人臉圖片讀取、灰階轉換、尺寸調整及資料正規化，並使用 Scikit-learn 中的 MLPClassifier 建立 ANN 人工神經網路模型，訓練模型辨識不同人物的臉部特徵。

透過訓練與測試資料的分割，評估模型的辨識準確率，並使用 Loss Curve、Classification Report 及 Confusion Matrix 觀察模型訓練過程與辨識結果。最後提供自行上傳人臉圖片的功能，讓模型進行人物預測，並將訓練完成的模型儲存至 Google Drive。

## Experimental Process and Results

### 1. Install Required Packages

安裝專案所需套件，包括 NumPy、Matplotlib、Scikit-learn、Pillow 及 Joblib，並匯入相關函式庫，作為後續資料處理、模型訓練及結果視覺化使用。

### 2. Mount Google Drive

使用 Google Colab 掛載 Google Drive，連接雲端硬碟，方便讀取 ORL Face Database 資料集及儲存訓練完成的模型。

### 3. Load and Preprocess Dataset

讀取 ORL Face Database 中的 40 個人物資料夾，每位人物包含 10 張人臉圖片，總共 400 張圖片。

將原始圖片轉換為灰階影像，並將圖片尺寸調整為 46 × 56，再透過 NumPy 將像素數值正規化至 0～1，以利後續模型訓練。

### 4. Split Training and Testing Data

將圖片資料轉換為一維陣列，並使用 train_test_split 將資料分為訓練集與測試集。

- Training Data: 80%
- Testing Data: 20%
- Random State: 42
- Stratify: 保持各人物資料比例

### 5. Build and Train ANN Model

使用 Scikit-learn 的 MLPClassifier 建立人工神經網路模型，設定隱藏層包含 200 個神經元，並使用 Logistic 激活函數及 Adam 最佳化演算法進行模型訓練。

設定最大訓練次數為 500 次，讓模型學習不同人物的臉部特徵。

### 6. Visualize Training Results

透過 Loss Curve 繪製模型訓練過程中的損失變化，觀察模型的學習情況。

並使用測試資料進行人物預測，計算模型準確率，透過 Classification Report 及 Confusion Matrix 評估模型的辨識表現。

### 7. Upload Image for Face Recognition

使用 Google Colab 的檔案上傳功能，上傳一張待辨識的人臉圖片。

系統會將圖片轉換為灰階、調整尺寸及正規化，再輸入訓練完成的 ANN 模型，預測最可能對應的人物類別，並顯示最高預測類別分數。

### 8. Save Trained Model

使用 Joblib 將訓練完成的 ANN 模型、圖片尺寸及人物類別資訊儲存至 Google Drive，方便日後讀取及使用模型。

## References

- ORL Face Database
- Scikit-learn: https://scikit-learn.org/
- Google Colab: https://colab.research.google.com/
- MLPClassifier Documentation: https://scikit-learn.org/stable/modules/generated/sklearn.neural_network.MLPClassifier.html
