# Gitflow Workflow
There should not be any direct commits to the `main` branch. Instead, changes are pushed to the `develop` branch. The only way for the `main` branch to change is through pull requests from the `develop` branch.
Whenever a new feature is developed, a new branch is made from `develop` with the following naming convention:
```
feature/US-user_story_number-title-given
```

Whenever a release date approaches, a `release` branch is made from `develop` to serve as a milestone of the development. Typically, a release branch follows this naming style:
```
release/vVersionNumber
```
There are a total of 3 release for this project's lifecycle.

If there is ever a need to quickly patch a branch after a pull request is approved, a `bugfix` branch can be created. It follows this naming convention:
```
bugfix/US-user_story_number-fix-title-given
```

The project development follows a methodology based off of the [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow).
The branch-naming conventions follows a similar structure defined in [this Medium blog post](https://medium.com/@abhay.pixolo/naming-conventions-for-git-branches-a-cheatsheet-8549feca2534).


# Commits
The main commits used are:
- `feat`
- `fix`
- `docs`
- `test`
- `refactor`

There are many more out there but these will be used the most.

Typically, only the commit header will be enough for pushing changes.
A commit header will look like this:
```
type: description in present tense
```

If needed, a description of the changes may accompany the commit header for clarity.
A complete commit will look like this:
```
Summary:
type: description in present tense

Description:
<Description of change made>
<behavior before the change, behavior after>

Closes <issue code here>
```

Loosely based off of the methodology defined in [this freeCodeCamp blog post](https://www.freecodecamp.org/news/how-to-write-better-git-commit-messages).


# Using `npm ci`
It was found that using constantly using `npm install` would drastically change the `package-lock.json` file and make the merge conflict resolution drawn-out and tedious. The benefit of this command is that package dependencies will be updated while excluding `package-lock.json`.

Refer to issue [#155](https://github.com/SOEN-390-pmzone/SOEN-_390-Q-QD/pull/155)


# Setting Up Android Studio
Android Studio allows our developers working with macOS to verify that all components work as intended on an Android device. It is also required for end-to-end (E2E) testing with [Maestro](https://docs.maestro.dev).

1. [Install Android Studio](https://developer.android.com/studio)

2. [Set up the AVD](https://docs.expo.dev/workflow/android-studio-emulator/#set-up-an-emulator)

3. Within the working directory of the application, build the `android` folder with:
```
npx expo run:android
```
> Note: [Java 17](https://www.oracle.com/java/technologies/javase/jdk17-0-13-later-archive-downloads.html) or [greater](https://www.oracle.com/java/technologies/downloads/) is required

## Missing API Keys while Running in an AVD
The AVD will return an error regarding the API keys and the `AndroidManifest.xml` file when running the application on an AVD. The solution based off of a [Stack Overflow thread](https://stackoverflow.com/a/58914729) is the following:

4. Add the following line within the `android/app/build.gradle` file:
```
defaultConfig {
  ...
  manifestPlaceholders = [GOOGLE_MAPS_API_KEY: "$process.env.EXPO_PUBLIC_GOOGLE_MAPS_API_KEY"]
}
```

5. Add the following line within the `android/app/src/main/AndroidManifest.xml` file:
```
<application android:name=...>
  ...
  <meta-data android:name="com.google.android.geo.API_KEY" android:value="${GOOGLE_MAPS_API_KEY}"/>
</application>
```

6. Start an AVD from Android Studio. Then, run `npx expo start` in the terminal. When prompted, press `A` to open the app within the AVD
> an AVD will automatically start if not initially detected, but this will take longer to display the running application


# Maestro Testing

Once Maestro is [installed](https://docs.maestro.dev/getting-started/installing-maestro), follow these instructions:

1. Start an AVD from Android Studio
> this step can be skipped, but it will take longer for the application to display in the AVD

2. Run the application in the working directory with `npx expo start`. Press `A` when prompted to open the app within the AVD

3. Run the following command in the working directory to run a Maestro flow:
```
maestro test path/to/flow.yaml
```

Refer to the [list of commands from the Maestro API](https://docs.maestro.dev/api-reference/commands) when writing a new flow.