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

The oldschool way to install plugins was to literally copy their files to the appropriate folders. Thankfully, there's a tool to do this automatically for us! Enter [vundle](https://github.com/VundleVim/Vundle.vim).


# But... why bother with plugins? Why not just use an IDE?
Three reasons:

1. Performance: While IDEs can be packed with useful features, they're often extremely heavyweight. With Vim, you only install the plugins that you personally need.

2. Multiple programming languages: With the proper setup, Vim becomes a Swiss army knife for working in multiple languages. With my setup, I can open up C, Python, or Java code, and be certain that Vim will adapt to the language - because I configured it to do so. If, for example, you want to work on a Python project in Eclipse, you probably need to install a Python plugin anyway - which brings us back to the need for plugins and plugin management. And trust me, it's far easier to maintain plugins in Vim than in Eclipse.

3. Working remotely: you can't write code on a remote server with an IDE. Technically, you can use X-forwarding, but this is slow and laggy and generally a really terrible idea. With a well-configured Vim setup, you can have all your plugins installed on the remote server with one shell script within minutes.