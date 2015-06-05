你很可能想在开发中用上 virtualenv，如果你有生产环境的 shell 权限，你同样会乐于在生产环境中使用它。

如果你在 Mac OS X 或 Linux 下，下面两条命令可能会适用:

`$ sudo easy_install virtualenv`

或更好的:

`$ sudo pip install virtualenv`

virtualenv 安装完毕后，你可以立即打开 shell 然后创建你自己的环境。我通常创建一个项目文件夹，并在其下创建一个 venv 文件夹
```
$ mkdir myproject
$ cd myproject
$ virtualenv venv
New python executable in venv/bin/python
Installing distribute............done.
```

现在，无论何时你想在某个项目上工作，只需要激活相应的环境。在 OS X 和 Linux 上，执行如下操作:

`$ . venv/bin/activate`

下面的操作适用 Windows:

`$ venv\scripts\activate`

