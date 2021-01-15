To use Android Library you must do three things.
Use Java Library

See Using Java Library Wiki page.
Project build.gradle File

Find the allprojects object. Inside of it find the repositories object. Add

maven { url "https://dl.bintray.com/pheno-apps/pheno-apps-android-library" }

to repositories.
Module build.gradle File

Find the dependencies object. Add

implementation "org.phenoapps:androidlibrary:1.0.0"

to dependencies.