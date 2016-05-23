# Week 1 (May 5, 2016)

## Data Exploration

### **Features to consider:**
* TF-IDF
* Bag-of-words
* Frequency of ingredients

### Data clean-up rules
 * Use NLP to recognize adjectives
 * Convert to lowercase letters
 * Remove or replace non-ASCII symbols
 * Remove punctuations, such as semicolons and commas
 * Remove all parentheses and enclosed strings, e.g., "(14 oz.)"
 * Remove brand names?

**Method:** 
Make a list of all brand names and adjectives, as well as Unicode symbols created by changes in encoding. Filter these out from each ingredient. 

**Results:**
Input ingredients: "low-fat mayonnaise, pepper, salt, baking potatoes, eggs, spicy brown mustard"
Filtered ingredients: "mayonnaise,pepper,salt,bakingpotatoes,eggs,spicybrownmustard"

Filtering can be adjusted as needed.

###Calculating features

**Method:** We experimented running the TF-IDF statistical calculation on the data.

**Results:**
We calculated the TF-IDF weights for use as a feature input to the classifier.

# Week 2 (May 12, 2016)

1. Try to use at least 2 different classifiers

2. Use 8 fold cross-validation

3. Investigate your favorite classifiers and present to others

###Running the data through classifiers

**Results:** (Using 8 fold cross validation)
* Logistic Regression without TF-IDF: 0.46465
* Logistic Regression with TF-IDF: 0.44250
* Linear SVC with TF-IDF: 0.43903
* Linear SVC without TF-IDF: 
* Multinomial Naive Bayes without TF-IDF: 0.42669
* Multinomial Naive Bayes with TF-IDF: 0.22655

# Week 3 (May 19, 2016)
To do:
* Run NLP on data using NLTK to pick out nouns and adjectives. Join nouns and remove adjectives
* Sort ingredients list for each recipe alphabetically
* Use N-Grams to play with results of using different ingredient combinations
* Try logistic regression classifier with different parameters
