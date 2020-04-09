Welcome to *FishDots*!

## What is Fishdots?

A fish shell [dotfile](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory#Unix_and_Unix-like_environments) and plugin framework. It started out as a simple system to load dotfiles, but over time it has morphed into a system based around plugins that allows unlimited extensibility.

What you get with the [core framework](https://github.com/aabs/fishdots) is a structured way of loading config files and plugins. Find out more about the loader [here](https://github.com/aabs/fishdots/wiki/How-config-files-are-loaded).

### Contents

* [Getting Started](https://github.com/aabs/fishdots/wiki/Getting-started)
* [Using fishdots](https://github.com/aabs/fishdots/wiki/Using-fishdots)
* [Handling dotfiles](https://github.com/aabs/fishdots/wiki/Handling-dotfiles)
* [Plugins](https://github.com/aabs/fishdots/wiki/plug-ins)
* [Machine specific configurations](https://github.com/aabs/fishdots/wiki/Machine-specific-configurations)
* [How config files are loaded](https://github.com/aabs/fishdots/wiki/How-config-files-are-loaded)
* [Creating your own plug in](https://github.com/aabs/fishdots/wiki/Creating-your-own-plug-in)
* [Creating commands](https://github.com/aabs/fishdots/wiki/Creating-commands)
* [Standard environment variables](https://github.com/aabs/fishdots/wiki/Standard-environment-variables)
* [Standard utility functions](https://github.com/aabs/fishdots/wiki/Standard-utility-functions)

## What can I do with it?

As a loader framework, there's not much you can do with fishdots on its own, but FD is designed to be extended, see the section on the loader to see how you can extend it easily. There are a few standard plugins that might get you started:

<div style=""float:left>

* checklist
* clipboard
* crm
* devdirs
* fd idea
* git
* k8s
* kafka
* kops
* lob

</div>
<div style=""float:left>

* checklist
* clipboard
* crm
* devdirs
* fd idea
* git
* k8s
* kafka
* kops
* lob

</div>


<table style="width:100%; border: 0px">
<tr>
<td style="vertical-align: top; ">

* checklist
* clipboard
* crm
* devdirs
* fd idea
* git
* k8s
* kafka
* kops
* lob

</td>
<td style="vertical-align: top; ">

* nixos
* notes
* problem
* projects
* sparql
* tech
* timekeeping
* tmux
* todo
* transcript

</td>
</tr>
<table>

to see a list of plugin git URLs, so you can create your own bulk plugin loader spec, see the [plugins](https://github.com/aabs/fishdots/wiki/Plug-ins) page.

## How do I make it my own?

## What plugins are available?

Under the hood, it uses of [fish shell's](https://fishshell.com/) eventing mechanism to allow extensibility to events, and many key pieces of functionality are scheduled through events. That means you can hook into those events to provide your own additional functionality. For example, it use it to keep transcripts of what I do, or to push events through to IFTTT to allow easy CLI tweeting.

## Installation

[![asciicast](https://asciinema.org/a/317693.svg)](https://asciinema.org/a/317693)

