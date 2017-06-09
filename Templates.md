## Activating a template

To activate a template it's quite easy. The extension monitors when you create a new file and will prompt you for the template after you've created the file.

![Automatically creating a class](https://github.com/Jarrio/Haxe-Manager/blob/master/images/wiki/features/templates/CreateAClass.gif)

The type of classes it will suggest in the picker will be determined by the `projectType` which is defaulted to `Haxe` to offer basic template types: Class, Typedef, Abstract, Interface and Enum. This setting can be overridden on a per project basis by changing the setting `hxmanager.projectType` in the workspace `settings.json` file.

## Available:

* Haxe
* Flixel


### Make changes to the provided templates

When vscode updates extensions it will overwrite any changes made within the directory. So if you had custom templates or particular styles you want to use. Use the setting `hxmanager.templatePath` provided to define your own location.

1.  Copy the folder at `C:\Users\**User**\.vscode\extensions\jarrio.hxmanager-0.3.3\templates` to any path you like
2.  Go to `File` -> `Preferences` -> `Settings`
3.  Set `hxmanager.templatePath` to the path you copied the templates to 

