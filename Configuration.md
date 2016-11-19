Config file should be stored in a YAML file called conf.yaml in the top level of the git repo. Please never commit your conf.yaml - put it in gitignore. The file should look like this: 

    prefix: "./"
    debug_lvl: 5
    logfile: "bot_log.txt"
    passwd: badpass
    dbname: mydbname
    username: someuser
    owners:
      'me':
        'id': 'myslackid'
    APIKEY: someid
    botname: kenneth
    icon: 'https://avatars.slack-edge.com/2016-05-12/42349083605_6f1c7e1101ff3fb069d3_48.png'
