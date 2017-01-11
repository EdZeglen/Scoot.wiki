#Scoot.Mail

Introduction
------------

The Scoot.Mail is an **optional extra** (it is not included or required) that provides standard methods for working with and sending E-Mail from Scoot apps. 

Basic Usage
-----------

```javascript

...

var server = "smtp.gmail.com";
var port = 587;
var user = "someone@gmail.com";
var pass = "[somepassword]";

var mcfg = Scoot.Mail.config(server, port, user, pass);

var message = Scoot.Mail.new(mcfg);

message.to = "me@somewhere.com"
message.from = "myapp@somewhere.com"
message.subject = "Hey! Its Email!";
message.htmlbody = "This is the body!"

message.send();

...

```

Config
----

    Scoot.Mail.config(server, port, user, pass)

The idea of Scoot.Mail.**config()** is that you create/instantiate a config object and then create a message object with it. Before you create the message object you can optionally update the config, if the defaults are not what you require. Once the config is set, you create a message object and then you update that message objects properties like *to*, *from*, *subject* and *body* and then just **send()** it. 

Config Properties and their Defaults
------------------------------------

    .sendusing = 2; //NTLM method
    .smtpserver = "mail.nowhere.com"
    .port = 25;
    .authenticate = 1;
    .usessl = true;
    .timeout = 60;
    .username = "empty";
    .password = "empty";

Scoot is actually creating a CDO.Message (https://msdn.microsoft.com/en-us/library/ms526130(v=exchg.10).aspx) object which is why the *.sendusing = 2* default makes sense for most uses. It is rare these days that any mail server would let you forward mail to it without username and password authentication. If are working on an in-house project and a mail server will allow you non-authenticated mail, simply set *.authenticate = 0* and no *username* and *password* will be needed.

New
----

    Scoot.Mail.new(config)

Scoot.Mail.**new()** creates a new message object based on the config provided. Set the basic properties and **.send()** it.

####Sample Usage
```javascript

...
var message = Scoot.Mail.new(mcfg);

message.to = self.mailto();
message.from = self.mailfrom();
message.subject = self.mailsubject();
message.htmlbody = self.mailbody();

message.send();
...

```

GMAIL Caveats
-------------

If you are using gmail and smtp.gmail.com as your mail server. Google may send you a message that you need to turn on access for small apps. You would do this inside your gmail account. Once you do, Scoot will send through gmail without issues.

This may change, but so far as of 2017 its: My Account, Sign-in & security, Connected apps & sites, Allow less secure apps; Turn that ON.



