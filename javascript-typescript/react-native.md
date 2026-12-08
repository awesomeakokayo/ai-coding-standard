# React Native & Expo — AI Coding Guide

> Load with [`typescript.md`](typescript.md) and [`react.md`](react.md).

## Before writing
- Check whether it's **Expo** (managed or prebuild) or bare React Native, the SDK/RN version, the navigation library (Expo Router vs React Navigation), and whether the New Architecture is enabled. Install native modules with `npx expo install` in Expo projects so versions stay compatible.

## Rules
- Use `FlatList`/`SectionList` (or FlashList if it's present) for lists, never `ScrollView` + `map` for long or unbounded data. Provide `keyExtractor`.
- Use `StyleSheet.create` or the project's styling system (NativeWind, Tamagui, Restyle). Be consistent.
- Handle safe areas (`react-native-safe-area-context`), the keyboard (`KeyboardAvoidingView`), and platform differences (`Platform.select`) deliberately.
- Store secrets and tokens in `expo-secure-store` or the Keychain/Keystore, **never** in AsyncStorage. Never ship API secrets in the app bundle. Call your backend instead.
- Networking: handle offline mode, timeouts and retries. Show loading and error states. Don't assume connectivity.
- Permissions: request them at the moment they're needed, handle denial gracefully, and declare them in the app config.
- Performance: avoid heavy work on the JS thread during animations (use Reanimated worklets). Memoize list items that are expensive to render, and optimize images.
- Accessibility: `accessibilityLabel`, `accessibilityRole`, and touch targets of at least 44×44.
- Deep links and navigation params must be typed and validated.

## Common AI mistakes
| ❌ | ✅ |
|---|---|
| Token in AsyncStorage | SecureStore |
| `ScrollView` + `.map` for 1,000 rows | `FlatList`/FlashList |
| `npm install` a native lib in Expo | `npx expo install` |
| Web-only APIs (`window`, `localStorage`) | RN equivalents |
| Secret API keys in the client | A backend proxy |
