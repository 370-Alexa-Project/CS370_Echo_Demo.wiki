Clone the repo and checkout the scraper-improvements branch.
```
# if you have set up your ssh key on GitHub
git clone git@github.com:370-Alexa-Project/CS370_Echo_Demo.git

# if you don't have ssh keys configured, run this instead
# git clone https://github.com/370-Alexa-Project/CS370_Echo_Demo.git

cd CS370_Echo_Demo
git checkout scraper-improvements
```

In the Scraper/ directory, create a virtualenv and install the scraper dependencies.
```
# Figure out how to install virtualenv on your own
cd Scraper
virtualenv .
. bin/activate
# You'll also need to resolve any build dependencies
pip install requests vobject psycopg2
```

Now make a copy of the secrets.py sample and fill in the values. *Be sure to change the schema to the test schema you created.*
```
cp secrets.py-sample secrets.py
$EDITOR secrets.py
```

Then you can run the scraper.
```
./scraper.py
```