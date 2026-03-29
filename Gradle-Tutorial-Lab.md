# Gradle Lab
Link: https://github.com/CSC8545-Spring2026-Org/Gradle-Lab-sp26-CalebMagoola
<br>
## Gradle Questions Before Lab
* How will Gradle's default structure differ from Maven?
* Will Gradle be less space conscious than Maven?
* Will this be more intuitive?
* What sorts of workflows or projects are popular for Gradle Users?
* Is this a tool I should expect to stay around for a while? 

## Experience through the tutorial
### Step 0: Install
* Installed via homebrew. Certainly one of the slower installations I've experienced so I wonder how heavy of a tool gradle is.
* Got this error (ERROR: JAVA_HOME is set to an invalid directory)
* With the help of claude I was able to update my java home to a more general space, reload, and verify the install
### Step 1: Initialize Project
* This step was really self explanatory. Navigated to this repo and created a tutorial folder and built a default gradle project in here
* From what I had read on their site, now that there is a gradlew and gradlew.bat folder I wouldn't need gradle to continue working on this project
### Step 2: Understanding the Wrapper
* Further background and this confirms again what I had understood, that gradle should be evoked via the wrapper to maintain consistency across OS and versions and teams.
### Step 3: Invoking the Wrapper
* I think this is the first mention of Groovy and from what I recalled you said to avoid Groovy. I installed this project using Kotlin
* The build was pretty simple and the downloaded cache was a one time thing. I like that it was built with version control in mind.
### Step 4: Understanding the Project Structure
* I now understand the structure more, that there is a root directory (tutorial) and some series of subprojects (our only one right now is "app"). 
* There is one settings file but one build.gradle.kts file per subproject
* I think I appreciate how modular this set up is, where projects represent distinct architectural elements like an app, a library, or a plugin. I'm not fully sure if I know how to visualize that but I like it in theory at least.
### Step 5: Viewing Files in an IDE
* I'm proud of myself for figuring out how to link an existing gradle project with version control applied now! It felt rather intuitive
* Opening the settings file required a text editor or a plugin within eclipse and I didn't want to get IntelliJ so I'm just going to use the text editor for now
### Step 6: Understanding the Settings File
* Clarifies how the settings file tracks all the subprojects
### Step 7: Understanding the Build Script
* Each subproject as stated above gets its own build script
* Part of me wonders if the primary advantage of this is being able to individually build and package elements as necessary in a production environment but I also wonder how redudant and messy having N many build scripts is in actuality.

## Gradle Article, and Gradle vs Maven Comparison
1. Similarities
* Both use convention over configuration
* Both can cache dependencies locally and download them in parallel
* Both are also able to resolve dependencies from configurable repos (not sure what this means)
2. Gradle
* Flexibility/Extensibility is a plus but requires a responsible user
* Gradle is faster than maven (incrementality, build cache, and gradle daemon), but may sacrifice storage to do so if I understand correctly
* Customizable dependency selection and substitution rules that can be applied project-wide
3. Maven
* Easier to understand and less complex, however makes it harder to use in automation and customization
* Maven has existed for about 6 years longer and is better supported via IDEs, but many use the command line to execute a build anyways
* You can override a dependency but only by version