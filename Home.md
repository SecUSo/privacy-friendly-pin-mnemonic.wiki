## Welcome to the privacy-friendly-pin-mnemonic wiki!

Pin Mnemonic is an Android application which can provide up to five strategies supporting users to memorize their PIN. 
It is developed with the Android SDK and Android Studio. 

The package **pinhelpers** contains three classes which are responsible to determine and draw the five strategies.

**CheckPin** takes the PIN and checks whether:
* it is in a date format (e.g. DD-MM), if not it transforms the PIN abcd into the format a-b-(19)cd
* it underlies some mathematical rule (sequence, multiplication, addition,...)
* it forms a shape on the number pad
* it forms a T9-word

The class **WordDictionary** contains all possible T9 words for German and English. It also contains the shortings for months and the possible T9-keys for both languages. This list had to be stored on the phone that the suggested word actually makes sense and to relinquish the network permission. (See "Add a new language" if you wish to add one.)

The class **DrawView** draws arrows on the number pad to indicate the shape that a PIN can form on the number pad. The class draws a line between the two number pad buttons and a triangle as arrow head. Depending on the buttons' positions the arrow head is rotated.   