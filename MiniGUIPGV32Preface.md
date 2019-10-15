# Preface


MiniGUI is a mature cross-platform windowing system and a GUI (Graphics User Interface) support system for embedded systems and smart IoT devices. MiniGUI aims to provide a fast, stable, full-featured, and cross-platform windowing and GUI support system, which is especially fit for embedded systems or smart IoT devices based-on Linux/uClinux, eCos, and other traditional RTOSes, such as VxWorks, ThreadX, Nucleus, pSOS, uC/OS-II, and OSE.

At present, the latest stable version of MiniGUI is 3.2. This handbook is the programming guide for the MiniGUI version 3.2, which describes how to develop applications based on MiniGUI core and the following MiniGUI components:

- mGUtils: This component contains miscellaneous utilities like ColorSelectionDialogBox, FileOpenDialogBox, and so on.

- mGPlus: This component provides support for vector graphics functions like path, gradient, anti-aliase stretch, and color combination.

- mGEff: This component provides an animation framework for MiniGUI app. It also provides some popular UI/UE special effects.

- mGNCS: This component provides a new control set for MiniGUI app, and a new framework for MiniGUI apps as well. By using mGNCS, you can use miniStudio to develop MiniGUI app in WYSIWYG way.

This handbook is a complete guide on MiniGUI 3.2 programming, which describes the foundation knowledge of MiniGUI 3.2 programming and various programming methods and skills, and detailed describes the main API functions. Though the handbook tries to detailed describe various aspects of MiniGUI programming, it is not a complete reference manual about MiniGUI APIs; please refer to MiniGUI API Reference for relevant information.

## Related Documents

The documents related to this guide:

