# Running ecs-matrix from Gradle

Assumes default libgdx project.

## Instructions

1. Add to `build.gradle`:

   ```gradle
   project(":matrix") {
      apply plugin: "java"

      dependencies {
          compile project(":core")
          compile "net.onedaybeard.ecs:matrix-cli:0.1.0"
      }

      task generateMatrix(type: JavaExec) {
          classpath = sourceSets.main.runtimeClasspath
          main = 'com.artemis.cli.CliApplication'
          args '-c', "$rootProject.projectDir/core/build/classes/main/"
      }
      build.finalizedBy generateMatrix
   }
   ```
2. Include 'matrix' project in `settings.gradle`

   ```gradle
include 'desktop', 'android', 'ios', 'html', 'matrix', 'core'
```
3. `gradlew clean build` or `gradlew generateMatrix`. Generates `matrix/matrix.html`