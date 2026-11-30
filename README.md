# CampusStore

A mobile campus-essentials browsing app built with Expo, React Native and TypeScript. Students can explore stationery, snacks, study gear, bottles and room essentials.

## Run the app

```bash
npm install
npx expo start
```

Scan the QR code with Expo Go, or press `a` for the Android emulator / `w` for web.

## Assignment 1: Static Home Shell

The home screen is in `src/app/index.tsx`.

- **Header:** app name, a "Ready for your next class" tagline, and the campus location. Both rows use `flexDirection: 'row'`.
- **Search:** an uncontrolled `TextInput` with a placeholder.
- **Content:** a `ScrollView` with a "Shop by Category" title and some intro text.
- **Styles:** all in `StyleSheet.create`.
- **Safe area:** `SafeAreaView` from `react-native-safe-area-context`. Every piece of text sits inside a `Text` component.

Tag: `assignment-1`
