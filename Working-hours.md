* 28.1.
* working time: 0,5h
* Salla
* I added code to the project that reads the corpus file and creates a list of the articles in it
***
* 1.2.
* working time: ~2h
* Salla
* I changed the program to use the articles in the corpus file in queries and removed the example documents. Now it prints only the names of the matching articles, as I'm not sure yet how much content we want to display from each document. I also removed some repetitions and tried to make the code a bit easier to read.
***
* 2.2.
* working time: 0,5h
* Salla
* Fixed the way the program prints the names of the matching documents. Also tried to figure out how to print only the first one or two sentences, but did not quite succeed at that so now it just prints the name and first line of each article.
***
* 3.2.
* Working Time: 0,5h
* Markus
* Added functionality to ask the user for input
***
* 5.2.
* working time: 2h
* Salla
* I changed the program to use boolean search if there are any boolean operators in the query, and otherwise choose the tf-idf based search. I also added a function that returns a dictionary of stemmed versions of the documents. 
***
* 9.2.
* working time: 1h
* Salla
* Updated the program to recognize and find multi-word phrases when using the tf-idf based search.
***
* 10.2
* Working Time : 4h
* Markus
* Added functionality to deal with quotation marks in query
* Added functionality to stem the query
* Added tfidf vectorizer and matrix for the stemmed document
* Modified search_wikicorpus() to deal with stemmed or unstemmed requests
* Modified check_for_unknown_words() to deal with stemmed or unstemmed requests
* Added functionality to search stemmed or unstemmed documents via quotation marks
* Added comments about the added functions
***
* 10.2.
* working time: 3h
* Salla
* I updated the program to stem each word in a multi-word query. I also added functionality to allow mixing both stemming and exact matches in a single query.
***
* 12.2.
* working time: 1,5h
* Salla
* Made some changes so that the program reads the corpus file and feeds the search results into the HTML UI. This doesn't work for all kinds of queries just yet though.
***
* 15.2.
* working time: 2h
* Salla
* Fixed the error (at least partially) where the program crashed if it was given a multi-word query. Also updated the program to print the error message when there is an unknown word in the query instead of just crashing.
***
* 18.2
* Working time: 2h
* Markus
* Created a bar plot for the search results and their scores. 
***
* 19.-20.2.
* working time: 4h
* Erol
* Joined the three dictionary-building loops in a single for-loop.
* Joined the two loops in search() -function together and made that loop to check for unknown words. Modified the check_for_unknown_words() accordingly.
* Changed the way how the program reads the file to "with open...as".
* Changed the tokenization to NLTK tokenizer.
* Changed the exception handling to "SyntaxError".
***
* 22.2.
* working time: 2h
* Salla
* Fixed the problem of showing the plot in the HTML page. Also removed the separate dictionary and vectorizer for stemmed queries, so now all queries use the same vectorizer and document dictionary.
***
* 24.4.
* working time: 1-2h
* Salla
* Fixed a bug where the plot image was shown in the HMTL page even before any queries were made. Also modified the layout of the UI to make it look a bit nicer.
***
* 25.2
* Working time: 1h
* Markus
* Added twitter corpus into corpus folder
* Added functionality to read the corpus and save the contents
* Added some instructions on how the corpus is structured
***
* 28.2.
* working time: 2h
* Salla
* Added a dropdown menu that shows all the languages found in the corpus and modified the layout a bit
* Moved the calling of the main() function outside of the search() function, so that it's only called once and not every time a query is made (I think this is what made the app so slow)
***
* 1.3.
* working time: 3h
* Salla
* Added a dictionary that has the languages of the tweets (identified by the langid tool) as keys and the tweets' IDs as values
* Modified the language selection in the HTML page, so now it lets you select the language you want to use in the query
***
* 2.3.
* working time: 1-2h
* Salla
* Added functionality to extract themes from search results
***
* 3.3.
* Working time: 1h
* Erol
* Added a new plot
***
* 5.3.
* working time: 2h
* Salla
* created stemmed versions of the tweets for stemmed queries
* multi-word queries should work now (not happy with the solution but ran out of time and energy before I could figure out a better way to do it)
* modified the HTML layout a bit so that everything shows properly
***
* 8.-9.3.
* Working time: ~5h
* Erol
* Process the data according to selected language (by modifying the dataset & stemming process) & changed what information will be shown (full tweets in the list, country & date in the 1. plot)
***
* 14.3
* Working time: 2h
* Markus
* Created a readme file with instructions on how to use the program.
***
* 2.4
* Working time: 1h
* Erol
* Modified the html so that language choice will be submitted automatically.
* Modified the code so that if no words were found, the used language will always be included in the message.
***