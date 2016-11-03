You too can write a plugin! The format for plugins is:

    from plugins.base import PluginResponse, Plugin
    import sys

    class <plugin>(Plugin):
 
        def __init__(self, dbconn):
            self.keyword = "<plugin>"
            self.dbconn = dbconn # optional
            self.response = PluginResponse()
            
        def command(self, text):
            # args is currently a list of text arguments, it is anticipated 
            # that soon the first arg will be a user object for ACL
            self.response.setText("whatever")
            return self.response

At the moment, the response text will then be printed to the channel. The plugin response object will at some point be expanded to have status and other support for triggering other builtins, etc.
