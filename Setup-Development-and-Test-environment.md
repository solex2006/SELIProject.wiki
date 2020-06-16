# Prerequisite

* install [node.js](https://nodejs.org)
* in case you have node.js, but not npm, install [npm](https://www.npmjs.com/)
* install [meteor](https://www.meteor.com/install)
* install [mongo db](https://docs.mongodb.com/manual/administration/install-community/)
* install [git](https://git-scm.com/book/en/v2/Getting-Started-Installing-Git)

In linux distro create a folder to Seli in `/opt/`
```
cd /opt/
mkdir Seli
mkdir Seli/UploadFiles
```

In windows?

In MackOS ?

*****

**1. Clone repository**

:information_source: [Which remote URL should I use?](https://help.github.com/en/github/using-git/which-remote-url-should-i-use)

**With ssh key** `git clone git@github.com:solex2006/SELIProject.git`

**With https** `git clone https://github.com/solex2006/SELIProject.git`
*****
**2. Run the platform locally**

```
cd SELIProject/SELI-Platform/
meteor npm install
mkdir .deploy
mv ~/home/user/Download/settings.json .deploy/
meteor --settings .deploy/settings.json
```
settings.json file
```json
{
  "private": {
    "SMTP_DOMAIN": "smtp.example.com",
    "SMTP_PORT": "25",
    "SMTP_USER" : "smtp.user@example.com",
    "SMTP_USER_PASSWORD": ""
  },
  "public": {
    "METABASE_DOMAIN": "https://metabase.example.com",
    "METABASE_KEY": "******************************************************",
    "BLOCKCHAIN_DOMAIN": "https://blockchain.example.com",
    "USERKEY": "********************************"
  }
}

```

:warning:  **keep running** the meteor service
*****
**3. Settings database**
* Download [database dump]()
- [ ] Follows this steps in Debian 10
https://linuxize.com/post/how-to-install-mongodb-on-debian-10/

In another terminal

```
mongodb -port=3001
  MongoDB shell version: 3.2.11
  connecting to: 127.0.0.1:3001/test
  Server has startup warnings: 
  2020-04-07T11:48:14.669-0300 I STORAGE  [initandlisten] 
  2020-04-07T11:48:14.669-0300 I STORAGE  [initandlisten] ** WARNING: Using the XFS filesystem is strongly 
  recommended with the WiredTiger storage engine
  2020-04-07T11:48:14.669-0300 I STORAGE  [initandlisten] **          See 
  http://dochub.mongodb.org/core/prodnotes-filesystem
meteor:PRIMARY> 
```
check the current databases

```
meteor:PRIMARY> show dbs
  admin          0.000GB
  config         0.000GB
  crowdsourcing  0.000GB
  local          0.004GB
  meteor         0.002GB
```
wipe default meteor database
```
meteor:PRIMARY> use meteor
  switched to db meteor
meteor:PRIMARY> db.dropDatabase()
meteor:PRIMARY> show dbs
  admin          0.000GB
  config         0.000GB
  crowdsourcing  0.000GB
  local          0.004GB
```
In another terminal
```
mongorestore --gzip --archive=.deploy/dump.gz --host=meteor/127.0.0.1:3001
 ...
exit
```
Comeback to terminal where mongo is running.
```
meteor:PRIMARY> show dbs
  *HOW_TO_RESTORE_SELI-Platform  0.000GB //created from dump
  *Seli                          0.001GB // created from dump
  admin                         0.000GB
  config                        0.000GB
  crowdsourcing                 0.000GB
  local                         0.004GB
meteor:PRIMARY> db.copyDatabase("Seli","meteor","localhost:3001")
{
	"note" : "Support for the copydb command has been deprecated. See http://dochub.mongodb.org/core/copydb-clone-deprecation",
	"ok" : 1,
	"operationTime" : Timestamp(1586271570, 10)
}
meteor:PRIMARY> show dbs
  HOW_TO_RESTORE_SELI-Platform  0.000GB 
  Seli                          0.001GB
  admin                         0.000GB
  config                        0.000GB
  crowdsourcing                 0.000GB
  local                         0.004GB
  meteor                        0.000GB // created 
```
*****
**4. Disable email service**

in validateSignUp .js file line 15 change `isValid = validDomain && wellFormed;` by `isValid = true`