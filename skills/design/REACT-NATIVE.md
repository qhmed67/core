# React Native / Expo

- Check installed Expo, RN, Reanimated, Gesture Handler, Skia versions before coding.
- Animated values in shared values, never React state. No `setState` per frame or gesture tick.
- Reanimated, not RN `Animated`. No `useNativeDriver`. `Gesture.Pan()` + `GestureDetector`, not `useAnimatedGestureHandler`.
- Springs and timings from the project's motion module. No literals in components.
- Bridge to JS thread through one local module so an API rename is a one-file change.
- Each component: typed props, role and label, 44pt hit target, reduced-motion variant (`useReducedMotion`).
- Named exports, one component per file, memoized list items.
- Skia `RuntimeEffect` compiled once at module scope, null-checked, with a plain fallback.
- Stop idle loops on blur or background. Verify at 55 fps+ on a mid-range Android device.
- Container transform: measure source rect, animate destination rect. No experimental shared-element APIs.
