# Interview Prep: Multimodal Emotion & Mental Health Detection

**Angle: Aditya — Text + Audio pipelines | Context: Job/campus placement interview**

---

## 1. Your 30-Second Pitch (memorize this shape, not the exact words)

> "I worked on a final-year team project that detects mental health states — anxiety, depression, and stress — from a clinical interview dataset (DAIC-WOZ style), using three modalities: text, audio, and video. My focus was the **text and audio pipelines**. For text, I built a cleaning + labeling pipeline and trained TF-IDF + Logistic Regression, tuned via grid search, hitting about **87.5% test accuracy**. For audio, I extracted MFCC, chroma, and mel-spectrogram features over sliding windows and trained a Random Forest, tuned via grid search, hitting about **94% test accuracy**. Teammates extended it with OpenFace-based video features and a Bi-LSTM, then combined all three via weighted fusion."

Say this, then stop and let them steer with follow-ups — don't front-load every detail.

---

## 2. What the Dataset Actually Is

The file structure (`client_id`, `_AUDIO.wav`, `_CLNF_AUs.txt`, `_CLNF_pose.txt`) is the signature of **DAIC-WOZ** (Distress Analysis Interview Corpus – Wizard of Oz), a well-known clinical interview corpus used in depression-detection research. Know this even though your resume doesn't name it — if asked "what dataset," say DAIC-WOZ confidently.

**Important nuance:** DAIC-WOZ's native labels are PHQ-8 depression severity scores, not a 3-class anxiety/depression/stress label. Your team's 3-class target didn't come from the dataset — it was engineered (see below). Know this cold; it's the single most likely "gotcha" question.

---

## 3. Text Pipeline — Full Walkthrough

**Flow:** load CSV → clean text → auto-label → EDA → balance classes → split → TF-IDF vectorize → GridSearchCV over Logistic Regression → evaluate → save model.

