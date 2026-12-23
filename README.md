# Android Interview Questions

15 Android interview questions with short answers — a quick revision guide for Android developers.

## 1. What is an Activity?
An Activity is a single screen with a user interface. It is one of the four main Android components and has its own lifecycle.

## 2. What is the Activity lifecycle?
The main callbacks are `onCreate()`, `onStart()`, `onResume()`, `onPause()`, `onStop()`, `onRestart()`, and `onDestroy()`, called as the Activity moves between states.

## 3. What is a Fragment?
A Fragment is a reusable portion of UI hosted inside an Activity. It has its own lifecycle, which is tied to the host Activity.

## 4. What is an Intent?
An Intent is a messaging object used to request an action from another component. Explicit intents name the target component; implicit intents declare an action for the system to resolve.

## 5. What is the difference between a Service and a BroadcastReceiver?
A Service performs long-running background work without a UI. A BroadcastReceiver responds to system-wide or app broadcast announcements.

## 6. What is a ContentProvider?
A ContentProvider manages access to structured data and shares it securely with other apps through a standard interface, usually queried via a `ContentResolver`.

## 7. What is the difference between `val` and `var` in Kotlin?
`val` is read-only (assigned once), while `var` is mutable and can be reassigned.

## 8. What are coroutines?
Coroutines are lightweight threads for asynchronous, non-blocking code in Kotlin. They run within a scope and can be suspended and resumed without blocking the main thread.

## 9. What is ViewModel?
ViewModel is an Architecture Component that stores UI-related data and survives configuration changes such as screen rotation.

## 10. What is LiveData vs StateFlow?
LiveData is lifecycle-aware and designed for UI observation. StateFlow is a Kotlin Flow that always holds a current value and is the modern, coroutine-based alternative.

## 11. What is Jetpack Compose?
Jetpack Compose is Android's modern declarative UI toolkit: you describe the UI as functions of state, and the framework recomposes when state changes.

## 12. What is the difference between RecyclerView and ListView?
RecyclerView recycles item views efficiently, supports multiple layout managers and animations, and enforces the ViewHolder pattern. ListView is the older, simpler equivalent.

## 13. How do you store data locally in Android?
Options include SharedPreferences/DataStore for key-value data, Room (SQLite) for structured data, and internal/external files for larger content.

## 14. What is ANR?
ANR means "Application Not Responding". It happens when the main (UI) thread is blocked for too long — move heavy work to background threads or coroutines.

## 15. What is the difference between `dp`, `sp`, and `px`?
`px` is a raw pixel. `dp` is density-independent and used for layout sizes. `sp` is like `dp` but also scales with the user's font-size setting, so it is used for text.

---

### Want the full preparation kit?

Get the free sample kit / full Android interview kit (249) here: [https://topmate.io/nityagstudio/2476330](https://topmate.io/nityagstudio/2476330)
