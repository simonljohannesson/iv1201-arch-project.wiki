# Cloud provider - Heroku
Application is deployed on a Heroku pipeline. The involved services are the frontend, backend and database. There are two distinct dynos one for the frontend and one for the backend where the database is an add-on. For now the live url are `https://iv1201-db.herokuapp.com/` for the backend and `https://iv1201-web.herokuapp.com/` for the frontend.

## Deployment 
Heroku is similar to how GitHub works, where the code is pushed to a repo
### Prerequisites 
- Git 
- Heroku cli
- Access to Heroku project

### Frontend
To deploy the frontend only the directory `frontend` should be pushed to the Heroku remote. Make sure that everything that is supposed to be pushed is committed before proceeding and that access to the project within the Heroku is established. Navigate to project root and do the following.

#### First deployment
If it is the first deployment two build packs need to be installed 

```heroku buildpacks:add heroku/nodejs```

```heroku buildpacks:add https://github.com/hone/heroku-buildpack-static```

Also the `static.json` needs to be configured in the root of frontend if it doesn't exist, it states the base routing for the application so links works as expected.

```
{
    "root": "dist",
    "clean_urls": true,
    "routes": {
      "/**": "index.html"
    }
}
```
#### Normal deployment
Set the remote: ```heroku git:remote -a iv1201-web``` 

Push frontend code: ```git subtree push --prefix frontend/ heroku master```

In the console Heroku will start the build process.

### Backend
To deploy the backend it is a similar process to the of the frontend. 

#### First deployment
Heroku needs a configuration file in order to override the default version of java used. In the root of the backend the file `system.properties` needs to be defined with `java.runtime.version=17`. Heroku only supports a few java versions, this needs to be checked before changing java project version.

#### Normal deployment 

Set the remote: ```heroku git:remote -a iv1201-db``` 

Push frontend code: ```git subtree push --prefix recruitmentApplication/ heroku master```

#### Provision the database
Upon first push Heroku detects that a Postgres database is used so it will automatically add it as an add-on. However data won't be populated, so a database restore needs to be issued. Navigate to the database add-on on the web interface to get credentials to the database and restore the database. 

