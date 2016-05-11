# Plugins
If you've just started using Vim, you'll notice that it doesn't have the nifty features of IDEs like Eclipse, for example. You might think that Vim sucks in comparison, and you'd be right. Vim is *terrible* out of the box for long-term projects. But, that's part of Vim by design. It's just a text editor, and it provides the minimum functionality that it needs to fulfill its paradigm.

Thankfully, Vim also has a built-in scripting language called vimscript - or viml. Vimscript can be used to write sophisticated plugins that perform the type of functionality that you normally see in IDEs. This includes, but is not limited to:

* Code completion
* File system navigation
* Syntax checking
* Integration with Github
* Note taking
* And many more features...

# Plugin Management
A plugin consists of viml files that are located in various directories inside ~/.vim. Here's a list of some plugin directories:

* ~/.vim/plugin/ - viml files that are run whenever you start vim
* ~/.vim/after/ - viml files that are run after those in ~/.vim/plugin
* ~/.vim/doc - documentation for plugins
* Several other "hook" folders that play various roles

The oldschool way to install plugins was to literally copy their files to the appropriate folders. Thankfully, there's a tool to do this automatically for us! Enter [Vundle](https://github.com/VundleVim/Vundle.vim).

Vundle is a plugin manager, meaning that it automatically finds the plugins you need and drops their files in the correct location. Vundle actually puts each plugin in its own directory under `~/.vim/bundle`. But, how does Vim find all the appropriate directories to run the code for each plugin? Didn't we just establish the meaning of directories like `~/.vim/plugin` and `~/.vim/after`? Vim can actually be configured to look for plugins in other locations, *besides* `~/.vim`. In particular, Vim inspects the `runtimepath` variable to see which directories to look in, and in which order to do so. To see your `runtimepath` variable for yourself, run the following command in Vim:

    :echo &runtimepath

Whenever Vundle installs a package in a subdirectory of `~/.vim/bundle`, it adds that package's directory to the `runtimepath`. Hence, Vim can correctly locate and run the code associated with each plugin. Okay, but how do we *use* Vundle? The basic usage is to place a line like this into your vimrc file for each plugin that you need:

    Plugin 'scrooloose/syntastic'

The `scrooloose/syntastic` part corresponds to the github repo where this plugin is located. Then, restart Vim and run the following command:

    :PluginInstall

This command causes Vundle to automatically pull the files from `https://github.com/scrooloose/syntastic` into your `~/.vim/bundle` directory. When you next run Vim, Vundle modifies your `runtimepath` to include the root directory for each plugin.

Note: There's another widely-used package manager called Pathogen. Use Vundle or Pathogen, but NOT both. Sometimes, plugins instruct you to install them with Pathogen, and not Vundle. If you're using Vundle (which I personally recommend), you should *ignore such instructions*. You can simply install the packages as I have specified above.

# But... why bother with plugins? Why not just use an IDE?
Three reasons:

1. Performance: While IDEs can be packed with useful features, they're often extremely heavyweight. With Vim, you only install the plugins that you personally need.

2. Multiple programming languages: With the proper setup, Vim becomes a Swiss army knife for working in multiple languages. With my setup, I can open up C, Python, or Java code, and be certain that Vim will adapt to the language - because I configured it to do so. If, for example, you want to work on a Python project in Eclipse, you probably need to install a Python plugin anyway - which brings us back to the need for plugins and plugin management. And trust me, it's far easier to maintain plugins in Vim than in Eclipse.

3. Working remotely: you can't write code on a remote server with an IDE. Technically, you can use X-forwarding, but this is slow and laggy and generally a really terrible idea. With a well-configured Vim setup, you can have all your plugins installed on the remote server with one shell script within minutes.