For re-deployment, please use a "Flask app deployment" tutorial for the specific platform you are using.

The original author recommends using Gunicorn (behind a proxy server like nginx). Please check out the settings and steps he describes here: http://meshugga.ugent.be/snaut//docs/

For the most part, the typical changes that must be made are to make sure the service has Python and all of the required dependencies installed (see "/home/vectorswebtool/vectors-webtool/requirements.txt") and can see local dependencies (i.e. other python files within the same project). 

Paths may have to be changed in the configuration file "/home/vectorswebtool/vectors-webtool/config.ini" . Then the file "
/home/vectorswebtool/vectors-webtool/snaut-english/wsgi.py" describes what process Gunicorn should run continously