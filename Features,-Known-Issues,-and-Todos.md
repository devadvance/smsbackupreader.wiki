# Current Features
* Country code selection. You may have a contact stored one way, but when the SMS comes in, it may have the full international prefix and country code, even if it is from that same country you are in. Entering the country code of your number helps solve some of this problem.
* Separate message threads for each contact.
* "Sent" and "Received" and date/time information for each message.
* Export all conversations as a single text file divided by contact (easy archiving for later reading/printing).
* International support (UTF-8)

# Known Issues
* Issue reading some backup files. Probably due to certain cases of formatting (Such as an email address instead of a number)
* Poorly formatted XML files will cause the program to do nothing when you click load (for example, if "&#0" is in the XML file). This is a null character and shouldn't be there. Working on a way to ignore it

# (Eventual) To-dos
* Country code drop down instead of entering manually
* Read other backups. (Call Log, APN, etc).