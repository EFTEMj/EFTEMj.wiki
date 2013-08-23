# EFTEMj wiki

Welcome to the EFTEMj wiki!

## Introduction

This wiki will provide you additional information to the plugins included in EFTEMj. All plugins are separated into different categories. Here is a List of all categories:

* [[SR-EELS|SR EELS (spatially resolved EELS)]] ([source code](https://github.com/EFTEMj/EFTEMj/tree/master/EFTEMj/src/sr_eels))
* [[Elemental mapping|elemntal_map]] ([source code](https://github.com/EFTEMj/EFTEMj/tree/master/EFTEMj/src/elemental_map))
* [[Drift correction|drift]] ([source code](https://github.com/EFTEMj/EFTEMj/tree/master/EFTEMj/src/drift))
* [[Tools]] ([source code](https://github.com/EFTEMj/EFTEMj/tree/master/EFTEMj/src/tools))
* [[GUI|gui extensions]] ([source code](https://github.com/EFTEMj/EFTEMj/tree/master/EFTEMj/src/gui))

## Main concepts of EFTEMj

### Independent plugins

...

### Graphical user interface

EFTEMj is a package combining several independent ImageJ plugins. That is why each plugin has to provide its own graphical user interface (GUI). The ImageJ class [GenericDialog](http://rsbweb.nih.gov/ij/developer/api/ij/gui/GenericDialog.html) is the first choice to create a GUI for ImageJ plugins. Only a few lines of code are necessary to create a dialog and the usage of [GenericDialog](http://rsbweb.nih.gov/ij/developer/api/ij/gui/GenericDialog.html) guaranties that it is possible to use the plugin from within a macro.

For more details about [GenericDialog](http://rsbweb.nih.gov/ij/developer/api/ij/gui/GenericDialog.html) go to the [[GenericDialog Tutorial]].