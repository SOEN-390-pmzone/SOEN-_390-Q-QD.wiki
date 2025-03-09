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


# Maestro Testing
We use the Maestro testing framework for the end-to-end (E2E) testing and the acceptance test (AT) GIFs. Because the development team uses both macOS and Windows, we agreed on using an Android Virtual Device (AVD) for acceptance testing.

## Setting Up Maestro
1. [Install Android Studio](https://developer.android.com/studio)

2. [Set up the AVD](https://docs.expo.dev/workflow/android-studio-emulator/#set-up-an-emulator)

3. [Install Maestro](https://docs.maestro.dev/getting-started/installing-maestro)

4. Run `npx expo run:android` within the working directory of the application to rebuild the `android` folder
> this step can be skipped if there are no issues with the `android` folder

5. Start an AVD from Android Studio. Then, run `npx expo start` in the terminal. When prompted, press `A` to open the app within the AVD


Run the following command in the working directory to  run a Maestro flow:
```
maestro test path/to/flow.yaml
```

Refer to the [list of commands from the Maestro API](https://docs.maestro.dev/api-reference/commands) when writing a new flow.

## Missing API Keys while Running Maestro Flows in an AVD
It is possible for the AVD to return an error regarding the API keys and the `AndroidManifest.xml` file when running a Maestro flow. The solution is the following (assuming an existing `android` folder has been generated with the `npx expo run:android` command:

1. Add the following line within the `android/app/build.gradle` file:
```
defaultConfig {
  ...
  manifestPlaceholders = [GOOGLE_MAPS_API_KEY: "$process.env.EXPO_PUBLIC_GOOGLE_MAPS_API_KEY"]
}
```

2. Add the following line within the `android/app/src/main/AndroidManifest.xml` file:
```
<application android:name=...>
  ...
  <meta-data android:name="com.google.android.geo.API_KEY" android:value="${GOOGLE_MAPS_API_KEY}"/>
</application>
```

3. Rerun the Maestro flow from the terminal.

Refer to this [Stack Overflow thread](https://stackoverflow.com/a/58914729)