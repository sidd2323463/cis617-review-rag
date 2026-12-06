# cis617-review-rag
CIS 617 project analyzing customer reviews with text analytics and RAG.
# CIS 617 Customer Review Analysis with RAG

## Project
This project analyzes customer reviews and tests whether retrieval-augmented generation (RAG) can answer questions using review evidence.

## Question
What do customers say about staff, order problems, and wait times?

## Methods
- Prepared and explored review data with Pandas
- Compared questions answered without reviews and with retrieved reviews
- Encoded reviews and questions as semantic embeddings
- Retrieved the five reviews most similar to each question
- Checked retrieved evidence and citations
- Used keyword matching with Pandas for a full-dataset count

## Findings
RAG retrieved relevant examples about long waits, missing food, order problems, and mixed staff experiences. A keyword scan found wait- or time-related words in 24 of 124 reviews. This is a keyword count, not a confirmed count of wait-time complaints.

## Limitation
RAG used five retrieved reviews per question, so it is useful for exploring examples but not for counting all reviews or establishing trends.

## Files
- `CIS617_Review_RAG.ipynb` — notebook with analysis and results
- `reviews_sentiment.csv` — dataset, if permitted for sharing
