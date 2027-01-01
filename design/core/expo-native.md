# Native feel in Expo apps (iOS and Android)

Read this for any screen in an Expo or React Native app. It holds only what agents usually get wrong; the other core files still apply, and a project's own design rules win over all of them.

Checked against **Expo SDK 58** (expo-router 58.1, React Native 0.88, Reanimated 4.7). On another SDK, read the installed `.d.ts` files before using a name from here. Add packages with `npx expo install`. These names change with every release, so never write them from memory.

Some rules name a package the project may not have. Use what the project already has first, and add a package only when the screen needs it, and none in a reskin (`process.md`). Packages with native code need a new development build.

## Tabs, headers and screens

- **Native tab bar.** `NativeTabs` from `expo-router/native-tabs`, never a hand-built floating bar. Give each icon both `sf` (iOS) and `md` (Android).
- **Shrinking tab bar (iOS 26+).** Set `minimizeBehavior="onScrollDown"`. Something that must stay in reach, such as a basket or a player, goes in `NativeTabs.BottomAccessory`; `usePlacement()` says when it is `inline` in the small bar. It shows only on iOS 26+, so Android and older iPhones need their own version. Two copies are mounted at once, so keep its state outside the component.
- **At most five tabs.** Android allows no more. Decide the tabs before the first render: hiding or adding one later resets every tab, and a hidden tab cannot be opened at all.
- **A `Stack` in every tab.** Native tabs draw no header and keep no history by themselves.
- **Shared detail screens stay in their tab.** Put them in an array group such as `(home,search)/[id].tsx`, so the tab bar and the way back stay. Give each group its own `anchor` in the layout's `unstable_settings`.
- **Scroll view first.** The `ScrollView` or list is the first child of the screen. If it needs a wrapper, give that `collapsable={false}`. Otherwise large titles, the shrinking tab bar and tap-the-tab-to-go-up quietly stop working. Expo says `FlatList` does not support the last two inside native tabs, so test a long list on the phone.
- **Use the native header.** Set its options; do not hide it and draw a title and back button. A project that chose floating buttons and no header is the exception, and then the swipe back must still work.
- **Large titles (iOS).** `headerLargeTitleEnabled: true` on the first screen of a tab, off on detail screens.
- **Glass header (iOS 26+).** It is the default. Set no header background and leave `headerTransparent` alone: setting either one replaces the system look. Content then starts under the header: a scroll view makes room by itself, a screen that does not scroll needs the header's height (`useHeaderHeight()`) as top space.
- **Header buttons.** `Stack.Toolbar` works on both platforms. Set `placement="left"` or `"right"`, because the default is the bottom. On Android it needs `@expo/ui` installed, or it throws an error, and only image icons show: an SF Symbol name draws nothing.
- **Search (iOS).** The search tab is last with `role="search"`, and its stack uses the native search bar.
- **No double opening.** A fast double tap must not open the same screen twice. `router.navigate` and `Link` prevent it, and still add a page when the `[id]` in the path changes. When only the query string changes they update the open page; use `push` if that should be a new one.
- **Links from outside can go back.** Set `unstable_settings.anchor` to a route that exists in that layout; a name that does not exist crashes the app. From inside the app, use `withAnchor`.
- **No flash of the wrong screen.** Hold the splash until sign-in state is known, and guard signed-in screens with `Stack.Protected`.
- **Unsaved changes.** Stop back and swipe-to-close with `usePreventRemove` from `expo-router`, and ask first.

## Opening and closing

- **A card opens from the card (iOS 18+).** Use `<Link asChild>` with one pressable child, wrap the picture inside it in `Link.AppleZoom` (one per link) and the large picture on the next screen in `Link.AppleZoomTarget`. Each takes one child, of about the same shape. Without `asChild` the app throws an error. Expo still calls this alpha, so check it after every Expo update. Closing goes back into the card by itself. Elsewhere it becomes the normal transition.
- **Where the zoom breaks.** Expo advises against it when either screen has a native header: use the normal push there, unless the project chose screens without one. Together with `Link.Preview` the target must be a modal such as `fullScreenModal`.
- **Android keeps its own transition.** Reanimated's shared elements are off by default and need the `ENABLE_SHARED_ELEMENT_TRANSITIONS` flag, a rebuild and a `SharedTransitionBoundary` on each screen; a tag alone does nothing. Do this only when the project asks for it.
- **Long-press menus.** With `Link.Preview`, the visible part must be inside `Link.Trigger`, or the app throws an error in development. Everything in the menu is also somewhere visible.

## Sheets and dialogs

