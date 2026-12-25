# emoodtion

A mood tracking app for iOS, built in 2021 with React Native and Firebase. Slide to pick how you feel, write a note and look back at your moods later.

[Watch the demo video](https://youtu.be/CHW54I5LktI)

## What it does

- **Mood:** The app asks how your day is going. You answer with a slider that has five moods, from terrible to happy, and add a note.
- **Goals:** Set up to two small goals a day and check them off.
- **Dashboard:** A calendar colours each day by its average mood. The statistics page has a heatmap for each mood and a line chart of monthly averages.
- **Care center:** Search a list of care centers by name or province, bookmark them and leave reviews.
- **Profile:** Sign up with email or Google, then set a username and a random avatar.

## Run it

This project uses Expo SDK 43 from 2021. I checked that it installs and bundles with Node.js 16 and Expo CLI 5. The current Expo Go app only opens newer SDKs, so you need an iOS Simulator with an Expo Go version that supports SDK 43. The layout was designed for an iPhone 11 sized screen.

1. Install the packages. You need [Yarn 1](https://classic.yarnpkg.com/).

   ```sh
   git clone https://github.com/pengpal/emoodtion.git
   cd emoodtion
   yarn install
   ```

2. Create a Firebase project with email sign-in and Firestore turned on. Set Firestore rules so people can only read their own moods and goals.

3. Put your Firebase web config in `extra` in `app.json`. Google sign-in also needs an iOS client ID in `IOS_KEY`.

4. Start the app.

   ```sh
   npx expo-cli@5.0.3 start
   ```

The care center page reads from a `care_center` collection in Firestore, which starts empty.

## Known issue

Avatars don't load because the DiceBear address they use has shut down.

## Built with

React Native, Expo, Firebase Auth, Firestore, Redux and React Native Paper.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx) and [@Pando5](https://github.com/Pando5).

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/emoodtion-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/emoodtion-dark.svg" alt="Back to pengpal's profile"></a>
