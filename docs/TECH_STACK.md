# Technology baseline

Gradle properties select Minecraft 26.1.2, Fabric Loader 0.20.1, Fabric API 0.155.3+26.1.2 and Loom **1.19-SNAPSHOT**. The brief reports Loom 1.19.6. Resolved plugin identity remains unverified. A moving snapshot creates a reproducibility risk. Capture the actual resolved coordinate before proposing a pin.

The wrapper selects Gradle 9.8.2. The build sets source, target and compiler release to Java 25. Windows 11, IntelliJ IDEA, Eclipse Temurin and a successful build are owner-reported. Fabric requires Java 25 for the 26.1 generation and Gradle lists Java 25 runtime support from 9.1.0. These facts support feasibility independently of exact plugin resolution. [Fabric release guidance](https://fabricmc.net/2026/03/14/261.html) · [Gradle compatibility](https://docs.gradle.org/current/userguide/compatibility.html)

The repository contains a common initializer, datagen entry point, example mixin, metadata and icon under src/main. The metadata declares both environments. Client presentation needs its own entry point during implementation. The existing root README remains the repository entry document. All design artifacts live under docs. No dependencies are required to read them.
