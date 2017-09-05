1. Create an account on [Heroku](http://heroku.com)
1. Install the [Heroku toolbelt](https://toolbelt.heroku.com)
1. Follow the [quickstart instructions](https://devcenter.heroku.com/articles/quickstart). On step #4, read the [Python introduction](https://devcenter.heroku.com/articles/getting-started-with-python)
1. Create an app, e.g. anyway-*you*
1. Sign up for a free Heroku Postgres add-on (note that you'll have to enter your credit card details to be eligible): `heroku addons:add heroku-postgresql:hobby-dev`
1. Push from your Git repository to Heroku
1. Populate the database with the data (assuming you have it in your local directory):
    1. Copy the database URL from your Heroku config: `heroku config:get DATABASE_URL` (if you have several apps, specify the relevant one with the option `--app <anyway-*you*>` for any Heroku command)
    1. Create tables: `python models.py`
    1. Populate data: `python process.py`
1. Navigate to http://anyway-*you*.herokuapp.com
