# ARTI 303 — Lab Assignment 2: Words and Pixels

**Course:** ARTI 303 — Programming for AI  
**Section:** 5MA1  
**Date:** December 9, 2026

This notebook covers two basic preprocessing steps that come before any AI model can use the data:

1. **Words (NLP):** clean a short text review, split it into tokens, remove stop words and count the most common words.
2. **Pixels (Image processing):** turn a phone photo into model input: fixed size, RGB colour order, `float32` values between 0 and 1.

---

## Team

| Full name | Student ID |
|---|---|
| Salam Alsaour | 2250009168 |
| Fahad Ghassan Al-Gosaibi | 2250002541 |
| Ahmed Mubarak Alammari | 2250007220 |
| Badr Abdullah Ba'ebad | 2250005216 |
| Faisal Ahmed Al-Mabrouk | 2250000685 |
| Omar Mohammed Aboulsamh | 2250005181 |

---

## Repository contents

| File | Description |
|---|---|
| `Lab_A2.ipynb` | The notebook with all code and outputs |
| `my_photo.jpg` | Our own photo of the IAU campus (CCSIT building), used in Question 2 |
| `README.md` | This file |

---

## Question 1 — Words (NLP)

**Input:** our own 3-sentence review of the CCSIT building at IAU (its labs, how easy it is to find each department, and its theatres and clubs).

| Function | What it does | How |
|---|---|---|
| `clean_tokens(text)` | Lowercases the text and returns the words, letters only | `re.findall(r"[a-z]+", text.lower())` |
| `remove_stop_words(tokens)` | Drops common words such as "the", "is", "and" | List comprehension that checks `STOP_WORDS` |
| `top_words(tokens, n)` | Returns the `n` most frequent words as `(word, count)` pairs | `Counter(tokens).most_common(n)` |

**Results**

| Measure | Value |
|---|---|
| Words before removing stop words | 59 |
| Words after removing stop words | 34 |
| Top 3 words | `building` (4), `comfortable` (2), `ccsit` (1) |

About 42% of the words were stop words. The words that remain carry the meaning of the review.

---

## Question 2 — Pixels (Image processing)

| Function | What it does | How |
|---|---|---|
| `load_rgb(path)` | Opens the photo and makes sure it has 3 channels (R, G, B) | `Image.open(path).convert("RGB")` |
| `to_model_input(img, size)` | Resizes to `size × size`, converts to `float32` and scales to 0–1 | `img.resize(...)`, `np.asarray(..., dtype=np.float32) / 255.0` |

We ran the notebook in **Google Colab** and used `files.upload()` to pick photos from our computer. We tested three campus photos:

| Photo | Original size (W × H) | Model input shape | Min / Max | Mean (R, G, B) |
|---|---|---|---|---|
| CCSIT lab (Logisim on the projector) | 1200 × 1600 | (224, 224, 3) | 0.008 / 0.996 | 0.501, 0.595, 0.598 |
| Building entrance | 900 × 1600 | (224, 224, 3) | 0.004 / 1.000 | 0.469, 0.516, 0.530 |
| CCSIT building in the rain | 464 × 832 | (224, 224, 3) | 0.004 / 0.992 | 0.600, 0.572, 0.533 |

All three photos come out with the same shape, the same `float32` type and values inside 0–1, whatever their original size. This consistency is what a model needs.

---

## How to run

**Google Colab (what we used)**
1. Open `Lab_A2.ipynb` in [Colab](https://colab.research.google.com/) (File → Upload notebook).
2. Click *Runtime → Run all*.
3. When the **Choose Files** button appears in Question 2, select one or more photos.

**Jupyter / VS Code**
1. Install the packages: `pip install numpy pillow matplotlib`
2. Put `my_photo.jpg` in the same folder as the notebook.
3. In the Question 2 cell, replace the upload code with `photo = load_rgb("my_photo.jpg")`, then *Restart and Run All*.

---

## Libraries

`re` · `collections.Counter` · `numpy` · `Pillow (PIL)` · `matplotlib`
