# Introduction
Niner is a deployment project driven by [tornado](http://www.tornadoweb.org/en/stable/), based on push hooks of github. Now only support python3.
It has two main deployment modes:
* Test/GitBase
* Production/PackageBase

Work unit of Niner is branch of git repo, which will be detailed in [configuration](https://github.com/magus0219/niner/wiki/Home#Configuration) section.

# Requirements
* [tornado](http://www.tornadoweb.org/en/stable/) to support web service and host admin interface
* [mongodb](https://www.mongodb.org/) to save account infos and deploy log
* [redis](http://redis.io/) to save sessions
* [supervisor](http://supervisord.org/) to handle process restart

# Installation
1. Deploy the project by running `git clone` in directory _project-path_
2. Install required packages by running `pip install -r requirements.txt`, use virtualenv if need
3. Update configuration files in _project-path_/config directory, see [configuration](https://github.com/magus0219/niner/wiki/Home#Configuration) section.
4. Set webhooks in settings of github repo
5. Init account-infos in mongodb:
    1. create database _deployment_
    2. create collection _account_
    3. insert first record in _account_ which has the following columns:
       1. username(string, required for login)
       2. email(string, required for email notification)
       3. role(string, Note:'super' is predefined for who can create new account)
       4. password(string, md5-codec)
6. Start server by running `python3 $project-path/deploy_server.py --env=env-name --port=port`, server will load corresponding config file identical to env-name

# Configuration
Configuration file is a py file which should be named as env-name which is identical to --env argument
```
# Export debug info if true  
DEBUG = False

# Server primary configuration
SERVER_CONFIG = {
    # Port of service, can be overwritten by command arguments
    "PORT": 7722,   
    # Mongo Section
    "MONGO_HOST": "192.168.100.1",
    "MONGO_PORT": 27017,
    "MONGO_USER": "superuser",
    "MONGO_PWD": "******",
    # Resource
    "RESOURCE_DIR": "./resource",
    # Log Section
    "LOG_DIR": "/log/",
    "LOG_FILE_NAME": "deploy_server",
    # Biz Section
    "TAG_LIST_SIZE": 10  # size of tag list in admin interface
}

# Configuration of Redis
REDIS = {
    "HOST": "192.168.100.5",
    "PORT": 6379,
    "DBID": 3
}

# Webhook secret of github 
GITHUB = {
    "SECRET": "*******"
}

# SMTP to send email
EMAIL = {
    "SMTP": "smtp.exmail.qq.com",
    "USER": "zqhua@zqhua.cn",
    "PASSWORD": "**********"
}

# ! Configurations of Repos. Using list if watching more than one repos
REPOSITORY = {
    "repoA": {  # repo name
        "GIT_PATH": "/home/deploy/_github/repoA/", # path where repo resides in, needed in both production/test mode
        "DEPLOY_PATH": "/home/deploy/_online/", # path where deploy to, needed in production mode
        "PACKAGE_PATH": "/home/deploy/_package/", # path where packages save to, need in production mode
        "BACKUP_PATH": "/home/deploy/_backup/", # path where backup tar file save to, need in production mode
        "STRATEGY": DeployStrategy.PRO_MODE, # mode switcher
        "BRANCH": "master", # branch filter
        # services should restart when files have changed, key is first child directory of repo root('*' matches anything else like finally), value is service name in supervisor, 'None' means no service need restart, also support list if multi services need restart.
        "SERVICES": { 
            "admin": "admin:admin_3377",
            "api": "api:api_2919",
            "dw": None,
            "config": ["mf2:mf2_3333", "poster:poster_2234", "telesales:telesales_3335"],
            "*": "ts:ts_3335",
        },
        # services priority as restart order, Key is service name in supervisor, value is priority level, little numbers have higher priorities. 
        "SERVICES_PRI": {
            "admin:admin_3377": 3,
            "api:api_2919": 1,
            "poster:poster_2234": 2,
            "pyds:pyds_3355": 2,
            "telesales:telesales_3335": 3,
            "mf2:mf2_3333": 2,
        },
        # map from hostname to roles of host
        "HOSTS": {
            "zqhua01": ["web", "data"],
            "zqhua02": ["web", "data", "weixin"]
        },
        # map from host role to service names
        "HOST_ROLE": {
            "web": [
                "admin:admin_3377",
                "api:api_2919",
                "mf2:mf2_3333",
                "telesales:telesales_3335"
            ],
            "data": [
                "pyds:pyds_3355",
            ],
        },
        # Command Strings to run after NPM or package install
        "POST_ACTIONS": [
            {"cmd": "npm start", "cwd": "/home/deploy/foo"},
        ]
    }
```

# Deployment Workflow
## Test/GitBase
This mode trigger deploy operation every push events if repo and branch are identical to settings in config file.  
When triggered, do the following actions in order:  
1. Clean repo directory by `git clean -f` and `git reset --hard HEAD`  
2. Pull remote data by `git pull --rebase origin $branch`  
3. Analyze then get names of change files between last commit and head commit now  
4. Run npm install/ pip install if requirements.txt/package.json in change files  
5. Run post-actions if set in config file  
6. Analyze which services need restart then restart  
7. Check restart status

When exception occurs, roll to last commit

## Production/PackageBase
This mode trigger deploy operation when push events' repo and branch are identical to settings in config file, and it contains a tag satisfied formatter 'rx.y.z'(x, y, z are positive numbers).  
When triggered, do the following actions in order:  
1. Clean repo directory by `git clean -f` and `git reset --hard HEAD`  
2. Fetch remote data by `git fetch origin`   
3. Set head commit to tag in this push event  
4. Analyze then get names of change files between last commit and head commit now  
5. Run npm install/ pip install if requirements.txt/package.json in change files  
6. Run post-actions if set in config file  
7. Backup and compress deploy path then save it to backup path  
8. Compress git path as a release package without .git directory  
9. Map change files to services, then to host roles, then to hosts need deploy    
10. For every host to deploy, sync release package  
11. Restart host's service using supervisor http api  
12. Check restart status  

When exception occurs, roll back using backup package directly.

# Admin
Visit http://host:port/repo to access admin page
# Features
* Support deploy waiting queue