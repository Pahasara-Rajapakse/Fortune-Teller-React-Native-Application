# FortuneTeller

FortuneTeller is a cross-platform mobile application built with Expo and React Native. It demonstrates basic Expo Router navigation and React Native UI development through a lighthearted coding-themed fortune experience.

The app opens with a welcome screen that explains the purpose of the application and provides a button to reveal a fortune. Tapping the button navigates to a second screen that displays a fortune image and a humorous message about coding. The user can return to the welcome screen with a single button press.

This project was developed as a React Native lab/application exercise under **Mobile Application Development 02**.

---

## Table of Contents

- [Features](#features)
- [How the App Works](#how-the-app-works)
- [Screens and Navigation](#screens-and-navigation)
- [Project Structure](#project-structure)
- [Technology Stack](#technology-stack)
- [Configuration](#configuration)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the Application](#running-the-application)
- [Available Scripts](#available-scripts)
- [Development Notes](#development-notes)
- [Known Limitations](#known-limitations)
- [Possible Enhancements](#possible-enhancements)
- [License](#license)

---

## Features

- Welcome screen for the FortuneTeller application
- Coding-focused fortune description
- Two-screen application flow
- Stack-based navigation using Expo Router
- Remote network images displayed with React Native `Image`
- Native React Native buttons
- Styled cards and layouts using `StyleSheet`
- Android, iOS, and web support from one Expo codebase
- Portrait-oriented mobile configuration
- Strict TypeScript configuration
- Static web output configuration

---

## How the App Works

1. The application starts at the index route.
2. The welcome screen displays the title **FORTUNE TELLER**.
3. A circular image and explanatory message introduce the coding fortune concept.
4. The user presses **Reveal My Coding Destiny**.
5. Expo Router pushes the `/reveal` route onto the navigation stack.
6. The reveal screen displays the **Here is your Fortune!** heading and a fixed fortune.
7. The user presses **Go Back**.
8. `router.back()` removes the reveal route and returns to the welcome screen.

The fortune is currently a hard-coded string. It does not use a random generator, API, database, login system, or persistent storage.

---

## Screens and Navigation

### Welcome Screen

**Route:** `/`

**Source:** `src/app/index.tsx`

The welcome screen contains:

- A bold "FORTUNE TELLER" heading
- A 200 x 200 circular remote image
- A white information card with descriptive text
- A green "Reveal My Coding Destiny" button
- A light-gray page background

Selecting the reveal button uses:

```tsx
router.push('/reveal')
```

This creates a forward navigation action and opens the fortune screen.

### Fortune Reveal Screen

**Route:** `/reveal`

**Source:** `src/app/reveal.tsx`

The reveal screen contains:

- A "Here is your Fortune!" heading
- A 250 x 250 circular remote image
- A bordered fortune card
- A fixed italic fortune message
- A green "Go Back" button
- A light cyan page background

The displayed fortune is:

> "You will solve a bug today by randomly deleting a single line of code that you didn't even write."

Selecting the back button uses:

```tsx
router.back()
```

### Root Layout

**Source:** `src/app/_layout.tsx`

The root layout uses Expo Router's `Stack` navigator. It defines navigation-bar titles for both routes:

| Route | Navigation Title |
| --- | --- |
| `/` | Welcome to the Fortune Teller |
| `/reveal` | Your Fortune |

---

## Project Structure

```text
FortuneTeller/
|-- src/
|   `-- app/
|       |-- _layout.tsx      # Root stack navigator and screen titles
|       |-- index.tsx        # Welcome screen
|       `-- reveal.tsx       # Fortune reveal screen
|-- assets/
|   |-- images/              # Application icons, splash, favicon and sample assets
|   `-- expo.icon/           # Additional Expo icon assets
|-- .vscode/                 # Workspace editor settings and recommendations
|-- app.json                 # Expo application configuration
|-- expo-env.d.ts            # Expo-generated TypeScript environment types
|-- package.json             # Dependencies and npm scripts
|-- package-lock.json        # Reproducible npm dependency versions
|-- tsconfig.json            # Strict TypeScript configuration and path aliases
|-- LICENSE                  # MIT license
`-- README.md                # Project documentation
```

Native `android/` and `ios/` directories are not required in this project. Expo uses Continuous Native Generation, so platform directories can be generated when needed.

---

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Expo SDK 57 | React Native application tooling and configuration |
| React 19 | Component-based UI |
| React Native 0.86 | Native cross-platform UI and APIs |
| Expo Router 57 | File-based routes and stack navigation |
| TypeScript 6 | Static typing |
| React Native StyleSheet | Component and layout styling |
| Expo Image | Expo image support |
| React Native Gesture Handler | Touch and gesture infrastructure |
| React Native Reanimated | Animation infrastructure |
| React Native Safe Area Context | Safe-area handling |
| React Native Screens | Native navigation screens |
| React Native Web | Web platform support |

The application also includes Expo packages for status bars, fonts, splash screens, links, browser launching, device information, symbols, and system UI.

---

## Configuration

The Expo configuration is stored in `app.json`.

Important settings include:

- **Name:** FortuneTeller
- **Slug:** FortuneTeller
- **Version:** 1.0.0
- **Deep-link scheme:** `fortuneteller`
- **Orientation:** Portrait
- **Interface style:** Automatic
- **Expo Router:** Enabled
- **Typed routes:** Enabled
- **React Compiler:** Enabled
- **Static web output:** Enabled

The project uses strict TypeScript mode and defines path aliases:

- `@/*` maps to `src/*`
- `@/assets/*` maps to `assets/*`

The app currently uses remote image URLs in both screen components. Network access is therefore required for those images to appear. Local assets are available in `assets/images/`, including `fortuneTeller.jpg`, and can be used instead of remote URLs if desired.

---

## Requirements

Before running the project, install:

- Node.js
- npm
- An Android emulator, iOS simulator, or Expo Go-compatible physical device
- A modern web browser for web development

On Windows, PowerShell or Command Prompt can be used to run the npm commands below.

To develop for iOS on a Mac, Xcode and the iOS Simulator are additionally required. Android Studio and an Android emulator are required for emulator-based Android development.

---

## Installation

Clone the repository and enter the project folder:

```powershell
git clone https://github.com/Pahasara-Rajapakse/Fortune-Teller.git
cd Fortune-Teller
```

Install the dependencies:

```powershell
npm install
```

Do not use a generic React Native package installer for Expo-compatible dependencies. Add or update Expo packages with:

```powershell
npx expo install <package-name>
```

---

## Running the Application

Start the Expo development server:

```powershell
npm start
```

After the Metro bundler starts:

- Press `a` to open the app in an Android emulator or connected Android device.
- Press `i` to open the app in the iOS Simulator on macOS.
- Press `w` to open the web version.
- Scan the displayed QR code with Expo Go to run the app on a physical device.

You can also run platform-specific scripts directly:

```powershell
npm run android
npm run ios
npm run web
```

To clear cached development data when troubleshooting:

```powershell
npx expo start --clear
```

---

## Available Scripts

| Command | Description |
| --- | --- |
| `npm start` | Starts the Expo development server |
| `npm run android` | Starts Expo and attempts to open Android |
| `npm run ios` | Starts Expo and attempts to open iOS |
| `npm run web` | Starts the Expo web development server |
| `npm run lint` | Runs Expo's lint command |

Additional useful validation commands:

```powershell
npx tsc --noEmit
npx expo-doctor
npx expo install --fix
```

- `npx tsc --noEmit` checks the project for TypeScript errors.
- `npx expo-doctor` diagnoses dependency and configuration issues.
- `npx expo install --fix` updates Expo packages to SDK-compatible versions.

---

## Development Notes

### Styling

Both screens use `StyleSheet.create()` from React Native. The welcome screen uses a light gray background, red descriptive text, a white card, and green navigation action styling. The reveal screen uses a light cyan background, blue heading text, a red-bordered fortune card, and a green back button.

### Navigation

Navigation is centralized in the `src/app` directory:

- `_layout.tsx` is the stack layout.
- `index.tsx` is the `/` route.
- `reveal.tsx` is the `/reveal` route.

The app imports `router` from `expo-router` for navigation actions. It does not use React Navigation or manual route registration.

### State and Data

The app does not currently maintain application state. It uses no:

- Remote APIs
- JSON data files
- Random number logic
- Backend services
- Authentication
- Environment variables
- Async storage
- Local database
- User preferences

### Images

The screen components currently load image data directly from remote `https://encrypted-tbn0.gstatic.com/...` URLs. If network access is unavailable or a URL changes, the image may not render. For a fully offline application, replace these URLs with local files from `assets/images/` using `require(...)` or Expo-compatible image imports.

---

## Known Limitations

- The same fortune is shown every time.
- There is no random fortune selection.
- There is no loading state or error fallback for remote images.
- Images depend on external network-hosted URLs.
- The app has no settings or personalization.
- There is no user account or history feature.
- The fortunes are static and not stored in a reusable data module.
- Native font and icon assets in `app.json` refer to files that may require verification before a production build.
- The project has no automated test suite at present.

---

## Possible Enhancements

- Add a fortune array and select a different fortune randomly
- Move fortunes to a separate data or service module
- Replace remote images with local bundled assets
- Add image loading and network error handling
- Add a reveal animation or haptic feedback
- Improve accessibility with labels and accessibility roles
- Save recently revealed fortunes with AsyncStorage
- Add share functionality
- Add category-based fortunes
- Add automated component and navigation tests
- Add a custom app icon and splash screen for production
- Configure EAS Build and EAS Update for distribution

---

## License

This project is distributed with the MIT License. See [LICENSE](LICENSE) for the full license text.