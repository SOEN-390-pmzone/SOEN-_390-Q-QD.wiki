# Microsoft Clarity for Usability Testing

## Overview

To track usability during testing phases, we integrated **Microsoft Clarity** into a dedicated branch called `SettingUpUsability`.

We intentionally isolated Clarity in its own branch due to its **inconsistent behavior with Expo**, as it has been known to introduce bugs or break builds when used improperly. This setup allows us to selectively include it only when running usability tests. To test new features, we simply rebase develop/main with `SettingUpUsability`. 

---


## Running Usability Tests

To run usability tests with Clarity tracking enabled, we rebase the latest changes from `develop` into `SettingUpUsability`:

~~~
git checkout SettingUpUsability
git fetch origin
git rebase develop
~~~
Rebasing:
Rebasing ensures you’re testing with the latest features and fixes from your main development branch.

## Building the App with EAS
This setup requires a production-like build to enable Clarity and ensure it works properly, we use EAS Build according to [Expo Build Setup Documentation](https://docs.expo.dev/build/setup/)

Follow these steps to run a build:

1. Install EAS CLI

~~~
npm install -g eas-cli
~~~

2. Log in to Expo:

~~~
eas login
~~~

3. Make sure that the eas.json is well configured
~~~
{
  "cli": {
    "version": ">= 16.1.0",
    "appVersionSource": "remote"
  },
  "build": {
    "development": {
      "developmentClient": true,
      "distribution": "internal"
    },
    "preview": {
      "distribution": "internal"
    },
    "production": {
      "autoIncrement": true
    }
  },
  "submit": {
    "production": {}
  }
}
~~~

4. Run a production build (to enable Clarity):

~~~
eas build --profile production --platform ios
# or
eas build --profile production --platform android
~~~

## Our Approach to Usability Testing:

In tandem with using **Microsoft Clarity** for recordings and heatmaps, we will be leveraging multiple tools and methods to capture both **quantitative** and **qualitative** usability insights.

### Tools Used:
- **Microsoft Clarity** – for screen recordings, heatmaps, tap tracking, and time-based interactions using the chronometer feature.
- **Google Forms** – to collect qualitative feedback directly from test users.
- **Google Sheets** – for aggregating and analyzing all recorded data in a centralized format.

### Methodology:
We will adopt a **guerrilla testing** approach, which involves asking people—often on the spot—to interact with the app. Test users will be asked to complete a predefined **series of tasks** in a workflow (e.g. onboarding, booking, or scheduling). 

While users complete these tasks:
- Microsoft Clarity will automatically capture **recordings**, **tap heatmaps**, and **time-on-task** metrics.
- We will manually gather subjective feedback via **Google Forms**.
- All findings (both qualitative and quantitative) will be consolidated in **Google Sheets** for further analysis.

This blended approach helps us gather a rich set of usability data to validate design decisions and identify areas for improvement.
