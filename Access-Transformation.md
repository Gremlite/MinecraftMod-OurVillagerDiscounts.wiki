# Forge

Forge uses access transformers in the form of JVM method descriptors to update the access rules (public, private etc.) on methods, fields and classes.

You can line them up by navigating to `~/.gradle/caches/forge_gradle/minecraft_repo/versions/{MINECRAFT_VERSION}` and looking at the `server_mappings.txt`, `client_mappings.txt` and `mcp_mappings.tsrg` files with a text editor.

Links
* Forge wiki: https://docs.minecraftforge.net/en/latest/advanced/accesstransformers/
* JVM descriptors: https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-4.html#jvms-4.3
* Community wiki: https://forge.gemwire.uk/wiki/Access_Transformers