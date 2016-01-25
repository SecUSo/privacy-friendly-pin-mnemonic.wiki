## Existing languages
The entire application is translated into German and English. This includes the WordDictionary class.
There also is a Latvian translation for the user interface, but the WordDictionary class has not been altered.

## Add language
To add a language some strings have to be added to the **WordDictionary** class:
* **String[] wordDictionaryShortingOfLanguage** 
(e.g. String[] wordDictionaryEN). This string contains all possible 4-letter-words of this language.
* the method **getKeyboard(String language)** needs to be extended by the keyboard layout of the new language and the if statement has to be adjusted.  
* the method **getMonths(String language)** needs to be extended by a string that contains the months shortings in the new language and the if statement has to be adjusted.  
* the new language has to be added to the method calls in the **CheckPin** class
