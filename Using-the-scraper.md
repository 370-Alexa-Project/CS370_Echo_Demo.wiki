Clone the repo and checkout the scraper-improvements branch.
```
# if you have set up your ssh key on GitHub
git clone git@github.com:370-Alexa-Project/CS370_Echo_Demo.git

# if you don't have ssh keys configured, run this instead
# git clone https://github.com/370-Alexa-Project/CS370_Echo_Demo.git

# step into the source tree
cd CS370_Echo_Demo

# switch to the branch where scraper work is happening
git checkout scraper-improvements
```

In the Scraper/ directory, create a virtualenv and install the scraper dependencies.
```
# NOTE: Figure out how to install virtualenv on your own

# go into the Scraper tree
cd Scraper

# initialize a virtual python environment in the current directory
virtualenv .

# activate the virtualenv
. bin/activate

# NOTE: You'll also need to resolve any build dependencies on your own (or ask for help)

# install the python libraries required by the scraper
pip install requests vobject psycopg2
```

Now make a copy of the secrets.py sample and fill in the values. *Be sure to change the schema to the test schema you created.*
```
cp secrets.py-sample secrets.py

# $EDITOR or whatever your favorite editor is
$EDITOR secrets.py
```

Then you can run the scraper.
```
./scraper.py
```