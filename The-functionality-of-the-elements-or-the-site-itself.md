*The functionality discussed here excludes the image search, copy-paste of image names, and Typeahead predictive search function. Please see relevant pages in this wiki for more info.

Depending on what you want to do, you may have to do some detective work in the code, as the functionality is tighly interconnected within several files:

**/home/vectorswebtool/vectors-webtool/snaut-english/static/js/snaut/snaut.js** - Javascript file that links the frontend (HTML elements) to the Python code. It receives input from the text boxes/selection menus in the frontend, performs any neccessary preprocessing, then stores them as JSON objects (easily interpretable objects consisting of attribute–value pairs) that can be used by the Python code. This is also where the Typeahead function (the predictive search) for the image search box occurs. The Python code also sends back results through the Javascript to be displayed through the frontend.

**/home/vectorswebtool/vectors-webtool/snaut-english/snaut.py** - Receives JSON objects from javascript, loads in a Semspace (these are stored in the /data/ folder: ). Then it passes JSON information (chosen metric, words inputted into text box, etc.) to functions in space.py (see below) to get desired calculations, then sometimes returns a JSON to be sent back to the javascript (if the result is to be displayed on the webpage, as in nearest neighbors) or prepares a csv for direct download). All non-helper functions in snaut.py are associated with API (Flask) endpoints.

**/home/vectorswebtool/vectors-webtool/snaut-english/utils/space.py** - This is the underlying module that does all of the vector calculations for the loaded vector space. Adapted from Pawel Mandera's code at https://github.com/pmandera/semspaces/


