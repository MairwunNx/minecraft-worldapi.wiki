You need JDK 25, which Gradle downloads when it’s missing, and [Bun](https://bun.sh) for the admin panel.

1. Clone the repository:

   ```sh
   git clone https://github.com/MairwunNx/minecraft-worldapi
   cd minecraft-worldapi
   ```

2. Build it. This runs the tests too:

   ```sh
   ./gradlew build
   ```

3. Take the jars: `paper/build/libs/worldapi-paper-dev.jar`, `fabric/build/libs/worldapi-fabric-dev.jar`, and `neoforge/build/libs/worldapi-neoforge-dev.jar`.

`./gradlew build -PskipPanel` builds without the panel, for when Bun isn’t around. `/admin` then says the panel is missing.

Local builds are versioned `dev`, and CI builds carry the commit, like `dev-1a2b3c4`. Only the “Release” workflow sets a real version (see [Releasing](Releasing)).

Next: [Architecture](Architecture).
