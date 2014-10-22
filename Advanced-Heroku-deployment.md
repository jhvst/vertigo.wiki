This articles main purpose is to demonstrate how to deploy your application to Heroku so that you can easily keep up to date with your installation of Vertigo and the main repository from github.com/9uuso/vertigo.

## Flaws in Deploy button

The reason I wrote this article is because the one-click deploy button of Heroku skips a couple of things which are required to keep the application up-to-date. The main thing missing is the git remote of the original application. You add it back with a command: `git remote add origin https://github.com/9uuso/vertigo`. You will then need to pull the origin to synchronize commits. Therefore, run `git pull origin`.

Now your master branch will have the same git history as the main repository. To make Heroku aware of the earlier versions, push the changes by running `git push heroku master`. Your application should then be re-launched.

## Backup for your database and settings file

By default the SQLite database file and your application settings file is excluded from git repositories with .gitignore file. However, you may wish to have the database and settings synchronized in both your Heroku repository and your local one. Therefore, you may want to edit the original .gitignore file and remove two entries from the file, which are:

1. settings.json
2. vertigo.db

These entries should be found on lines 25 and 26.

After you have made the changes, commit the changes and re-deploy your application. Be careful though to not commit these changes to any public repositories where the information could be used to compromise your installation.