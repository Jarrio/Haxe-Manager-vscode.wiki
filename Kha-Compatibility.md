To work with Kha with this extension we use a source. It works with up to date versions of vscode

## Setup

1) Install the git version of Kha using haxelib - (`haxelib git kha https://github.com/Kode/Kha.git`)
2) Open up the command palette in vscode by pressing `F1` and type `Setup Kha`
3) Set the path to the location of the above. You can find this out by typing `haxelib path kha`. Only include the ROOT of the directory
4) You should be able to create projects, debug and release. Default is set to `windows` in the `tasks.json` folder. Change the completion file using the selector provided at the bottom right of vscode where the cog icon is.

## Debuggers

There are 2 options for debuggers currently:
- [Flash Debugger](https://marketplace.visualstudio.com/items?itemName=vshaxe.haxe-debug)
- [Chrome Debugger](https://marketplace.visualstudio.com/items?itemName=msjsdiag.debugger-for-chrome)

To use the flash debugger follow the installation instructions on the extension/git page and add `project.addDefine('fda');` to your `khafile.js` and debug as normal.

To debug using the chrome debugger just install the chrome extension and it should work straight away 