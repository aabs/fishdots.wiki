Welcome to the FishDots!

# fishdots

A fish shell [dotfile](https://en.wikipedia.org/wiki/Hidden_file_and_hidden_directory#Unix_and_Unix-like_environments) and plugin framework.  It started out as a simple system to load dotfiles, but over time it has morphed into a system based around plugins that allows unlimited extensibility.

Under the hood, it makes use of [fish shell's](https://fishshell.com/) eventing mechanism to allow extensibility to events, and many key pieces of functionality are scheduled through events.  That means you can hook into those events to provide your own additional functionality.  For example, it use it to keep transcripts of what I do, or to push events through to IFTTT to allow easy CLI tweeting.

[![asciicast](https://asciinema.org/a/317693.svg)](https://asciinema.org/a/317693)


[Getting Started](https://github.com/aabs/fishdots/wiki/Getting-started)