- **Pick by job.** Going deeper: push. A task of its own: `presentation: 'modal'`. A short choice or filter: `'formSheet'`. Never a centred web-style box for a form.
- **Native sheets, not hand-built ones.** `formSheet` for a screen, `BottomSheet` from `@expo/ui` for something small inside a screen. It fits its content by itself; heights you set become half or full on Android.
- **Height.** `sheetAllowedDetents: 'fitToContents'` for short content, without `flex: 1` inside. Use `flex: 1` only with fixed heights.
- **Glass sheets (iOS 26+).** Expo already makes a `formSheet` see-through. Do not paint a solid background on it or on the first view inside. Turn on `sheetGrabberVisible`.
- **Android form sheets.** At most three heights, no grabber, no native header and no stack inside. Draw the title in the content, use `unstable_sheetFooter` for a fixed button, and use a `modal` for several steps.
- **One at a time.** Do not open a sheet or `Modal` while another is still closing. Make them routes, or put both steps in one sheet. Do not wait for `onDismiss` on Android: `Modal` never calls it there, and `BottomSheet` calls it only when the person closes the sheet.
- **Alerts are rare.** Only for what cannot be undone, with the action on the button ("Delete address"). Never for success or a wrong field. Android shows at most three buttons and ignores the red style.
- **Undo instead of asking.** A small removal happens at once, with Undo for about five seconds, and comes back in the same place. The message sits above the tab bar and is read out by the screen reader.

## Space and safe areas

- **iOS scroll views** use `contentInsetAdjustmentBehavior="automatic"`. Never write a fixed top padding for the notch.
- **Android draws behind the system bars.** Use `useSafeAreaInsets()`, also at the top of a screen without a header.
- **Do not add the same space twice.** Android native tabs already add the bottom space.
- **Padding goes on `contentContainerStyle`,** so shadows and edges are not cut.
- **Floating bars cover content.** Add the measured height of the bar to the end of the scroll content.
- **Long text in a row** needs `flexShrink: 1` or `flex: 1`; React Native does not shrink it by itself.
- **No fixed height around text.** Use `minHeight` and padding, and let any screen with a form or long text scroll, so large text still fits.
- **`{count && <X />}` leaves a loose 0** and logs an error, and older versions crash. Write `count > 0 ? <X /> : null`.

## Touch and haptics

- **Everything answers on touch down.** A bare `Pressable` shows nothing, so give it a pressed state. One effect for each kind: buttons get slightly smaller, rows change colour. On Android a ripple may take its place, never both.
- **Small icons** reach the minimum tap size (`spacing-type-shape.md`) with `hitSlop`, without covering the neighbour.
- **A button inside a card** is next to the card's own pressable, not inside it, or the screen reader cannot reach it.
- **Haptics** follow `motion-feedback.md`: one per action, and never while scrolling. On Android use `performAndroidHapticsAsync`, not `Vibration`.

## Motion and gestures

- **Run on the UI thread.** Use Reanimated shared values with `.get()` and `.set()`, and never read them while rendering. No `setState` for each frame of a scroll or drag.
- **Animate `transform` and `opacity`,** not width, height, margins, blur or shadows.
- **Dragging uses springs** that take over the finger's speed: `{ duration: 400, dampingRatio: 0.8, velocity }`. Use `dampingRatio: 1` when nothing was thrown.
- **No entrance animation on list rows.** It plays again while scrolling. The same goes for content that fades in on every visit. The one exception is the first fill of a skeleton (`motion-feedback.md`), once, never on rows that scroll in.
- **Sideways drags in a vertical list** need `activeOffsetX` and `failOffsetY`, or they steal the scroll.
- **Gesture Handler:** use hooks such as `usePanGesture`; `Gesture.Pan()` is deprecated. For row actions use `react-native-gesture-handler/ReanimatedSwipeable`, and close the other open rows.
- **Reduce Motion.** Reanimated already jumps to the end by itself. To fade instead, check `useReducedMotion()` and give only the fade `ReduceMotion.Never`. Both read the setting only when the app starts; to follow a change while it is open, listen to `reduceMotionChanged` from `AccessibilityInfo`.

## Glass

- **Let the system do it.** Tab bar, header, toolbar and sheets bring their own Liquid Glass. Use `GlassView` only for your own floating controls, and a `GlassContainer` around neighbours.
- **Check before drawing.** Use it only when `isLiquidGlassAvailable()` and `isGlassEffectAPIAvailable()` are both true. Otherwise `GlassView` is an empty view, so fall back to a blur. When people reduce transparency (`AccessibilityInfo.isReduceTransparencyEnabled()`), use a solid surface.
- **Never fade glass with `opacity`,** on it or on a parent: Apple advises against it, and at low values the glass disappears. Animate `glassEffectStyle` with `animate: true`.
- **Android has no Liquid Glass.** Use what the project chose, such as plain frost or Material surfaces, and never imitate bending glass.

