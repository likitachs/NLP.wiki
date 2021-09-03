# NLP ICE- 1

1. **Why we use stopwords? Why stopwords are not necessary for NLP frequency distribution.**

Stop words are used to connect the words like at, is, and that. They are the most common words used in the natural language, appear most commonly in the text document which is filtered out before or after the natural language data is processed. 
Stop words are not necessary for NLP frequency distribution as they highly appear in a text document which is not required for text analysis or sentence analysis. 


2. **Based on high-frequency words what information you can extract from the graph?**

Frequency defines how common a word has appeared in the information depending on the total number of words. Depending on the frequency of the words, it helps to know what the information is talking about. 
Depending on the frequency extracted from the graph, the main context can be interpreted. 


3. **Can you provide different visualization for frequency distribution? If yes, please perform. If no, why?**

Yes, we can provide different visualizations for frequency distribution. 
Below is the example
### Different different visualization- Bar Graph
![](https://github.com/likitachs/NLP/blob/main/ICE/Bar_Graph.jpeg)

## Code

`import urllib.request`
`from bs4 import BeautifulSoup`
`import nltk`
`nltk.download('stopwords')`
`from nltk.corpus import stopwords`
`import matplotlib.pyplot as plt`

`#Using SpaceX wikipedia page URL to grab the data`

`response = urllib.request.urlopen('https://en.wikipedia.org/wiki/SpaceX')`
`html =  response.read()`

`#Using Beautiful Soup to clean the grabbed text`
`soup = BeautifulSoup(html, "html5lib")`
`text = soup.get_text(strip = True)`
`tokens = [t for t in text.split()]`
`clean_tokens = tokens[:]`

`#Calculating the frequency distribution of tokens using NLTK`
`frequency = nltk.FreqDist(tokens)`
`keys =[]`
`values = []`

`for key,val in frequency.items():`
    `#Printing Values whose frequency is greater than 5`
    `if val>5:`
        `print(str(key) + ':' +str(val))`
        `keys.append(key)`
        `values.append(val)`
    `else:`
        `tokens.remove(key)`

`#Plotting a graph using the tokens`
`frequency.plot(20,cumulative= False)`

`#Removing stop words using NLPK`
`for token in tokens:`
    `#Removing Tokens that have digits`
    `if str(token).isdigit():`
        `clean_tokens.remove(token)`
    `#Removing English language Stopwords`
    `if token in stopwords.words('english'):`
        `clean_tokens.remove(token)`

`#Calculating the frequency distribution of tokens using NLTK after removing stopwords`
`final = nltk.FreqDist(clean_tokens)`

`#Plotting the graph with first 10 high distribution words`
`final.plot(10,cumulative= False)`

`#Plotting different visualization for frequency distribution - Bar Graph`
`plt.bar(keys[0:10], values[0:10], color='blue')`
`plt.show()`

## Graph after removing the stopwords
![](https://github.com/likitachs/NLP/blob/main/ICE/After_Removing_Stopwords.png)

## Graph before removing the stopwords
![](https://github.com/likitachs/NLP/blob/main/ICE/Without_Removing_StopWords.png)

