If you have trouble working with the Jangaroo IDEA Plugin, please consider the following advice.

# Version
Almost everybody should use version **Jangaroo 0.9** and ignore all the other versions available in the Jetbrains IDEA Plugin repository. These will be removed soon.

# Errors after updating

If you see errors or exceptions related to the Jangaroo IDEA Plugin after updating to the latest plugin version or the latest IDEA version, try the following:
* When using **IDEA 12**, it is important to switch off the setting _Use external build_ under Settings/ Project Settings/ Compiler. If this option is set, the Jangaroo compiler is not invoked, because it does not yet implement IDEA's new _external build_ API. Note that this is a project setting, so you have to uncheck this option for every project.
* If you import the whole project from Maven (as recommended), you can safely delete all Jangaroo and EXML facets, all Jangaroo SDKs and all IDEA "artifacts". After re-import, all needed items will re-appear and then should work.

# Changes in IDEA are not visible in the browser

One of the most frequent problems with the Jangaroo IDEA Plugin is the impression that _Make project_ does not compile the ActionScript or EXML sources to JavaScript. To avoid this problem, consider the following issues:
* Clear the browser cache or tell your web server to deliver the JavaScript files under `joo/classes` with the well-known don't-cache headers.
* If using Jetty under Windows, make sure the option `useFileMappedBuffers` is set to `false`. This can be set in the `web.xml` or in a custom `webdefaults.xml`, where the latter has to be configured in your project's `pom.xml`. If Jetty locks the files, they cannot be updated while Jetty runs.
* Make sure to invoke your application using `#joo.debug` in the hash part of the URL, because the Jangaroo IDEA Plugin only updates the single JavaScript files, not the concatenated `*.classes.js` file which is loaded in non-debug mode.
* If you are working with Maven, re-import the Maven project. If that does not help, try the steps given in section "Errors after updating".
* There may be a problem with IDEA's compiler caches. Use _Rebuild project_ instead. For larger projects, this takes a while, but you only have to do this once. When the turn-around works again, you can continue to use _Make project_, which is very fast.
* When working with Jangaroo 1 and multiple modules, the generated JavaScript files are written to the module's output directory, and the "Jangaroo packaging output" of that module is added to IDEA's "exploded" web application artifact. The _Build on make_ option has to be checked for that artifact. When importing from Maven, the Jangaroo IDEA Plugin takes care of this setup, but without Maven, you have to do this step manually.
* When using Jangaroo 2, JavaScript files from other modules than the web application are deployed as JARs in `WEB-INF/lib`, containing static web resources under the Servlet 3 standard path `META-INF/resources`. Thus, to make incremental build from IDEA work with Jangaroo 2, you need to provide a list of all module resource output directories to Jetty or Tomcat, into which the Jangaroo IDEA Plugin generates the JavaScript files. By default, such directories are named `<module>/target/classes/META-INF/resources`.