## Controls, icons and pictures

- **Native controls first.** `@expo/ui` has switches, sliders and pickers, and they need a `Host` around them (`matchContents` for a small one, `seedColor` for the brand colour). Menus, segmented controls and date pickers are in `@expo/ui/community/menu`, `/segmented-control` and `/datetime-picker`, and need no `Host`.
- **Platform-only parts** (`@expo/ui/swift-ui`, `@expo/ui/jetpack-compose`) go in `.ios.tsx` and `.android.tsx` files, outside the routes folder.
- **Old modules to avoid:** `TouchableOpacity`, `expo-av`, `SafeAreaView` and `Image` from React Native, and `@react-navigation/*` (import from `expo-router` or `expo-router/react-navigation`).
- **Icons.** `SymbolView` needs both names, `{ ios, android }`; one plain name shows nothing on Android. Never emoji as icons.
- **Pictures.** Use `expo-image` with a fixed shape and background from the first frame, and something to show when the picture is missing.
- **Dark mode.** Wrap the app in `ThemeProvider` from `expo-router` with the matching theme and set the root background, or the app flashes white between screens. When people pick a theme in the app, `Appearance.setColorScheme` makes most native parts follow; the iOS 26 tab bar follows the content behind it.
- **Own fonts.** Load them with the `expo-font` config plugin, with `fontFamily` and `fontDefinitions` for Android. With plain file paths Android takes the file name as the font name and iOS the name inside the font, so one of the two can show the wrong font.

## Lists

- **Long lists recycle.** `FlatList` or the list the project has, never hundreds of rows in a `ScrollView`, and never a vertical list inside another.
- **Recycled rows keep old state.** In FlashList use `useRecyclingState`, and give pictures a `recyclingKey`.
- **Pull to refresh** shows its spinner only when a person pulled, and always stops, also after an error.
- **Loading is not empty.** Never show "No items" before the first load has finished. When a refresh fails, keep what was there.

## Typing

- **Nothing behind the keyboard.** A simple screen can use `KeyboardAvoidingView`, with a `behavior` on both platforms: Android no longer makes room by itself. For long forms or a button above the keyboard use `react-native-keyboard-controller`.
- **The first tap counts.** Set `keyboardShouldPersistTaps="handled"`, or a button needs two taps while the keyboard is open.
- **The right keyboard.** Set `keyboardType`, `autoCapitalize`, `autoCorrect` and `autoComplete` on every field. A code from a message is one field with `autoComplete="one-time-code"`.
- **Next goes to the next field:** `returnKeyType="next"` with `submitBehavior="submit"`.
- **Number pads have no Done key.** Use `KeyboardToolbar` from the keyboard package; `InputAccessoryView` is deprecated.

## Android

- **Back closes the top layer first:** menu, sheet, search or selection, then the screen. Set `onRequestClose` on every `Modal`, and listen for back only while the screen is in front.
- **Predictive back.** Do not just turn on `predictiveBackGestureEnabled`. React Native 0.88 handles it only on Android 16 and later; before that, back can leave the app. Test both.
- **It should look like Android.** Its own back arrow and controls, no iPhone arrows or action sheets.

## Signs of an app made by AI

- Purple or blue gradients, glows and gradient text that the brand did not ask for.
- A bordered, shadowed card around everything. Use space and thin lines first.
- Empty phrases such as "Welcome back!" and "Oops". A button says what it does: "Save address".
- Asking for permissions at the start. Ask when the feature is used and say why. Picking a photo with `expo-image-picker` needs no permission.
- Icon buttons without a name for the screen reader. Give each an `accessibilityLabel`, a role and its state.

## Before you call it done

Look at it on iOS and Android: small phone, largest text, dark mode, long words, no pictures, no data, keyboard open, Reduce Motion on. Say which of these you did not check.

### Not proven yet
Reported in Cursor's research, not reproduced by us. Test before relying on them: `lineHeight` on a one-line text field cuts or shifts the text on iOS; a second sheet or `Modal` opened while the first closes fails or shows old content; zooming from a thin row or into a sheet looks wrong.

### Sources
- Maz's list of 247 rules from Cursor and its review, 2 Jan 2027, shortened. API names, defaults and limits were read in the SDK 58 packages and in Expo's docs (native tabs, modals, zoom transitions, shared routes, fonts, glass, keyboard). How things look and move was not run on a phone for this file.
