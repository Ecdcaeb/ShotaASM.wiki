`IScriptLocator` is an api to locate scripts.

It is a service.

See [`IScriptLocator`](https://github.com/Ecdcaeb/ShotaASM/blob/main/src/main/java/mods/Hileb/shotaasm/api/IScriptLocator.java)

`getScripts` would be called after the setup of ShotaASM immediately.

## ShotaScriptLocator

There is a buildin ScriptLocator, [ShotaScriptLocator](https://github.com/Ecdcaeb/ShotaASM/blob/main/src/main/java/mods/Hileb/shotaasm/impl/ShotaScriptLocator.java), providing the scripts from the files at `/shotaasm`.

## [ShotaRMLLocator](https://github.com/Ecdcaeb/ShotaASM/blob/main/src/main/java/mods/Hileb/shotaasm/impl/rml/ShotaRMLLocator.java)

It is for [ResourceModLoader](https://ecdcaeb.github.io/ResourceModLoader/). Provide a module `shotaasm:shotaasm`. The files under the module would be located.