- [[http://www.minigui.com/docs/MiniGUITechWhitePaper-3.2.pdf][Technology White Paper (PDF)]] - The goals, features, advantages, and road map of MiniGUI V3.2.
- [[http://www.minigui.com/docs/MINIGUI-DATASHEET-3.2.pdf][Datasheet (PDF)]] - The feature list of MiniGUI V3.2.
- [[MiniGUIUserManualV32][User Manual]] - How to configure, install, and run MiniGUI V3.2.
- [[MiniGUIReleaseNotesV32][Release Notes]] - Release notes of the official MiniGUI V3.2 releases.

- API References:
      * [[http://www.minigui.com/api_ref/minigui-3.2.0/procs/index.html][MiniGUI 3.2 API Reference (MiniGUI-Processes mode)]] - The API reference for MiniGUI V3.2 multi-process runmode.
      * [[http://www.minigui.com/api_ref/minigui-3.2.0/ths/index.html][MiniGUI 3.2 API Reference (MiniGUI-Threads mode)]] - The API reference for MiniGUI V3.2 multi-thread runmode.
      * [[http://www.minigui.com/api_ref/minigui-3.2.0/sa/index.html][MiniGUI 3.2 API Reference (MiniGUI-Standalone mode)]] - The API reference for MiniGUI V3.2 standalone runmode.
      * [[http://www.minigui.com/api_ref/mgutils-1.2.0/procs/index.html][mGUtils 1.2 API Reference]] - The API reference for mGUtils V1.2.
      * [[http://www.minigui.com/api_ref/mgplus-1.4.0/procs/index.html][mGPlus 1.4 API Reference]] - The API reference for mGUtils V1.4.
      * [[http://www.minigui.com/api_ref/mgeff-1.4.0/procs/index.html][mGEff 1.2 API Reference]] - The API reference for mGEff V1.2.
      * [[http://www.minigui.com/api_ref/mgncs-1.2.0/procs/index.html][mGNCS 1.2 API Reference]] - The API reference for mGNCS V1.2.

## Organization of this Guide

Except this preface, this text is divided into four parts with thirty-nine chapters in total:

- Part I: Foundation of MiniGUI Programming. We describe the foundation concepts of MiniGUI programming in this part.
      * [[MiniGUIPGV32Part1Chapter01][Beginning MiniGUI Programming]]
      * [[MiniGUIPGV32Part1Chapter02][Window and Message]]
      * [[MiniGUIPGV32Part1Chapter03][Foundation of Dialog Box Programming]]
      * [[MiniGUIPGV32Part1Chapter04][Foundation of Control Programming]]
      * [[MiniGUIPGV32Part1Chapter05][Advanced Programming of Control]]
      * [[MiniGUIPGV32Part1Chapter06][Menu]]
      * [[MiniGUIPGV32Part1Chapter07][Scrollbar]]
      * [[MiniGUIPGV32Part1Chapter08][Keyboard and Mouse]]
      * [[MiniGUIPGV32Part1Chapter09][Icon, Cursor, and Caret]]
      * [[MiniGUIPGV32Part1Chapter10][Look-and-feel and UI effects]]
      * [[MiniGUIPGV32Part1Chapter11][Other Programming Topics]]
      * [[MiniGUIPGV32Part1Chapter12][Using mGUtils]]

- Part II: Using mGNCS. We describe the concepts and the use of main APIs of mGNCS in this part.
      * [[MiniGUIPGV32Part2Chapter01][Brief Introduction to mGNCS]]
      * [[MiniGUIPGV32Part2Chapter02][Getting Started]]
      * [[MiniGUIPGV32Part2Chapter03][Renderer and Resources Management]]
      * [[MiniGUIPGV32Part2Chapter04][Foundation Class]]
      * [[MiniGUIPGV32Part2Chapter05][Static Box Series Control Class ]]
      * [[MiniGUIPGV32Part2Chapter06][Button Series Control Class]]
      * [[MiniGUIPGV32Part2Chapter07][Panel and Its Derived Class]]
      * [[MiniGUIPGV32Part2Chapter08][Container and Its Derived Class]]
      * [[MiniGUIPGV32Part2Chapter09][Slider Series Control Class]]
      * [[MiniGUIPGV32Part2Chapter10][Spinner Series Control Class]]
      * [[MiniGUIPGV32Part2Chapter11][Progress Bar Control Class]]
      * [[MiniGUIPGV32Part2Chapter12][Property Sheet Control Class]]
      * [[MiniGUIPGV32Part2Chapter13][Edit Box Series Control Class]]
      * [[MiniGUIPGV32Part2Chapter14][Animation Control Class]]
      * [[MiniGUIPGV32Part2Chapter15][Other Advanced Control Class]]
      * [[MiniGUIPGV32Part2Chapter16][Invisible Control Class]]
      * [[MiniGUIPGV32Part2Chapter17][Other Class]]

- Part III: MiniGUI Graphics Programming. We describe the use and concepts of MiniGUI graphics related APIs in this part.
      * [[MiniGUIPGV32Part3Chapter01][Graphics Device Interfaces]]
      * [[MiniGUIPGV32Part3Chapter02][Handling and Rendering of Text]]
      * [[MiniGUIPGV32Part3Chapter03][Advanced GDI Functions]]
      * [[MiniGUIPGV32Part3Chapter04][Using mGPlus for Vector Graphics]]
- Part IV: Visual Effects and Animations. We describe how to program for visual effects and animations in this part.
      * [[MiniGUIPGV32Part4Chapter01][Using mGEff for Visual Effects and Animations]]
      * [[MiniGUIPGV32Part4Chapter02][Using mGNCS4Touch]]
      * [[MiniGUIPGV32Part4Chapter03][Using OpenGL ES and/or OpenVG with MiniGUI]]

- Part V: MiniGUI Advanced Programming Topics. We describe the concepts of MiniGUI-Processes related advanced programming and the development of customizing GAL and IAL engine in this part.
      * [[MiniGUIPGV32Part5Chapter01][Inter-Process Communication and Asynchronous Event Process]]
      * [[MiniGUIPGV32Part5Chapter02][Developing Customized MiniGUI-Processes Server Program]]
      * [[MiniGUIPGV32Part5Chapter03][GAL and IAL Engines]]
      * [[MiniGUIPGV32Part5Chapter04][Universal Startup API for RTOSes]]

- Part VI: Using MiniGUI Inherent Controsl. We describe the use of various controls provided by MiniGUI core in this part.
      * [[MiniGUIPGV32Part6Chapter01][Static Control]]
      * [[MiniGUIPGV32Part6Chapter02][Button Control]]
      * [[MiniGUIPGV32Part6Chapter03][List Box Control]]
      * [[MiniGUIPGV32Part6Chapter04][Edit Box Control]]
      * [[MiniGUIPGV32Part6Chapter05][Combo Box Control]]
      * [[MiniGUIPGV32Part6Chapter06][Menu Button Control]]
      * [[MiniGUIPGV32Part6Chapter07][Progress Bar Control]]
      * [[MiniGUIPGV32Part6Chapter08][Track Bar Control]]
      * [[MiniGUIPGV32Part6Chapter09][Toolbar Control]]
      * [[MiniGUIPGV32Part6Chapter10][Property Sheet Control]]
      * [[MiniGUIPGV32Part6Chapter11][Scroll Window Control]]
      * [[MiniGUIPGV32Part6Chapter12][Scroll View Control]]
      * [[MiniGUIPGV32Part6Chapter13][Tree View Control]]
      * [[MiniGUIPGV32Part6Chapter14][List View Control]]
      * [[MiniGUIPGV32Part6Chapter15][Month Calendar Control]]
      * [[MiniGUIPGV32Part6Chapter16][Spin Box Control]]
      * [[MiniGUIPGV32Part6Chapter17][Cool Bar Control]]
      * [[MiniGUIPGV32Part6Chapter18][Animation Control]]
      * [[MiniGUIPGV32Part6Chapter19][GridView Control]]
      * [[MiniGUIPGV32Part6Chapter20][IconView Control]]
      * [[MiniGUIPGV32Part6Chapter21][Independent Scrollbar Control]]

- Appendix: Specifications for MiniGUI Developers. We provide some information for MiniGUI developers in this appendix.
      * [[MiniGUIPGV32AppendixA][Code Style and Project Specification]]
      * [[MiniGUIPGV32AppendixB][Specification for the Picture Resources Used by mGNCS Skin Renderer]]
      * [[MiniGUIPGV32AppendixD][Specification for the mGNCS-compliant Widget Components]]

## Obtaining Samples of the Guide

We organize the sample programs in this guide into a complete Autoconf/Automake project package called mg-samples. You can download this source tarball from the download zone of MiniGUI website:

http://www.minigui.com/en/download

## Compiling and Running Environment of the Samples

This guide assumes that you run MiniGUI 3.2 on Linux operating system. Therefore, some samples are described on the assumption that you are using Linux and GNU toolchain. However, most of the samples in this guide can run on other operating systems. 

## Copyright and Licensing

FMSoft releases the sample code (mg-samples) under Apache 2.0 license. The original text of Apache 2.0 license can be obtained by following means:

- LICENSE file in mg-samples software packages
- http://www.apache.org/licenses/LICENSE-2.0.html

----

*Next* [[MiniGUIPGV32Part1Chapter01][Beginning MiniGUI Programming]]

[[MiniGUIProgGuideV32][Contents]]


## Comments

