This articles main purpose is to demonstrate how to deploy your application to Heroku so that you can easily keep up to date with your installation of Vertigo and the main repository from `github.com/9uuso/vertigo`.

## Flaws in Deploy button

The reason I wrote this article is because the one-click deploy button of Heroku skips a couple of things which are required to keep the application up-to-date. The main thing missing is the git remote of the original application. You add it back with a command: `git remote add origin https://github.com/9uuso/vertigo`. You will then need to pull the origin to synchronize commits. Therefore, run `git pull origin`.

Now your master branch will have the same git history as the main repository. To make Heroku aware of the earlier versions, push the changes by running `git push heroku master`. Your application should then be re-launched.

## Notes on Heroku's filesystem

Since Heroku's filesystem cannot persistently write to disk, there will occur some problems with `settings.json` file if you don't deal with it the right way. The gist of the fix is to edit the original `.gitignore` file and remove an entry from it, which is:

- `settings.json`

The entry should be found on line 25.

Now you need to start the server locally and complete the installation wizard again. This should then write a `settings.json` file into your project root folder, which you want to commit as a change and deploy to Heroku.

Be careful though to not commit the changes to any public repositories where the information could be used to compromise your installation.

## Problems with SQLite and Heroku

Heroku has written an article why [SQLite is bad fit running on Heroku](https://devcenter.heroku.com/articles/sqlite3). The bottom line is that the changes you make in the website frontend will not be persistent and your posts and users will be **destroyed** at least once in a day.

Though if you *really* want to use Heroku, there is a workaround. It involves editing the previously mentioned `.gitignore` file again, but this time removing the `vertigo.db` as well. You can then create and make posts **locally** and once created, you can then push the changes to Heroku. This although requires that you do not have the PostgreSQL add-on enabled on your Heroku app, since otherwise it will be automatically preferred over SQLite. Another con in this workaround is that the views will be reset every 24 hours, although you could fix this by using Google Analytics, for example.

I don't really recommend using SQLite for any other purposes on Heroku than for testing, but in theory it is possible to use it as well.