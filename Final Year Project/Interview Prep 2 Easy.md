# Plain-English Glossary — No Prior ML Knowledge Needed

Read this before the interview prep doc. Same order the terms show up in the pipeline.

---

## The Big Picture First

You're teaching a computer to guess a category (anxiety / depression / stress) from raw input (text or audio), by showing it lots of labeled examples. "Training a model" just means: feed it examples with the right answers, let it adjust its internal numbers until it gets good at guessing, then check it on examples it's never seen.

---

## Text Pipeline Terms

**Stopwords** : Common filler words like "the," "is," "and," "a." They carry almost no meaning about the topic, so they're removed before analysis — like skimming a sentence and mentally ignoring the glue words.

**TF-IDF (Term Frequency – Inverse Document Frequency)** A way to turn words into numbers that reflect how _distinctive_ they are.

- If a word appears in _every_ transcript ("the," "feel," "day"), it tells you nothing special — low score.
- If a word appears a lot in _this specific_ transcript but rarely elsewhere ("hopeless," "panic"), it's a strong signal — high score. Think of it like figuring out which words in a review are actually informative vs. just filler, by comparing "how often here" against "how often everywhere."

**n-grams (unigrams/bigrams)** Unigram = single word ("tired"). Bigram = two words in a row ("very tired"). Using both lets the model catch short phrases, not just isolated words.

**Logistic Regression** A model that draws a line (or boundary) to separate categories, and outputs a _probability_ rather than a flat yes/no. Simple, fast, and surprisingly strong on text data. Despite the name "regression," it's used for classification (picking a category), not predicting a number.

**Class balancing / oversampling** If you have way more "stress" examples than "anxiety" examples, the model gets lazy and just guesses "stress" a lot, because that's right most of the time. Oversampling duplicates the smaller categories until all three are equal-sized, so the model can't take that shortcut. Like copying the smaller pile of flashcards so every topic gets equal study time.

**Train/test split** You don't test the model on the same examples it studied — that's like grading a student on the exact quiz they memorized answers to. Instead, you hold back a chunk (here, 20%) that the model never sees during training, and only use that at the end to check real performance.

**Cross-validation (the "5-fold" in GridSearchCV)** Instead of one single train/test split, you slice the training data into 5 chunks. Train on 4, test on the 1 left out — then rotate which chunk is held out, 5 times total. You get 5 performance scores instead of 1, which is a much more trustworthy estimate (less luck-of-the-draw).

**GridSearchCV** The model has "dials" you can turn (settings called hyperparameters). 
GridSearchCV just tries every combination of dial settings you specify, cross-validates each one, and tells you which combination scored best. Like a chef trying every oven-temperature/bake-time combo and keeping the one that makes the best cake.

**C (regularization strength, in Logistic Regression)** One of those dials. Low C = model plays it safe, keeps things simple, less likely to overreact to quirks in the training data. High C = model fits the training data more tightly, which can help — or can mean it's memorizing noise instead of learning a real pattern (overfitting).
###### MY UNDERSTANDING ON THE ABOVE 3 TOPICS :
**Mental note: cross-validation + GridSearchCV**

- **Problem**: one train/test split can get lucky/unlucky — bad way to judge a model.
- **5-fold CV**: split training data into 5 chunks. Run 5 rounds, each time holding out a different chunk as "test" and training on the other 4. Average the 5 scores → a trustworthy performance estimate.
- **GridSearchCV**: hyperparameters are "dials" you set before training (e.g. `C` in Logistic Regression). It tries every dial combo you give it, and for _each_ combo runs the full 5-fold CV, averaging the scores.
- **`C` specifically**: controls regularization strength — low `C` = simpler/safer model, high `C` = fits training data more tightly (risk of overfitting). No universal right answer, hence searching a range.
- **The payoff**: whichever combo has the best average CV score wins. `grid.best_estimator_` then **retrains one final model with that winning setting on your full training set** — that's the model you actually test on held-out data (`X_test_vec`) and save (`text_model.pkl`).

**Accuracy vs. Macro-F1** Accuracy = percent of correct guesses overall. Problem: if 90% of examples are one class, a model that _always_ guesses that class gets 90% accuracy while being useless. Macro-F1 scores each class separately then averages them equally, so doing badly on a smaller class actually hurts the score. It's the fairer report card when classes aren't identical in size.

**Confusion matrix** A table: real answer on one side, model's guess on the other. The diagonal = correct guesses. Everything off the diagonal shows you exactly _which_ categories the model mixes up (e.g., "anxiety keeps getting called stress"). More useful than a single accuracy number because it shows the _pattern_ of mistakes.

---

## Audio Pipeline Terms

**Segment / window / hop** You don't process a whole audio recording at once — you chop it into short chunks (here, 5-second "windows"), sliding forward by a smaller step each time (here, 2 seconds — the "hop"), so windows overlap slightly. Like reading a book through a 5-page sliding viewport that moves forward 2 pages at a time.

**MFCC (Mel-Frequency Cepstral Coefficients)** The classic "fingerprint" feature for voice/speech. It captures the _shape_ of someone's voice — the timbre, the vocal-tract characteristics — rather than the exact pitch or words. Two people saying the same word will have different MFCCs because their vocal tracts are shaped differently.

**Delta (as in "delta-MFCC")** The _rate of change_ of the MFCCs over time — not just "what does the voice sound like" but "how is it changing moment to moment." Adds a sense of motion/dynamics on top of the static snapshot.

**Chroma** Measures how much energy falls into each of the 12 musical pitch classes (like C, C#, D... regardless of octave). More about tonal/musical content than raw timbre.

**Mel-spectrogram** A picture of sound energy across frequency bands, but spaced out the way human ears actually perceive pitch (we're more sensitive to differences in low frequencies than high ones). It's like a spectrogram, just rescaled to match human hearing.

**StandardScaler** Rescales every feature so it has an average of 0 and a similar spread. Without this, a feature with naturally huge numbers (like raw energy) could dominate a feature with naturally small numbers (like a ratio), even if the small one is actually more informative.

**Random Forest** Instead of one decision-making model, you train _many_ decision trees, each one seeing a random subset of the data and features, then combine their votes (majority wins). Like asking 100 slightly-differently-informed people to each guess, then going with the most common answer — usually more reliable than trusting one guesser.

**Class weights** A way to tell the model "class X is rare, so mistakes on it should count for more during training." (Worth knowing: your pipeline calculates these for audio but doesn't actually plug them into the model — a gap noted in the main prep doc.)

---

## Video/Fusion Terms (teammates' part, but good to recognize)

**Bi-LSTM (Bidirectional Long Short-Term Memory)** A model built for _sequences_ (like frames over time). "Bidirectional" means it reads the sequence forward and backward and combines both views — useful because a facial expression's meaning can depend on what came both before _and_ after it.

**Fusion (weighted)** Each modality (text/audio/video) makes its own prediction with a confidence score. Fusion combines all three into one final answer by giving each modality a "vote weight" (audio counted for more here, since it was the most accurate on its own) and summing them up.

---

## Quick Re-Read

Once these feel familiar, go back to `Aditya_Interview_Prep_Multimodal_Project.md` — every technical section there should now read as plain sentences instead of jargon. If any single term still feels shaky, ask me to re-explain just that one with a different analogy.