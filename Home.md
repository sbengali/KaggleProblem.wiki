# Week 1 (May 5, 2016)

## Data Exploration

### Features Generating:
* tf-idf
* "bag-of-words"
* Number of ingredients

### Data Visualization:

## To Do
1. Data clean-up rules (Salma)
 * Convert to lowercase letters
 * Remove or replace non-ASCII symbols
 * Remove punctuations, such as semicolons and commas
 * Remove all parentheses and enclosed strings, e.g., "(14 oz.)"
 * Remove all food adjectives, e.g., "sweet"
 * Remove "universal" ingredients
 * Remove low freq. ingredients

2. tf-idf (Sharon)
[scikit-learn tf-idf](http://scikit-learn.org/stable/modules/feature_extraction.html#tfidf-term-weighting)

# Week 2 (May 12, 2016)

## To Do
1. Try to use at least 2 different classifiers
 * Logistic Regression without tf-idf: 0.46465
 * Logistic Regression with tf-idf: 0.44250
 * Linear SVC with tf-idf: 0.43903
 * Linear SVC without tf-idf: 
 * Multinomial Naive Bayes without tf-idf: 0.42669
 * Multinomial Naive Bayes with tf-idf: 0.22655

2. Use cross-validation

3. Investigate your favorite classifiers and present to others
