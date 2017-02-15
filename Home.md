#Welcome to the LangFileSanitizer wiki!

#What is it?
LangFileSanitizer is a tool developed for minecraft modding, Specifically the sanitization of language localization files.
The basic principal the program runs by is say you have modified your en_US lang file and added some entries or removed some, if you have a heap of localization files it can be a pain to carry them across to all your lang files, LangFileSanitizer takes your en_US lang file as a template and re-orders, adds and removes, missing / invalid lang entries from your other language files whilst preserving comments and spaces across all files.


#Usage:
```
--lang Specifies the relative directory to find lang files. Can be an absolute path.
--out  Specifies the relative directory to place sanitized files. Can be an absolute path.
--remap  Specifies the relative directory to find a remapping file. Can be an absolute path. Can be null.
```
Example:
```
java -jar LangFileSanitizer.jar --lang lang --out out --remap remap.cfg
```

#Remapping
LangFileSanitizer allows you to remap specific keys based on a remap.cfg file.
Note, The remapper will apply to all lang files including the template.

Syntax:
```
some.random.old.key=some.randon.new.key
```