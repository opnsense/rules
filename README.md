# OPNsense Suricata Application Detection

## Welcome to the OPNsense IDS/IPS Application Detection rules!

If you are searching for an easy way to block specific applications like YouTube or Netflix this is the right resource for you.

We have categorized the rules in six categories:

```
file-transfer (file sharing in general)
media-streaming (streaming, like youtube or shoutcast)
social-media (facebook, twitter)
messaging (whatsapp, signal)
mail (gmail, yahoo mail, mail.ru)
adult
```

To add more applications to the ruleset please fork this repository and only edit the .lst files.
The content of the files (e.g. messaging.lst) look like this:

```
Google_Chat messaging chat.google.com
```

There is first the name of the application (if more words extend with underscore),
then the category which must always be the same for each file, and then the URL to block.

If one application uses more than one URL like DropBox, you can add as many lines as you
want but be sure to leave the name always the same!

Order is most important for editing .lst files. Always append new rules at the end,
a sorting is not possible since our rule generator ([surigen](https://github.com/sopex/surigen)) counts the rules always one up.
This would mix up your existing configuration. To retire an existing entry without shifting SIDs, comment it out like this:

```
# DEPRECATED: Google_Chat messaging chat.google.com
```

Feel free to add new applications and rules to our ruleset!
