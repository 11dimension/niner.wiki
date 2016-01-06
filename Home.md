# Introduction
Niner is a deployment project driven by [tornado](http://www.tornadoweb.org/en/stable/), based on push hooks of github. Now only support python3.
It has two main deployment modes:
* Production/PackageBase
* Test/GitBase

Work unit of Niner is branch of git repo, which will be detailed in configuration section.

# Installation
1. Deploy the project by running `git clone` in directory _project-path_
2. Install required packages by running `pip install -r requirements.txt`, use virtualenv if need
3. Update configuration files in _project-path_/config directory, see configuration section.
4. Set webhooks in settings of github repo
5. Init account-infos in mongodb:
    1. create database _deployment_
    2. create collection _account_
    3. insert first record in _account_ which has the following columns:
       1. username(string, required for login)
       2. email(string, required for email notification)
       3. role(string, Note:'super' is predefined for who can create new account)
       4. password(string, md5-codec)
6. Start server by running `python3 $project-path/deploy_server.py --env=env-name --port=port`

# Configuration
