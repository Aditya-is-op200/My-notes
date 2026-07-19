```python
  

from google.colab import drive

drive.mount('/content/drive') 

import pandas as pd
df = pd.read_csv('/content/drive/MyDrive/text_dataset.csv')

  

print(df.head())

print(df.info())

  

#CLEANING

import re

from sklearn.feature_extraction.text import ENGLISH_STOP_WORDS

  

def clean_text(text):

    text = str(text).lower()

    text = re.sub(r'http\S+', '', text)

    text = re.sub(r'[^a-z\s]', '', text)

  

    words = text.split()

    words = [w for w in words if w not in ENGLISH_STOP_WORDS]

  

    return " ".join(words)

  

df['clean_text'] = df['raw_text'].apply(clean_text)

  

print(df['clean_text'].head())

  

#LABELING

  

depression_words = ['sad','hopeless','tired','worthless']

anxiety_words = ['nervous','panic','anxious','fear']

stress_words = ['pressure','overwhelmed','deadline']

  

def auto_label(text):

    words = text.split()

  

    dep = sum(w in depression_words for w in words)

    anx = sum(w in anxiety_words for w in words)

    str_ = sum(w in stress_words for w in words)

  

    scores = {'depression': dep, 'anxiety': anx, 'stress': str_}

  

    label = max(scores, key=scores.get)

  

    if scores[label] == 0:

        return 'stress'

  

    return label

  

df['label'] = df['clean_text'].apply(auto_label)

  

print(df[['clean_text','label']].head())

  
  

#ANALYSING

  

import seaborn as sns

import matplotlib.pyplot as plt

  

plt.figure(figsize=(6,4))

sns.countplot(x='label', data=df)

plt.title("Class Distribution BEFORE Balancing")

plt.show()

  

#PIE CHART

df['label'].value_counts().plot.pie(autopct='%1.1f%%', figsize=(5,5))

plt.title("Class Percentage")

plt.ylabel("")

plt.show()

  

df['text_length'] = df['clean_text'].apply(lambda x: len(x.split()))

  

sns.histplot(df['text_length'], bins=30)

plt.title("Text Length Distribution")

plt.show()

  

from collections import Counter

  

all_words = " ".join(df['clean_text']).split()

common_words = Counter(all_words).most_common(20)

  

words, counts = zip(*common_words)

  

plt.figure(figsize=(8,4))

plt.bar(words, counts)

plt.xticks(rotation=45)

plt.title("Top Words")

plt.show()

  

#BALANCING

from sklearn.utils import resample

  

df_dep = df[df['label']=='depression']

df_anx = df[df['label']=='anxiety']

df_str = df[df['label']=='stress']

  

max_size = max(len(df_dep), len(df_anx), len(df_str))

  

df_dep_up = resample(df_dep, replace=True, n_samples=max_size, random_state=42)

df_anx_up = resample(df_anx, replace=True, n_samples=max_size, random_state=42)

df_str_up = resample(df_str, replace=True, n_samples=max_size, random_state=42)

  

df_balanced = pd.concat([df_dep_up, df_anx_up, df_str_up])

df_balanced = df_balanced.sample(frac=1, random_state=42).reset_index(drop=True)

  

sns.countplot(x='label', data=df_balanced)

plt.title("Class Distribution AFTER Balancing")

plt.show()

  

#ALIGNMENT FOR FUSION

df_balanced = df_balanced.sort_values('client_id').reset_index(drop=True)

ids = df_balanced['client_id'].astype(str).tolist()

  

from sklearn.model_selection import train_test_split

  

X = df_balanced['clean_text']

y = df_balanced['label']

  

X_train, X_test, y_train, y_test = train_test_split(

    X, y,

    test_size=0.2,

    stratify=y,

    random_state=42

)

  

from sklearn.feature_extraction.text import TfidfVectorizer

  

tfidf = TfidfVectorizer(

    max_features=8000,

    ngram_range=(1,2),

    min_df=2,

    max_df=0.9

)

  

X_train_vec = tfidf.fit_transform(X_train)

X_test_vec = tfidf.transform(X_test)

  

#HYPERPARAMETER TUNNING

  

from sklearn.linear_model import LogisticRegression

from sklearn.model_selection import GridSearchCV

  

param_grid = {

    'C': [0.5, 1, 2, 5],

    'solver': ['lbfgs']

}

  

grid = GridSearchCV(

    LogisticRegression(max_iter=5000),

    param_grid,

    cv=5,

    scoring='f1_macro',

    n_jobs=-1

)

  

grid.fit(X_train_vec, y_train)

  

best_model = grid.best_estimator_

print("Best Params:", grid.best_params_)

  

text_model = grid.best_estimator_

  

# Training Accuracy

from sklearn.metrics import accuracy_score

y_train_pred = best_model.predict(X_train_vec)

train_acc = accuracy_score(y_train, y_train_pred)

  

#  Testing Accuracy

y_test_pred = best_model.predict(X_test_vec)

test_acc = accuracy_score(y_test, y_test_pred)

  

print("\n Training Accuracy:", train_acc*100)

print(" Testing Accuracy:", test_acc*100)

  

from sklearn.metrics import classification_report

print("\n Test Classification Report:")

print(classification_report(y_test, y_test_pred))

  

from sklearn.metrics import confusion_matrix

import seaborn as sns

import matplotlib.pyplot as plt

cm_text = confusion_matrix(y_test, y_test_pred)

  

print("Text Confusion Matrix:\n", cm_text)

class_names = ["anxiety", "depression", "stress"]

  

plt.figure(figsize=(6,5))

sns.heatmap(cm_text,

            annot=True,

            fmt='d',

            cmap='Blues',

            xticklabels=class_names,

            yticklabels=class_names)

  

plt.xlabel("Predicted")

plt.ylabel("Actual")

plt.title("Text Model Confusion Matrix")

plt.show()

  

import joblib

  

#  Save model

joblib.dump(best_model, '/content/drive/MyDrive/text_model.pkl')

  

#  Save TF-IDF vectorizer

joblib.dump(tfidf, '/content/drive/MyDrive/tfidf_vectorizer.pkl')

  

print("Model and Vectorizer saved successfully!")

  
  
  

#----------------AUDIO

  

import os

import numpy as np

import pandas as pd

import librosa

import matplotlib.pyplot as plt

import seaborn as sns

  

#ALIGNMENT

df = df.sort_values('client_id').reset_index(drop=True)

ids = df['client_id'].astype(str).tolist()

  

print("Total clients:", len(ids))

print("Sample IDs:", ids[:5])

  

#Feature extraction

def extract_features_segments(file_path):

    signal, sr = librosa.load(file_path, sr=22050)

  

    window_size = sr * 5      # 5 seconds

    step_size = sr * 2        # overlap

  

    features_list = []

  

    for start in range(0, len(signal) - window_size + 1, step_size):

        segment = signal[start:start + window_size]

  

        # 🔥 Remove silent segments

        if np.mean(np.abs(segment)) < 0.01:

            continue

  

        mfcc = librosa.feature.mfcc(y=segment, sr=sr, n_mfcc=40)

        mfcc_delta = librosa.feature.delta(mfcc)

        chroma = librosa.feature.chroma_stft(y=segment, sr=sr)

        mel = librosa.feature.melspectrogram(y=segment, sr=sr)

  

        features = np.hstack([

            np.mean(mfcc.T, axis=0),

            np.mean(mfcc_delta.T, axis=0),

            np.std(mfcc.T, axis=0),

            np.mean(chroma.T, axis=0),

            np.mean(mel.T, axis=0)

        ])

  

        features_list.append(features)

  

    return features_list

  

#Load all Audio

  

audio_path = "/content/drive/MyDrive/all_audio"

  

X_audio = []

y_audio = []

  

for cid in ids:

    file_path = f"{audio_path}/{cid}_AUDIO.wav"

  

    try:

        segments = extract_features_segments(file_path)

  

        label = df[df['client_id'] == int(cid)]['label'].values[0]

  

        for seg in segments:

            X_audio.append(seg)

            y_audio.append(label)

  

    except:

        print("Missing:", file_path)

  

X_audio = np.array(X_audio)

y_audio = np.array(y_audio)

  

print("Final Audio Shape:", X_audio.shape)

  

# Class Distribution

sns.countplot(x=y_audio)

plt.title("Audio Class Distribution")

plt.show()

  

# Feature Distribution

sns.histplot(X_audio.flatten(), bins=50)

plt.title("Feature Distribution")

plt.show()

  

#Correlation

corr = np.corrcoef(X_audio.T)

  

plt.figure(figsize=(6,5))

sns.heatmap(corr, cmap='coolwarm')

plt.title("Feature Correlation")

plt.show()

  

#Label Encoding

  

from sklearn.preprocessing import LabelEncoder

  

le = LabelEncoder()

y_audio_enc = le.fit_transform(y_audio)

  

print(dict(zip(le.classes_, le.transform(le.classes_))))

  

from sklearn.model_selection import train_test_split

  

X_train, X_test_audio, y_train, y_test = train_test_split(

    X_audio,

    y_audio_enc,

    test_size=0.2,

    stratify=y_audio_enc,

    random_state=42

)

  

from sklearn.preprocessing import StandardScaler

  

scaler = StandardScaler()

  

X_train = scaler.fit_transform(X_train)

X_test_audio = scaler.transform(X_test_audio)

  

from sklearn.ensemble import RandomForestClassifier

from sklearn.model_selection import GridSearchCV

  

param_grid = {

    'n_estimators': [100, 200],

    'max_depth': [None, 10, 20]

}

  

grid = GridSearchCV(

    RandomForestClassifier(),

    param_grid,

    cv=5,

    scoring='f1_macro',

    n_jobs=-1

)

  

grid.fit(X_train, y_train)

  

best_model = grid.best_estimator_

  

print("Best Params:", grid.best_params_)

  

audio_model = grid.best_estimator_

  

from sklearn.utils.class_weight import compute_class_weight

  

class_weights = compute_class_weight(

    class_weight='balanced',

    classes=np.unique(y_train),

    y=y_train

)

  

class_weights_dict = dict(enumerate(class_weights))

  

print("Class Weights:", class_weights_dict)

  

from sklearn.metrics import accuracy_score

  

# 🔹 Training predictions

y_train_pred = best_model.predict(X_train)

train_acc = accuracy_score(y_train, y_train_pred)

  

# 🔹 Testing predictions

y_test_pred = best_model.predict(X_test_audio)

test_acc = accuracy_score(y_test, y_test_pred)

  

print("\n Training Accuracy:", train_acc*100)

print(" Testing Accuracy:", test_acc*100)

  

from sklearn.metrics import classification_report, confusion_matrix

  

print("\n Classification Report:")

print(classification_report(y_test, y_test_pred))

  

import seaborn as sns

import matplotlib.pyplot as plt

  

cm = confusion_matrix(y_test, y_test_pred)

  

sns.heatmap(cm, annot=True, fmt='d')

plt.title("Confusion Matrix")

plt.xlabel("Predicted")

plt.ylabel("Actual")

plt.show()

  
  
  

#----------------------VIDEO

  
  
  

# Import required libraries

import os

import numpy as np

import pandas as pd

import matplotlib.pyplot as plt

import seaborn as sns

  

# Ensure alignment with text labels

df = df.sort_values('client_id').reset_index(drop=True)

  

# Convert IDs to match folder names like "300_P"

df['client_id'] = df['client_id'].astype(int)

  

print("Total clients:", len(df))

print(df[['client_id', 'label']].head())

  

#Inspect one client

  

video_root = "/content/drive/MyDrive/VIDEO CLEAN"

  

sample_folder = os.listdir(video_root)[0]

client_path = os.path.join(video_root, sample_folder)

  

print("Sample folder:", sample_folder)

print("Files inside:", os.listdir(client_path))

  

def load_and_clean_client(client_folder_path):

  

    au_path = None

    pose_path = None

  

    for file in os.listdir(client_folder_path):

        if file.endswith("_CLNF_AUs.txt"):

            au_path = os.path.join(client_folder_path, file)

        if file.endswith("_CLNF_pose.txt"):

            pose_path = os.path.join(client_folder_path, file)

  

    if au_path is None or pose_path is None:

        return None

  

    # Load AU

    au_df = pd.read_csv(au_path)

    au_cols = [col for col in au_df.columns if col.endswith("_r")]

    au_df = au_df[au_cols]

  

    # Load Pose

    pose_df = pd.read_csv(pose_path)

    pose_df = pose_df[[" Tx", " Ty", " Tz", " Rx", " Ry", " Rz"]]

  

    # Merge

    video_df = pd.concat([au_df, pose_df], axis=1)

  

    # Clean invalid values

    video_df.replace(['-1.#IND', '1.#IND', 'NaN', 'nan'], np.nan, inplace=True)

    video_df = video_df.apply(pd.to_numeric, errors='coerce')

    video_df.fillna(0, inplace=True)

  

    return video_df

  
  

#Load all Video data

all_data = {}

  

for folder in os.listdir(video_root):

    path = os.path.join(video_root, folder)

  

    if not os.path.isdir(path):

        continue

  

    df_vid = load_and_clean_client(path)

  

    if df_vid is not None:

        all_data[folder] = df_vid.values

  

print("Total valid clients:", len(all_data))

  

# Visulaization

lengths = [len(v) for v in all_data.values()]

  

plt.hist(lengths, bins=30)

plt.title("Frame Length Distribution")

plt.xlabel("Frames")

plt.ylabel("Count")

plt.show()

  

all_frames = np.vstack(list(all_data.values()))

  

print("Shape:", all_frames.shape)

  

sample_frames = all_frames[np.random.choice(all_frames.shape[0], 30000, replace=False)]

  

sns.histplot(sample_frames.flatten(), bins=50)

plt.title("Feature Distribution (Sampled)")

plt.show()

  

#Correlation Heatmap

  

corr = np.corrcoef(all_frames.T)

  

plt.figure(figsize=(6,5))

sns.heatmap(corr)

plt.title("Feature Correlation")

plt.show()

  

#Scaling and Normalizing

  

from sklearn.preprocessing import StandardScaler

  

scaler = StandardScaler()

scaler.fit(all_frames)

  

normalized_data = {}

  

for k, v in all_data.items():

    normalized_data[k] = scaler.transform(v)

  

#Segmentation

  

window_frames = 900

step_frames = 450

  

X_video = []

y_video = []

  

for folder, features in normalized_data.items():

  

    client_id = int(folder.split("_")[0])

  

    row = df[df['client_id'] == client_id]

    if len(row) == 0:

        continue

  

    label = row['label'].values[0]

  

    for start in range(0, len(features) - window_frames + 1, step_frames):

  

        segment = features[start:start + window_frames]

  

        segment = (segment - np.mean(segment)) / (np.std(segment) + 1e-6)

  

        X_video.append(segment)

        y_video.append(label)

  

X_video = np.array(X_video)

y_video = np.array(y_video)

  

print("Final shape:", X_video.shape)

  

#Label Encoding

  

from sklearn.preprocessing import LabelEncoder

  

le = LabelEncoder()

y_video_enc = le.fit_transform(y_video)

  

print(dict(zip(le.classes_, le.transform(le.classes_))))

  

from sklearn.model_selection import train_test_split

  

X_train, X_test, y_train, y_test = train_test_split(

    X_video, y_video_enc,

    test_size=0.2,

    stratify=y_video_enc,

    random_state=42

)

  

#Converting to Torch Tensor

  

import torch

  

X_train = torch.tensor(X_train, dtype=torch.float32)

X_test = torch.tensor(X_test, dtype=torch.float32)

  

y_train = torch.tensor(y_train, dtype=torch.long)

y_test = torch.tensor(y_test, dtype=torch.long)

  

from torch.utils.data import Dataset, DataLoader

  

class VideoDataset(Dataset):

    def __init__(self, X, y):

        self.X = X

        self.y = y

  

    def __len__(self):

        return len(self.X)

  

    def __getitem__(self, idx):

        return self.X[idx], self.y[idx]

  

train_loader = DataLoader(VideoDataset(X_train, y_train), batch_size=16, shuffle=True)

test_loader = DataLoader(VideoDataset(X_test, y_test), batch_size=16)

  

#BI-LSTM model

  

import torch.nn as nn

  

class VideoBiLSTM(nn.Module):

    def __init__(self, input_size=20, hidden_size=128):

        super().__init__()

  

        self.lstm = nn.LSTM(

            input_size=input_size,

            hidden_size=hidden_size,

            batch_first=True,

            bidirectional=True

        )

  

        self.fc = nn.Linear(hidden_size * 2, 3)

  

    def forward(self, x):

        out, _ = self.lstm(x)

        out = torch.mean(out, dim=1)

        out = self.fc(out)

        return out

  

device = torch.device("cuda" if torch.cuda.is_available() else "cpu")

  

model = VideoBiLSTM().to(device)

  

criterion = nn.CrossEntropyLoss()

optimizer = torch.optim.Adam(model.parameters(), lr=0.0005)

  

epochs = 25

  

for epoch in range(epochs):

  

    model.train()

    total_loss = 0

  

    for X_batch, y_batch in train_loader:

  

        X_batch = X_batch.to(device)

        y_batch = y_batch.to(device)

  

        optimizer.zero_grad()

  

        outputs = model(X_batch)

        loss = criterion(outputs, y_batch)

  

        loss.backward()

        optimizer.step()

  

        total_loss += loss.item()

  

    avg_loss = total_loss / len(train_loader)

  

    print(f"Epoch {epoch+1} | Avg Loss: {avg_loss:.4f}")

  

from sklearn.metrics import classification_report

  

model.eval()

  

all_preds = []

all_labels = []

  

with torch.no_grad():

    for X_batch, y_batch in test_loader:

  

        X_batch = X_batch.to(device)

  

        outputs = model(X_batch)

        _, preds = torch.max(outputs, 1)

  

        all_preds.extend(preds.cpu().numpy())

        all_labels.extend(y_batch.numpy())

  

print(classification_report(all_labels, all_preds, target_names=le.classes_))

  

from sklearn.metrics import confusion_matrix

import seaborn as sns

import matplotlib.pyplot as plt

cm_video = confusion_matrix(all_labels, all_preds)

  

print("Video Confusion Matrix:\n", cm_video)

class_names = ["anxiety", "depression", "stress"]

  

plt.figure(figsize=(6,5))

sns.heatmap(cm_video,

            annot=True,

            fmt='d',

            cmap='Blues',

            xticklabels=class_names,

            yticklabels=class_names)

  

plt.xlabel("Predicted")

plt.ylabel("Actual")

plt.title("Video Model Confusion Matrix")

plt.show()

  

torch.save(model.state_dict(), "/content/drive/MyDrive/video_model.pth")

  
  
  

#-----------------FUSION

  
  
  

print("Text features:", text_model.n_features_in_)

print("Audio features:", audio_model.n_features_in_)

  

text_probs = text_model.predict_proba(X_test_vec)

  

audio_probs = audio_model.predict_proba(X_test_audio)

  

model.eval()

  

video_probs = []

  

with torch.no_grad():

    for X_batch, _ in test_loader:

        X_batch = X_batch.to(device)

        outputs = model(X_batch)

  

        probs = torch.softmax(outputs, dim=1)

        video_probs.extend(probs.cpu().numpy())

  

video_probs = np.array(video_probs)

  

min_len = min(len(text_probs), len(audio_probs), len(video_probs))

  

text_probs = text_probs[:min_len]

audio_probs = audio_probs[:min_len]

video_probs = video_probs[:min_len]

  

y_test_fusion = y_test[:min_len]

  

for i in range(5):  # first 5 samples

    print(f"\nSample {i}")

    print("Text probs :", text_probs[i])

    print("Audio probs:", audio_probs[i])

    print("Video probs:", video_probs[i])

  

w_audio = 0.5

w_text  = 0.3

w_video = 0.2

  

for i in range(5):

    print(f"\nSample {i}")

  

    t = w_text * text_probs[i]

    a = w_audio * audio_probs[i]

    v = w_video * video_probs[i]

  

    print("Weighted Text :", t)

    print("Weighted Audio:", a)

    print("Weighted Video:", v)

  

    print("Final Sum     :", t + a + v)

  

final_probs = (

    w_text * text_probs +

    w_audio * audio_probs +

    w_video * video_probs

)

  

final_pred = np.argmax(final_probs, axis=1)

  

for i in range(5):

    print(f"\nSample {i}")

  

    print("Final Probabilities:", final_probs[i])

    print("Predicted Class   :", final_pred[i])

    print("Actual Class      :", y_test_fusion[i])

  

import pandas as pd

  

fusion_df = pd.DataFrame({

    "Text_Pred": np.argmax(text_probs, axis=1),

    "Audio_Pred": np.argmax(audio_probs, axis=1),

    "Video_Pred": np.argmax(video_probs, axis=1),

    "Final_Pred": final_pred,

    "Actual": y_test_fusion

})

  

print(fusion_df.head(10))

  

from sklearn.metrics import accuracy_score, classification_report

  

print(" Fusion Accuracy:", accuracy_score(y_test_fusion, final_pred))

print("\n Fusion Report:\n", classification_report(y_test_fusion, final_pred))

  

class_names = ["anxiety", "depression", "stress"]  # same order as your labels

  

plt.figure(figsize=(6,5))

sns.heatmap(cm,

            annot=True,

            fmt='d',

            cmap='Blues',

            xticklabels=class_names,

            yticklabels=class_names)

  

plt.xlabel("Predicted")

plt.ylabel("Actual")

plt.title("Fusion Confusion Matrix")

plt.show()
```