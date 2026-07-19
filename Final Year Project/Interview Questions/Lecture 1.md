
**Text model:** Random oversampling with replacement, via `sklearn.utils.resample`. Each class (`depression`, `anxiety`, `stress`) is resampled up to the size of the largest class (`max_size`), then concatenated and shuffled.

```python
df_dep_up = resample(df_dep, replace=True, n_samples=max_size, random_state=42)
```

**Audio model:** No resampling — instead, `compute_class_weight(class_weight='balanced', ...)` is used to compute class weights. But notice: this `class_weights_dict` is printed and never actually passed into `RandomForestClassifier(...)`. So as the code stands, it's computed but not applied.

**Video model:** No balancing at all in the code — no resample, no class_weight, no SMOTE.

So to correct the resume claims: Kishan's line about "handled class imbalance via SMOTE and class-weight balancing" doesn't match the code — there's no SMOTE anywhere in the script. It's plain **random oversampling (resample)** for text, and an unused/uncalled class-weight computation for audio.
# Interview answer for why not SMOTE : 
We used random oversampling instead of SMOTE because our text data was represented using TF-IDF vectors. Random oversampling simply duplicates existing minority-class samples, preserving meaningful text representations. SMOTE creates synthetic samples by interpolating between feature vectors, which works well for continuous numerical data but can produce unrealistic sparse TF-IDF vectors that don't correspond to actual text documents. Therefore, random oversampling was the safer and more appropriate choice for our NLP pipeline.