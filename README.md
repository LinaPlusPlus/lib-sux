# The Love2D Static UX Library 
this is a UX library that compiles itself at runtime

## Design Goals
Extensability! 

## example code (written in indev version, this may change)
```lua
local Frame = require "libsux.frame";
local Manager = require "libsux.manager";

require "libsux_elements.basic";
require "libsux_elements.debug";

Manager.install();

local frame = Frame.new();

frame:add("basic.background");
frame:add("basic.background_border");

local textbox = frame:add("basic.textbox",10,10,50,50);
frame:setStatic(textbox,"text","Welcome traveler!");

frame.fullscreen = true;
frame.position = {0,0,50,50};
Manager.add(frame);
```
