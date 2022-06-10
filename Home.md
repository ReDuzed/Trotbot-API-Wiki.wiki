# Trotbot app and library

## Introduction

Trotbot, or rather the console application and library "twitchbot," is a chat plugins-loader. For some time it coexisted as a GUI application that had a users list chat input but has recently been trimmed down to primarily its bot API purpose. Since Twitch chat's output is readable to IRC, this program connects and interfaces with IRC primarily through interpreting the data and sending chat messages--basically a simple bot.

## More in-depth

For advanced developers that want to do more than write chat command interpreting, this library has a raw data event that accesses every IRC message output. While this may not be a complete Twitch chat interpreter, it enables custom message handling beyond the scope of the chat events provided.

## What is provided

Several events run the entirety of this library and console application. They are: ``ping``, ``join``, ``leave``, ``command``, ``message``, and ``raw``. Accessing these events is done through the ``Chatroom`` class. For example, the command event handler contains things like the ``command message``, ``command itself``, and then the ``full chat message``, ``username``, ``badges`` etc.