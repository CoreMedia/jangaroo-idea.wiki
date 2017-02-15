h1. Jangaroo IDEA Plugin Wiki

!>https://github.com/CoreMedia/jangaroo-tools/wiki/site/img/jooley.png(Jooley)!

Welcome to the Jangaroo IDEA Plugin Wiki. Here, you find all information about the IDEA Plugin dedicated to integrating [[Jangaroo|http://www.jangaroo.net]] into IntelliJ IDEA.

[[IntelliJ IDEA|http://www.jetbrains.com/idea/]] is an IDE by JetBrains that started as a Java IDE, but in the meantime [[supports many other languages|http://www.jetbrains.com/idea/webhelp/supported-languages.html]], among them AS3. [[IDEA Ultimate Edition|http://www.jetbrains.com/idea/index.html#ultimate]] offers many convenient features you need for Jangaroo development:
* AS3 language support
* Maven integration
* JavaScript debugging (Firefox and Chrome)

We have created dedicated Jangaroo IDEA plugins to complement Jangaroo support in IDEA. Because of these plugins, IDEA is currently the recommended choice for professional Jangaroo development.

Note that AS3 and extended Maven support are only available in IDEA's commercial Ultimate Edition, _not_ in the free Community Edition. However, you can download a 30 days trial version of Ultimate Edition, purchase it, or contribute to Jangaroo and, upon request, share the free license JetBrains has kindly donated to the Jangaroo project for Open Source development.

h2. Jangaroo Tools Overview

Jangaroo Tools currently consist of two main aspects:
* ActionScript-to-JavaScript compilation
* Ext AS / EXML-to-ActionScript compilation

The first aspect can be combined with the JooFlash library to port Flash applications to HTML5.
The second aspect is an approach to develop Ext JS applications in ActionScript and XML.

While we used to provide a separate IDEA plugin for Ext AS development, we later decided to combine both aspects into a single plugin. This makes installation easier for Ext AS developers and does no harm to "pure" Jangaroo developers, as they just do not use the additional Ext AS features. However, we still document the common features and the additional Ext AS features separately:

* [[Developing Jangaroo Applications with IntelliJ IDEA]]
* [[Developing Ext AS Applications with IntelliJ IDEA]]

h2. Outdated Jangaroo IDEA Plugins

There now is one consolidated plugin in the JetBrains Plugin Repository called "*Jangaroo 0.9*":http://plugins.intellij.net/plugin/?idea&id=6465 that can be used to work with any 0.9.x, 1.0.x, and 2.0.x Jangaroo Tools release.

CoreMedia customers who still use older versions (CM6 / Studio 1.x) can access an "archive of all available Jangaroo IDEA plugins":https://releases.coremedia.com/jangaroo/overview/archive.html.

*Important:* Please _uninstall_ all outdated Jangaroo and EXML IDEA plugins before installing "Jangaroo 0.9".

h2. Release Notes

See [[Release-Notes]].