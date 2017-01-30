Welcome to the slackbot wiki!

Steps I took to get it running:

```
mkdir bottest
cd bottest
git clone git@github.com:andrewsage/slackbot.git
cd slackbot
python setup.py develop
virtualenv venv
source venv/bin/activate
pip install codethecity-slackbot
pip install -r requirements.txt
```

Once finished, to shut down the virtual environment use:

```
deactivate
```