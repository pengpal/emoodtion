<div align="center">

<img src="icon.svg" alt="" width="112">

# emoodtion

Just count your blessings :-)

A mood tracking app for iOS, built in 2021.

`React Native` `Expo 43` `Firebase` `Redux` `React Native Paper`

[Demo video](https://youtu.be/CHW54I5LktI)

</div>

<img src="preview.png" alt="Three screens with made-up data: today's goals and moods, a calendar coloured by mood, and the statistics page" width="100%">

Slide to pick how you feel, write a note and look back at your moods later.

## Quick start

You need Node.js 16 and Expo CLI 5. The project uses Expo SDK 43 from 2021. The current Expo Go app only opens newer SDKs, so you need an iOS Simulator with an Expo Go version that supports SDK 43. The layout was designed for an iPhone 11 sized screen.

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

## How it works

The slider saves a number from 0 to 100. The calendar averages all the moods in a day and picks one of five colours:

| Average | Colour |
| --- | --- |
| up to 20 | grey `#949599` |
| up to 40 | blue `#87ADC9` |
| up to 60 | light grey `#ECEEED` |
| up to 80 | yellow `#F9E786` |
| above 80 | green `#7BD5BC` |

The statistics page shows a heatmap for each mood and a line of monthly averages. Screens listen to Firestore with `onSnapshot`, so a new mood shows up right away.

After you save a mood, the app answers with a random line from `data/moodData.js`, such as "Life happens, coffee helps" or "Be you, do you, for you".

There are also small daily goals, and a list of care centers to search, bookmark and review.

```
screens/       one file per screen
navigation/    tabs and stacks, signed in or not
components/    shared buttons, inputs and lists
store/         Redux state for the user and the mood being saved
data/          questions, answers and quotes
```

## Known issues

- Avatars don't load because the DiceBear address they use has shut down.
- The care center page reads from a `care_center` collection in Firestore, which starts empty.

## Team

[@pengpal](https://github.com/pengpal), [@chayanpx](https://github.com/chayanpx), [@Pando5](https://github.com/Pando5)

<br>

<a href="https://github.com/pengpal#gh-light-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/emoodtion-light.svg" alt="Back to pengpal's profile"></a>
<a href="https://github.com/pengpal#gh-dark-mode-only"><img src="https://raw.githubusercontent.com/pengpal/pengpal/main/art/headers/emoodtion-dark.svg" alt="Back to pengpal's profile"></a>
