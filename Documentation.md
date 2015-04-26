# Documentation
### How to add your language!
1. Follow this path: [Molly/extension/_locales/](https://github.com/NickWue/Molly/tree/master/extension/_locales)
2. create a new folder with the [iso639-1 - Code ](http://www.loc.gov/standards/iso639-2/php/code_list.php) as the name.
3. Copy another "messages.json" file into this folder, which you want to translate. The best choice would be the english one, because this will be up to date. You can found it here: [Molly/extension/_locales/en/messages.json]([Molly/extension/_locales/en](https://github.com/NickWue/Molly/tree/master/extension/_locales/en/messages.json)
4. Now open this file, and translate the strings into your language. If you are not sure what some strings should mean, feel free to ask me! 

### Add your favorite information
Ok, this will be more tricky than adding your own language, because you need to have JavaScript Skills. 
1. Open the [Commands.js - File](https://github.com/NickWue/Molly/blob/master/extension/ressourcen/js/commands.js)
2. It would be the best to copy a command, and then add your own code.
3. The Constructor have to look like this:
`this.constructor(name,icon,startdirclty,regulary,permission,origin,hasrefresh,params);`
name will be the name of your command. So it would be the best to use the getmsg("string") function to make your information multilanuage. Add your information's name at least in the english language file.
Icon should be the name of the icon. 
Start Direclty is a boolean, which contains, if a command should load directly if the user enter it, or if false just when user press enter.
Regulary (boolean) contains, if the card can be init at the watchlist.
Permission / Origin have to contain the permission / origin the card needs. If it needs one, you have to add them to the "optional_permission" in the manifestion.
Params (Multidimensional Array) contains the parameters your command needs. it's like ['type','how it should be called'] and type have to be -> url/suche/city/term, because then Molly knows how to detect it.