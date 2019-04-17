# Using CommLCD NEWGAL Engine and Comm IAL Engine

_How to define external stubs to implement your CommLCD engine and Comm IAL engine outside MiniGUI Core._

## Introduction

Since MiniGUI 3.2.2, you can use MiniGUI's built-in CommLCD NEWGAL engine
and Comm IAL engine to support your video output device and input device.

By using these two engines, you do not need to change the source code of
MiniGUI core. Instead, you implement the engines outside the MiniGUI core
by defining some external functions.

In this document, we describe the usage and the interfaces about these
two engines.

## Key Points

* Use MiniGUI 3.2.2 or later.
* Enable the engines when configuring MiniGUI: `--enable-videocommlcd` and `--enable-commial`).
* Implement the external stubs in your app side (`#include <minigui/exstubs.h>`).
* Specify `gal_engine=commlcd` and `ial_engine=comm` in your runtime configuration.
* Sample code: [`commlcd` in `mg-samples`](https://github.com/VincentWei/mg-samples/tree/master/commlcd)

## 

TBC
