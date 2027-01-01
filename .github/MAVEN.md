# Maven publication

This public repository contains Java 21 library modules, not installable server plugins. Coordinates: `it.eblcraft.mrliamapi:commons:1.0.1`, `it.eblcraft.mrliamapi:spigot:1.0.1`, `it.eblcraft.mrliamapi:velocity:1.0.1`. The parent is `it.eblcraft.mrliamapi:mrliamapi:1.0.1`. Platform modules depend on commons. Existing `net.mrliam2614.mrliamapi` artifacts are not overwritten. Java package names are unchanged.

The public source is never executed on the EBL Maven runner. A reviewed, fixed commit is built on GitHub-hosted Linux through the private EBLPluginTemplate publication workflow, and only the validated parent POM and library JARs/POMs reach the isolated publisher. No private credentials or self-hosted runner access in this public repository. For future releases increment the version consistently and update the pinned commit in EBLPluginTemplate through review. Compile locally with `mvn -B -DskipTests clean install`.