**Cleaning:** lowercase, strip URLs, strip non-alphabetic characters, remove stopwords (sklearn's `ENGLISH_STOP_WORDS`).

**Labeling (know this well — it's a heuristic, not ground truth):** Three keyword lists (depression/anxiety/stress words) are matched against each cleaned transcript; the class with the most keyword hits wins, defaulting to "stress" if there's no match at all.

_If asked "how did you get labels":_

> "The dataset didn't ship with a ready 3-class label, so we engineered one with a lexicon-based heuristic — counting occurrences of condition-associated words per transcript and taking the max. It's a practical approximation for a course-scope project, but I'm aware it has a real limitation: since the label is derived from the same text the model is trained on, there's a risk the classifier is partly re-learning the keyword list rather than a deeper signal, which can inflate accuracy. A stronger version would use the dataset's own PHQ-8 scores or human annotation."

Say this plainly if asked. It reads as self-aware and rigorous, not as a confession of failure.

**Class balancing:** random oversampling (`sklearn.utils.resample`, `replace=True`) of the minority classes up to the size of the majority class, then shuffled.

**Vectorization:** TF-IDF, `max_features=8000`, `ngram_range=(1,2)` (unigrams + bigrams), `min_df=2` (drop very rare terms), `max_df=0.9` (drop near-universal terms).

**Model:** Logistic Regression, tuned via `GridSearchCV` over `C ∈ {0.5,1,2,5}`, `solver='lbfgs'`, 5-fold CV, scored on **macro-F1** (not accuracy — macro-F1 weighs all 3 classes equally, which matters even after balancing).

**Result:** ~87.5% test accuracy, plus a full classification report and confusion matrix.

---

## 4. Audio Pipeline — Full Walkthrough

**Flow:** align by `client_id` → segment audio into windows → extract features → drop silence → EDA → encode labels → split → scale → GridSearchCV over Random Forest → evaluate.

**Segmentation:** 5-second windows with 2-second hop (overlapping), silence dropped if mean absolute amplitude < 0.01.

**Features per segment** (concatenated into one vector):

- MFCC (40 coefficients, mean across time)
- Delta-MFCC (captures temporal change)
- Std of MFCC (captures variability, not just average)
- Chroma (pitch-class energy, 12-dim)
- Mel-spectrogram (energy across mel-scaled frequency bins)

_Why these:_ MFCCs capture vocal-tract/timbral shape — the classic feature for speech emotion recognition. Delta adds dynamics. Chroma and mel add complementary tonal/energy information.

**Model:** Random Forest, tuned via `GridSearchCV` over `n_estimators ∈ {100,200}`, `max_depth ∈ {None,10,20}`, 5-fold CV, macro-F1.

**Result:** ~94% test accuracy.

**Known gap — be ready for this one too:** balanced class weights were computed (`compute_class_weight`) but never actually passed into the Random Forest's `class_weight` parameter — so imbalance was handled implicitly via the earlier label balancing, not directly at the audio-model level. If asked "how did you handle class imbalance in the audio model," the honest answer:

> "We computed balanced class weights to quantify the imbalance, and relied on the upstream oversampling from the labeling stage for the actual balance — in hindsight, explicitly passing `class_weight='balanced'` into the classifier would have been a cleaner, more direct fix."

---

## 5. The Leakage Question (higher-tier interviewers may probe this)

Two real methodological risks worth knowing rather than being blindsided by:

1. **Text:** oversampling (duplicating minority-class rows) happens **before** the train/test split. That means a duplicated copy of the same transcript can land in both train and test, inflating test accuracy slightly.
2. **Audio/video:** the train/test split happens at the **segment** level, not the **client/speaker** level — so segments from the same recording/person can appear in both train and test, which usually inflates accuracy because the model can partly learn speaker identity instead of pure emotion signal.

If asked "how confident are you in that 94%" or "how did you avoid leakage":

> "One thing I'd tighten in a v2 is grouping the split by client before any oversampling or windowing, so no segment from the same recording appears in both train and test. Right now the split is stratified by label but not strictly grouped by speaker, so the reported numbers are probably a bit optimistic relative to a fully speaker-independent evaluation."

This kind of answer — naming a real limitation unprompted, with a clear fix — tends to land very well with strong interviewers. Don't over-volunteer it, but don't panic or get defensive if it comes up.

---

## 6. Fundamentals to Have Crisp One-Liners For

- **TF-IDF:** weights a word by how often it appears in a document, discounted by how common it is across all documents — highlights distinctive words over generic ones.
- **Logistic Regression:** linear model producing class probabilities via a sigmoid/softmax; `C` controls inverse regularization strength (lower C = stronger regularization).
- **GridSearchCV:** exhaustively tries every hyperparameter combination with k-fold cross-validation and picks the best by a chosen metric.
- **Macro-F1 vs accuracy:** macro-F1 averages F1 per class equally, so it doesn't let a large class mask poor performance on a smaller one — more honest under any residual imbalance.
- **MFCC:** compact representation of the short-term power spectrum of audio, standard for speech/voice tasks.
- **Random Forest:** ensemble of decision trees trained on bootstrapped samples/feature subsets, averaged to reduce variance/overfitting.
- **Confusion matrix:** rows = actual class, columns = predicted class; diagonal = correct; off-diagonal shows exactly which classes get confused with which.

---

## 7. Likely Behavioral Questions

**"What was your specific contribution?"**

> "I owned the text and audio modeling pipelines end-to-end — preprocessing, labeling, feature engineering, and hyperparameter tuning for both. I also contributed to the EDA and the class-balancing approach that fed into the other modalities."

**"What was the hardest part?"** Good honest options: designing a defensible labeling scheme without ground-truth labels in the dataset, or tuning audio feature extraction (window size, silence thresholds) to get clean, non-noisy segments.

**"What would you improve if you had more time?"** Lead with the labeling method and the speaker-grouped split — these are the two most credible, specific answers and show real engineering judgment rather than a vague "more data" answer.

**"Do you know what your teammates built?"** (since it's a team resume line) Know the shape even if it's not your part: video used OpenFace facial Action Units over sliding 900-frame windows, modeled with a Bidirectional LSTM; the three modalities' probabilities were then combined with fixed weights (audio weighted highest, since it was the strongest individual modality) into a final fusion prediction.

---

## 8. Numbers Cheat Sheet

|Modality|Features|Model|Tuning|Test Accuracy|
|---|---|---|---|---|
|Text|TF-IDF (8000 feats, 1-2 grams)|Logistic Regression|GridSearch: C, solver|~87.5%|
|Audio|MFCC+delta+std+chroma+mel, 5s/2s windows|Random Forest|GridSearch: n_estimators, max_depth|~94.0%|
|Video (teammates)|OpenFace AUs + pose, 900-frame windows|Bi-LSTM|manual (25 epochs, Adam)|teammate-reported|
|Fusion (teammates)|weighted sum of 3 modality probabilities|—|fixed weights (audio 0.5 / text 0.3 / video 0.2)|teammate-reported|

Note: your resume's 87.5%/94.0% are your two numbers to own with full confidence — you can walk through exactly how each was produced. Don't overclaim on the video/fusion numbers since that wasn't your build; a simple "that was [teammate]'s piece, but here's roughly how it worked" is completely fine and honest.