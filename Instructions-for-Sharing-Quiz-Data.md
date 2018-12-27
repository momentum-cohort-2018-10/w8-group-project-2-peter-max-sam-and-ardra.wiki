Welcome to the w8-group-project-2-peter-max-sam-and-ardra wiki!

Hi team :)

Here are the steps to load the fake data:

1) Drop your database:
$ psql

>>> DROP DATABASE flashcards;


>>> createdb flashcards;

exit() or control d to exit (I think)

THEN:

$ ./manage.py loaddata sample_data.json

(You may need to pipenv install first.)

Now login to this user:
**username: Jordan**
email: jordanmccall@email.com
**password: jmc1pass**

Hopefully this works!!!

~ Ardra
