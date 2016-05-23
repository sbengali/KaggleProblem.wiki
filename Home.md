# Week 1 (May 5, 2016)

## Data Exploration

### **Features to consider:**
* Tf-Idf
* Bag-of-words
* Number of ingredients

### **Data Visualization:**

## **To Do**
1. Data clean-up rules
 * Use NLP to recognize adjectives
 * Convert to lowercase letters
 * Remove or replace non-ASCII symbols
 * Remove punctuations, such as semicolons and commas
 * Remove all parentheses and enclosed strings, e.g., "(14 oz.)"
 * Remove brand names
 * Remove all food adjectives, e.g., "frozen"

**Method:** 
Make a list of all brand names and adjectives, as well as Unicode symbols created by changes in encoding. Filter these out from each ingredient. 

**Results:**
Input ingredients: "low-fat mayonnaise, pepper, salt, baking potatoes, eggs, spicy brown mustard"
Filtered ingredients: "mayonnaise,pepper,salt,bakingpotatoes,eggs,spicybrownmustard"

Filtering can be adjusted as needed.
 
2. Tf-Idf

**Results:**
We calculated the TF-IDF weights for using as a feature input to the classifier.

# Week 2 (May 12, 2016)

1. Try to use at least 2 different classifiers

2. Use 8 fold cross-validation

3. Investigate your favorite classifiers and present to others

**Results: **
* Logistic Regression without tf-idf: 0.46465
* Logistic Regression with tf-idf: 0.44250
* Linear SVC with tf-idf: 0.43903
* Linear SVC without tf-idf: 
* Multinomial Naive Bayes without tf-idf: 0.42669
* Multinomial Naive Bayes with tf-idf: 0.22655

# Week 3 (May 19, 2016)
To do:
* 1. Run NLP on data using NLTK to pick out nouns and adjectives. Join nouns and remove adjectives
* 2. Sort ingredients list for each recipe alphabetically
* 3. Use N-Grams to play with results of using different ingredient combinations
* 4. Try logistic regression classifier with different parameters
