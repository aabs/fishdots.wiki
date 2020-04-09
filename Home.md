Welcome to *FishDots*!

## What is Fishdots?

A fish shell [dotfile](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory#Unix_and_Unix-like_environments) and plugin framework. Initially a simple system to load dotfiles; over time it has morphed into a well-structured system based around plugins allowing unlimited and easy extensibility.  Follow the links below to see just how easy it is to use and extend.

What you get with the [core framework](https://github.com/aabs/fishdots) is a structured way of loading config files and plugins. Find out more about the loader [here](https://github.com/aabs/fishdots/wiki/How-config-files-are-loaded).

### Links and Guides

* [Getting Started](https://github.com/aabs/fishdots/wiki/Getting-started)
* [Using fishdots](https://github.com/aabs/fishdots/wiki/Using-fishdots)
* [Handling dotfiles](https://github.com/aabs/fishdots/wiki/Handling-dotfiles)
* [Installing and Managing Plugins](https://github.com/aabs/fishdots/wiki/Installing-and-Managing-Plugins)
* [Plugins](https://github.com/aabs/fishdots/wiki/plug-ins)
* [Machine specific configurations](https://github.com/aabs/fishdots/wiki/Machine-specific-configurations)
* [How config files are loaded](https://github.com/aabs/fishdots/wiki/How-config-files-are-loaded)
* [Creating your own plug in](https://github.com/aabs/fishdots/wiki/Creating-your-own-plug-in)
* [Creating commands](https://github.com/aabs/fishdots/wiki/Creating-commands)
* [Standard environment variables](https://github.com/aabs/fishdots/wiki/Standard-environment-variables)
* [Standard utility functions](https://github.com/aabs/fishdots/wiki/Standard-utility-functions)

## Installation

Installation is really easy.  Just run this on the command line.  Make sure you have [fish shell](https://fishshell.com/) installed first.

```shell
curl -skLq bit.ly/fishdots_install | fish
```

Here's what happens when you install FD and pull down your plugins.

[![asciicast](https://asciinema.org/a/317693.svg)](https://asciinema.org/a/317693)


## What can I do with it?

As a loader framework, there's not much you can do with fishdots on its own, but FD is designed to be extended, see the section on the loader to see how you can extend it easily. There are a few standard plugins that might get you started:

<table style="border: 0px">
<tr>
<td style="width: 25%">

* checklist
* clipboard
* crm
* devdirs
* git

</td>
<td style="width: 25%">

* idea
* k8s
* kafka
* kops
* lob

</td>
<td style="width: 25%">

* nixos
* notes
* problem
* projects
* sparql

</td>
<td style="width: 25%">

* tech
* timekeeping
* tmux
* todo
* transcript

</td>
</tr>
</table>

to see a list of plugin git URLs, so you can create your own bulk plugin loader spec, see the [plugins](https://github.com/aabs/fishdots/wiki/Plug-ins) page.

## How do I make it my own?

I recommend that you start by:

2. Create a [plugin loader spec](https://github.com/aabs/fishdots/wiki/Loading-Plugins.md) to bring down all of your favourite plugins
1. Create a [local config file](https://github.com/aabs/fishdots/wiki/Machine-specific-configurations)
2. Create your own repo of symlinks and dotfiles, then hook them up to the local config file
3. [Create](https://github.com/aabs/fishdots/wiki/Creating-your-own-plug-in) a plugin to simplify your workflow, and use a  [command](https://github.com/aabs/fishdots/wiki/Creating-commands) to make it nice to learn

