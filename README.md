# Android Interview Questions

20 Android interview questions explained in detail — har question ke saath full explanation, code example, simple Hinglish summary, common galat jawab, aur follow-up question. Ek complete revision guide for Android developers.

> **Kaise padhein:** Pehle full explanation samjho, phir code dekho, phir "In simple words" se revise karo. "Galat jawab" woh hai jo interview mein aksar galti se bol diya jata hai — usse bacho. "Follow-up" woh sawaal hai jo interviewer iske baad pooch sakta hai.

---

## 1. What is an Activity?

**Full explanation:** An Activity is a single, focused screen with a user interface — one of the four main Android components (Activity, Service, BroadcastReceiver, ContentProvider). Every Activity must be declared in `AndroidManifest.xml`. The system creates and manages Activity instances; your code does not call its constructor. An app can have many Activities, but modern apps often use a single-Activity architecture with Fragments or Compose screens and a navigation library. The Activity hosts the UI, handles user interaction, and goes through a lifecycle managed by the system.

**Code example:**
```kotlin
class MainActivity : AppCompatActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)
    }
}
```
```xml
<activity android:name=".MainActivity" android:exported="true">
    <intent-filter>
        <action android:name="android.intent.action.MAIN" />
        <category android:name="android.intent.category.LAUNCHER" />
    </intent-filter>
</activity>
```

**In simple words (Hinglish):** Activity matlab app ki ek screen. Jaise login screen ek Activity, home screen dusri. System isko banata aur band karta hai, hum sirf batate hain screen par kya dikhega.

**Galat jawab:** "Activity ek class hai jise hum `new MainActivity()` se banate hain." Galat — Activity ko system instantiate karta hai; manually banane se lifecycle aur Context nahi milega.

**Follow-up:** Activity aur Fragment mein kya difference hai? Single-Activity architecture kyun use karte hain?

---

## 2. What is the Activity lifecycle?

**Full explanation:** The lifecycle is the sequence of states an Activity passes through, with callbacks the system invokes: `onCreate()` (created, set up UI), `onStart()` (visible), `onResume()` (foreground, interactive), `onPause()` (partially obscured / losing focus), `onStop()` (fully hidden), `onRestart()` (coming back from stopped), and `onDestroy()` (being removed). Understanding it prevents leaks and lost state: e.g. release camera in `onPause()`, save small UI state via `onSaveInstanceState()`. On rotation, by default the Activity is destroyed and recreated, which is why ViewModel and saved state matter.

**Code example:**
```kotlin
override fun onResume() { super.onResume(); startCamera() }
override fun onPause() { super.onPause(); stopCamera() }
override fun onSaveInstanceState(outState: Bundle) {
    super.onSaveInstanceState(outState)
    outState.putString("query", searchQuery)
}
```

**In simple words (Hinglish):** Screen banti hai, dikhti hai, use hoti hai, phir peeche jaati hai aur band hoti hai. Har stage par system ek function call karta hai taaki hum sahi time par kaam start/stop kar sakein.

**Galat jawab:** "`onDestroy()` hamesha call hota hai, wahin data save kar lo." Galat — system process kill kar sakta hai bina `onDestroy()` bulaye; important data pehle save karo.

**Follow-up:** Rotation par kya hota hai? `onPause()` aur `onStop()` mein kya farak hai?

---

## 3. What is a Fragment?

**Full explanation:** A Fragment is a reusable portion of UI hosted inside an Activity (or another Fragment). It has its own lifecycle, closely tied to the host, plus a separate view lifecycle (`viewLifecycleOwner`) — observe LiveData with the view lifecycle to avoid leaks. Fragments enable modular, adaptive UI (e.g. list + detail side by side on tablets) and are the standard destination type in the Navigation component. Arguments are passed via a `Bundle` (`arguments`), not a constructor, so the system can recreate the Fragment.

**Code example:**
```kotlin
class ProfileFragment : Fragment(R.layout.fragment_profile) {
    override fun onViewCreated(view: View, savedInstanceState: Bundle?) {
        super.onViewCreated(view, savedInstanceState)
        val userId = requireArguments().getString("userId")
    }
    companion object {
        fun newInstance(userId: String) = ProfileFragment().apply {
            arguments = bundleOf("userId" to userId)
        }
    }
}
```

**In simple words (Hinglish):** Fragment screen ka ek hissa hai jo Activity ke andar rehta hai aur dobara use ho sakta hai. Ek Activity mein kai Fragments aa-ja sakte hain.

**Galat jawab:** "Fragment Activity ke bina akele chal sakta hai" ya constructor mein data pass karna. Dono galat — host zaroori hai, aur data `arguments` Bundle se jata hai.

**Follow-up:** Fragment ka view lifecycle alag kyun hai? Do Fragments aapas mein data kaise share karein?

---

## 4. What is an Intent?

**Full explanation:** An Intent is a messaging object used to request an action from another component — starting an Activity or Service, or delivering a broadcast. An **explicit** Intent names the exact target component (used inside your app). An **implicit** Intent declares a general action and data (e.g. `ACTION_VIEW` with a URL) and the system finds an app that can handle it. Intents carry extras (key-value data) and flags that control the back stack, e.g. `FLAG_ACTIVITY_NEW_TASK`.

**Code example:**
```kotlin
// Explicit
val intent = Intent(this, DetailActivity::class.java).apply {
    putExtra("id", 42)
}
startActivity(intent)

// Implicit
val web = Intent(Intent.ACTION_VIEW, Uri.parse("https://example.com"))
startActivity(web)
```

**In simple words (Hinglish):** Intent ek message hai: "yeh screen kholo" ya "yeh link browser mein kholo". Saath mein chhota data (extras) bhi bhej sakte ho.

**Galat jawab:** "Intent sirf Activity kholne ke liye hota hai." Galat — Service start karna aur broadcast bhejna bhi Intent se hota hai.

**Follow-up:** `PendingIntent` kya hai? Intent flags back stack ko kaise badalte hain?

---

## 5. What is the difference between a Service and a BroadcastReceiver?

**Full explanation:** A **Service** performs long-running work without a UI (music playback, downloads). Types: foreground (visible notification, e.g. music), background (heavily restricted on modern Android), and bound (clients connect via Binder). For deferrable work, prefer WorkManager. A **BroadcastReceiver** responds to system-wide or app broadcasts (boot completed, battery low, connectivity change). It runs briefly on the main thread — do minimal work in `onReceive()` and hand off heavy work. Many implicit broadcasts no longer wake manifest-declared receivers.

**Code example:**
```kotlin
class MusicService : Service() {
    override fun onBind(intent: Intent?) = null
    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        startForeground(1, buildNotification())
        return START_STICKY
    }
}

class BootReceiver : BroadcastReceiver() {
    override fun onReceive(context: Context, intent: Intent) {
        if (intent.action == Intent.ACTION_BOOT_COMPLETED) { /* schedule work */ }
    }
}
```

**In simple words (Hinglish):** Service peeche chup-chaap lamba kaam karta hai, jaise gaana bajana. BroadcastReceiver sirf announcement sunta hai — "phone restart ho gaya" — aur turant chhota sa reaction deta hai.

**Galat jawab:** "Service alag thread par chalta hai." Galat — Service main thread par chalta hai; heavy kaam ke liye khud background thread/coroutine chahiye.

**Follow-up:** Foreground service kab zaroori hai? WorkManager Service se behtar kab hai?

---

## 6. What is a ContentProvider?

**Full explanation:** A ContentProvider manages access to structured data and shares it securely with other apps through a `content://` URI, using a table-like interface (`query`, `insert`, `update`, `delete`) similar to a database. It is how Contacts, MediaStore (photos/videos), and the Storage Access Framework expose data. Access is controlled by permissions, and temporary URI grants (`FLAG_GRANT_READ_URI_PERMISSION`) let you share a single file safely — e.g. sharing a photo via FileProvider instead of a raw file path.

**Code example:**
```kotlin
val uri = MediaStore.Images.Media.EXTERNAL_CONTENT_URI
contentResolver.query(uri, arrayOf(MediaStore.Images.Media.DISPLAY_NAME),
    null, null, null)?.use { cursor ->
    while (cursor.moveToNext()) {
        val name = cursor.getString(0)
    }
}
```

**In simple words (Hinglish):** ContentProvider ek darwaza hai jisse dusri apps tumhara data surakshit tareeke se maang sakti hain — jaise gallery ki photos. Bina permission, data band rehta hai.

**Galat jawab:** "ContentProvider sirf database ke liye hai." Galat — files, contacts, media sab isse share hote hain; andar storage kuch bhi ho sakta hai.

**Follow-up:** FileProvider kyun use karte hain? URI permission kaise grant karte hain?

---

## 7. What is the difference between `val` and `var` in Kotlin?

**Full explanation:** `val` is a read-only reference: assigned once, cannot be reassigned (like Java `final`). `var` is mutable and can be reassigned. Note `val` does not make the object immutable — a `val` list can still have items added if it is a `MutableList`. Prefer `val` by default for safer, predictable code; use `var` only when reassignment is truly needed. `lateinit var` and `by lazy` handle delayed initialization.

**Code example:**
```kotlin
val name = "Android"   // cannot reassign
var count = 0
count = 5              // OK

val list = mutableListOf(1, 2)
list.add(3)            // OK: reference fixed, contents mutable
```

**In simple words (Hinglish):** `val` matlab ek baar value set, phir badal nahi sakte. `var` matlab value baad mein badal sakte ho. Zyada tar `val` hi use karo.

**Galat jawab:** "`val` compile-time constant hai." Galat — woh `const val` hai; `val` runtime par bhi set ho sakta hai, bas dobara assign nahi hota.

**Follow-up:** `const val` aur `val` mein farak? `lateinit` kab use karte hain?

---
## 8. What are coroutines?

**Full explanation:** Coroutines are lightweight, structured concurrency units for asynchronous, non-blocking code in Kotlin — not threads; thousands can run on a few threads. A `suspend` function can pause without blocking its thread and resume later. They run in a scope (`viewModelScope`, `lifecycleScope`) that cancels children automatically, preventing leaks. Dispatchers choose the thread pool: `Dispatchers.Main` (UI), `IO` (network/disk), `Default` (CPU work). Structured concurrency means errors and cancellation propagate predictably.

**Code example:**
```kotlin
viewModelScope.launch {
    val user = withContext(Dispatchers.IO) { api.getUser() } // suspends, doesn't block UI
    _uiState.value = user                                     // back on Main
}
```

**In simple words (Hinglish):** Coroutine matlab bina screen freeze kiye peeche kaam karwana — jaise network call — aur result aate hi UI update karna. Code seedha-saadha lagta hai, callback ki jhanjhat nahi.

**Galat jawab:** "Coroutine ek thread hai" ya har jagah `GlobalScope` use karna. Coroutine thread nahi hai, aur `GlobalScope` leak/cancel problems deta hai — sahi scope use karo.

**Follow-up:** `launch` vs `async`? Cancellation kaise kaam karta hai? `suspend` function andar se kaise chalta hai?

---

## 9. What is ViewModel?

**Full explanation:** ViewModel is an Architecture Component that stores and manages UI-related data in a lifecycle-conscious way. It survives configuration changes (rotation, theme change), so data is not re-fetched or lost, and it is cleared (`onCleared()`) only when the owner is permanently destroyed. It should not hold references to Views or Activity Context (leak risk); use `AndroidViewModel` or dependency injection if a Context is truly needed. Typical pattern: ViewModel exposes state (StateFlow/LiveData), UI observes and renders.

**Code example:**
```kotlin
class UserViewModel(private val repo: UserRepository) : ViewModel() {
    private val _user = MutableStateFlow<User?>(null)
    val user: StateFlow<User?> = _user.asStateFlow()

    fun load() {
        viewModelScope.launch { _user.value = repo.getUser() }
    }
}
```

**In simple words (Hinglish):** ViewModel screen ka data sambhalta hai. Phone ghumao (rotate karo) to screen dobara banti hai, lekin ViewModel zinda rehta hai — data gayab nahi hota.

**Galat jawab:** "ViewModel mein Activity ka reference rakh lo." Galat — rotation ke baad purani Activity leak ho jayegi. ViewModel ko View ki khabar hi nahi honi chahiye.

**Follow-up:** ViewModel process death se bachta hai kya? `SavedStateHandle` kya karta hai?

---

## 10. What is LiveData vs StateFlow?

**Full explanation:** Both are observable state holders. **LiveData** is lifecycle-aware: it only notifies active observers and is designed for UI observation from Views/Fragments. **StateFlow** is a Kotlin Flow that always holds a current value, is conflated (slow collectors skip intermediate values), works anywhere in Kotlin (not just UI), and integrates with coroutine operators. Modern guidance: prefer StateFlow in ViewModel, collect in UI with `repeatOnLifecycle` / `collectAsStateWithLifecycle()`. LiveData remains fine in existing View-based code.

**Code example:**
```kotlin
// StateFlow (preferred)
private val _count = MutableStateFlow(0)
val count: StateFlow<Int> = _count.asStateFlow()

// Collecting safely in a Fragment
viewLifecycleOwner.lifecycleScope.launch {
    repeatOnLifecycle(Lifecycle.State.STARTED) {
        viewModel.count.collect { updateUi(it) }
    }
}
```

**In simple words (Hinglish):** Dono UI ko batate hain "data badal gaya, screen update karo". LiveData purana, Android-specific hai; StateFlow naya Kotlin wala hai aur zyada powerful hai.

**Galat jawab:** "StateFlow bina lifecycle care ke collect kar lo." Galat — background mein bhi collect hota rahega, battery/resources waste; `repeatOnLifecycle` use karo.

**Follow-up:** `SharedFlow` kab use karein — events ke liye StateFlow kyun sahi nahi?

---

## 11. What is Jetpack Compose?

**Full explanation:** Jetpack Compose is Android's modern declarative UI toolkit: you describe the UI as functions of state (`@Composable` functions), and when state changes, Compose recomposes only the affected parts. There are no XML layouts and no manual `findViewById` updates. Key ideas: state hoisting (state upar, events neeche), `remember` / `rememberSaveable` for local state, modifiers for layout/styling, and unidirectional data flow from ViewModel. It interoperates with Views via `AndroidView` / `ComposeView`.

**Code example:**
```kotlin
@Composable
fun Counter() {
    var count by remember { mutableIntStateOf(0) }
    Button(onClick = { count++ }) {
        Text("Clicked $count times")
    }
}
```

**In simple words (Hinglish):** Compose mein XML nahi likhte; Kotlin function mein batate ho screen kaisi dikhe. Data badla to screen khud update ho jaati hai.

**Galat jawab:** "Compose mein har recomposition par pura screen dobara banta hai" ya composable ke andar network call karna. Recomposition smart hoti hai, aur side-effects ke liye `LaunchedEffect` hai.

**Follow-up:** Recomposition kab skip hoti hai? `remember` aur `rememberSaveable` mein farak?

---

## 12. What is the difference between RecyclerView and ListView?

**Full explanation:** Both show scrollable lists, but RecyclerView is the modern, flexible successor. It enforces the ViewHolder pattern, recycles item views efficiently, supports multiple layout managers (linear, grid, staggered), item animations, and decorations. With `ListAdapter` + `DiffUtil`, updates are computed as minimal diffs instead of refreshing everything. ListView is limited to a vertical list, makes ViewHolder optional (easy to write janky code), and lacks built-in animations/diffing. In Compose, `LazyColumn` is the equivalent.

**Code example:**
```kotlin
class UserAdapter : ListAdapter<User, UserViewHolder>(DiffCallback) {
    override fun onCreateViewHolder(parent: ViewGroup, viewType: Int): UserViewHolder {
        val view = LayoutInflater.from(parent.context)
            .inflate(R.layout.item_user, parent, false)
        return UserViewHolder(view)
    }
    override fun onBindViewHolder(holder: UserViewHolder, position: Int) {
        holder.bind(getItem(position))
    }
}
```

**In simple words (Hinglish):** Lambi list dikhani hai to RecyclerView purani rows ko recycle karke reuse karta hai — fast aur smooth. ListView purana aur limited hai, naye code mein mat use karo.

**Galat jawab:** "Har item ke liye naya view banao, recycle ki zaroorat nahi." Galat — isse scrolling jank aur memory pressure aata hai; recycling hi RecyclerView ka point hai.

**Follow-up:** `DiffUtil` kaise kaam karta hai? Nested RecyclerView mein performance kaise sambhalein?

---

## 13. How do you store data locally in Android?

**Full explanation:** Choose by data shape: **DataStore** (Preferences or Proto) for small key-value/settings data — the modern replacement for SharedPreferences, coroutine/Flow based and safer. **Room** (SQLite abstraction) for structured, relational data with compile-time checked queries. **Files** (internal/external storage) for media and large blobs. For secrets, use EncryptedSharedPreferences / Keystore-backed storage. Cache network data in Room so the app works offline.

**Code example:**
```kotlin
// DataStore
val Context.dataStore by preferencesDataStore(name = "settings")
val darkMode = context.dataStore.data.map { it[booleanPreferencesKey("dark")] ?: false }

// Room
@Entity data class User(@PrimaryKey val id: Int, val name: String)
@Dao interface UserDao {
    @Query("SELECT * FROM User") fun getAll(): Flow<List<User>>
    @Insert suspend fun insert(user: User)
}
```

**In simple words (Hinglish):** Chhoti settings ke liye DataStore, proper table-wala data ke liye Room database, aur photos/files ke liye file storage. Kaam ke hisaab se sahi dabba chuno.

**Galat jawab:** "Sab kuch SharedPreferences mein daal do" — bade/structured data ke liye woh slow aur unsafe hai; Room/DataStore sahi jawab hai.

**Follow-up:** Room migration kaise likhte hain? Offline-first app ka data flow kaisa hoga?

---

## 14. What is ANR?

**Full explanation:** ANR means "Application Not Responding": the system shows a dialog when the main (UI) thread is blocked too long — e.g. no response to input for ~5 seconds, or a BroadcastReceiver taking too long. Causes: heavy work on the main thread (network, disk, big loops), deadlocks, slow `onCreate()`. Fix: move work to background (coroutines with `Dispatchers.IO/Default`), keep `onReceive()` short, profile with Android vitals / StrictMode, and never block the UI thread waiting on locks or I/O.

**Code example:**
```kotlin
// Galat: main thread par network — ANR ka seedha rasta
// val data = URL(url).readText()

// Sahi:
viewModelScope.launch {
    val data = withContext(Dispatchers.IO) { URL(url).readText() }
    showData(data)
}
```

**In simple words (Hinglish):** Jab app ki screen 5 second tak jam jaati hai aur touch ka jawab nahi deti, Android "App isn't responding" dikha deta hai. Matlab main thread par zyada bojh daal diya.

**Galat jawab:** "ANR matlab app crash ho gaya." Galat — crash alag hai; ANR mein app zinda hai lekin jawab nahi de raha, user wait ya close choose karta hai.

**Follow-up:** ANR traces kaise padhte hain? StrictMode kaise madad karta hai?

---

## 15. What is the difference between `==` and `===` in Kotlin?

**Full explanation:** `==` checks **structural equality** — it calls `equals()` and compares values (null-safe). `===` checks **referential equality** — whether both references point to the exact same object in memory. For data classes, `equals()` compares all primary-constructor properties, so two separate instances with same values are `==` but not `===`. Use `==` almost always; `===` is for identity checks (e.g. singleton verification).

**Code example:**
```kotlin
data class User(val name: String)
val a = User("Adi")
val b = User("Adi")
println(a == b)   // true  — same values
println(a === b)  // false — different objects
println(a === a)  // true  — same object
```

**In simple words (Hinglish):** `==` poochta hai "kya dono ki value ek jaisi hai?" `===` poochta hai "kya dono bilkul wahi ek object hain?" Aam taur par `==` hi use hota hai.

**Galat jawab:** Java wala jawab dena — "`==` reference compare karta hai." Kotlin mein ulta hai: `==` value compare karta hai, `===` reference.

**Follow-up:** Data class ka `equals()` kaise banta hai? `hashCode()` ka contract kya hai?

---

---

## 16. What is the difference between `remember` and `rememberSaveable` in Jetpack Compose?

**Full explanation:** `remember` keeps a value across recompositions while the composable stays in the composition, but it is lost when the Activity is recreated (for example on rotation) or the process is killed. `rememberSaveable` also survives recomposition, and additionally saves the value in the saved instance state, so it survives configuration changes and process death, as long as the value can be stored in a `Bundle` (or a custom `Saver` is provided). Use `remember` for transient UI objects and `rememberSaveable` for user input and UI state that must come back, such as text in a search field or a selected tab.

**Code example:**
```kotlin
@Composable
fun SearchScreen() {
    // Lost on rotation
    var query1 by remember { mutableStateOf("") }

    // Survives rotation and process death
    var query2 by rememberSaveable { mutableStateOf("") }

    TextField(value = query2, onValueChange = { query2 = it })
}
```

**In simple words (Hinglish):** `remember` sirf tab tak yaad rakhta hai jab tak screen zinda hai; phone rotate karo to value gayab. `rememberSaveable` value ko saved state mein bhi rakh deta hai, isliye rotation ya app process kill hone ke baad bhi value wapas mil jaati hai. User ne jo type kiya hai, woh khona nahi chahiye — wahan `rememberSaveable` lagao.

**Galat jawab:** "`rememberSaveable` har cheez hamesha ke liye save kar deta hai, database ki tarah." Galat — yeh sirf saved instance state hai, permanent storage nahi; app ko force-stop / task remove karne par yeh bhi ja sakta hai, aur badi ya non-parcelable values ismein nahi rakhni chahiye.

**Follow-up:** Custom object ko `rememberSaveable` mein kaise save karenge (`Saver` / `@Parcelize`)? `rememberSaveable` aur ViewModel state mein kab kaunsa use karenge?

---

## 17. What is the difference between `StateFlow` and `SharedFlow`?

**Full explanation:** `StateFlow` is a state holder: it always has a current value, new collectors immediately receive the latest value, and equal consecutive values are not re-emitted. It is ideal for UI state. `SharedFlow` is an event stream: it has no initial/current value by default, collectors only receive emissions after they start collecting (unless `replay` is set), and it can emit the same value repeatedly. It is ideal for one-time events such as navigation, toasts and snackbars. In short: state = `StateFlow`, events = `SharedFlow`.

**Code example:**
```kotlin
class HomeViewModel : ViewModel() {
    // UI state — always has a current value
    private val _uiState = MutableStateFlow(UiState.Loading)
    val uiState: StateFlow<UiState> = _uiState.asStateFlow()

    // One-time events — no current value
    private val _events = MutableSharedFlow<String>()
    val events: SharedFlow<String> = _events.asSharedFlow()

    fun onSaveClicked() {
        viewModelScope.launch { _events.emit("Saved successfully") }
    }
}
```

**In simple words (Hinglish):** `StateFlow` ek notice board hai — jo bhi aayega, use latest state turant dikhega. `SharedFlow` ek announcement hai — jo uss time sun raha tha, usi ko suna; baad mein aane wale ko purani announcement dobara nahi sunayi degi. Screen ki halat ke liye `StateFlow`, ek baar wale kaam (toast, navigation) ke liye `SharedFlow`.

**Galat jawab:** "Dono ek hi hain, `SharedFlow` bas `StateFlow` ka naya version hai." Galat — `StateFlow` ke paas hamesha current value hoti hai aur woh duplicate values rokta hai; `SharedFlow` events ke liye hai aur uski koi current value nahi hoti.

**Follow-up:** `SharedFlow` mein `replay` aur `extraBufferCapacity` kya karte hain? One-time event ke liye `Channel` vs `SharedFlow` kab use karenge?

---

## 18. Why do we use a ViewModel? (ViewModel kyun use karte hain?)

**Full explanation:** We use a ViewModel to separate UI logic and screen state from the Activity/Fragment, and to keep that state alive across configuration changes such as rotation. Without a ViewModel, rotation recreates the Activity and loaded data, scroll position and in-progress work can be lost or re-fetched. A ViewModel also gives a clear place for `viewModelScope` coroutines, survives until the screen is permanently finished, and makes UI logic easier to test without an Android UI. It should not hold references to Views, Activities or Contexts that can leak.

**Code example:**
```kotlin
class ProfileViewModel : ViewModel() {
    private val _name = MutableStateFlow("")
    val name: StateFlow<String> = _name.asStateFlow()

    init {
        viewModelScope.launch {
            _name.value = repository.loadName() // not re-run on rotation
        }
    }
}

// In the Activity/Fragment:
val viewModel: ProfileViewModel by viewModels()
```

**In simple words (Hinglish):** Screen rotate hone par Activity dobara banti hai, lekin ViewModel wahi purana rehta hai. Isliye data dobara load nahi hota aur user ka kaam kharab nahi hota. Samjho Activity ek dukaan ka counter hai jo badal sakta hai, aur ViewModel peeche wala register hai jismein hisaab safe rehta hai.

**Galat jawab:** "ViewModel database hai, ismein data hamesha ke liye save ho jaata hai." Galat — process kill ho jaye to ViewModel bhi khatm ho jaata hai; permanent data ke liye database / DataStore chahiye, aur process death ke liye `SavedStateHandle`.

**Follow-up:** ViewModel kab clear hota hai (`onCleared()`)? Activity aur Fragment ke beech ViewModel share kaise karte hain?

---

## 19. What is `DiffUtil` in RecyclerView and why is it used?

**Full explanation:** `DiffUtil` calculates the difference between an old list and a new list and dispatches only the necessary insert, remove, move and update notifications to the adapter, instead of refreshing the whole list with `notifyDataSetChanged()`. This gives correct item animations, avoids rebinding unchanged rows, and keeps scroll position stable. With `ListAdapter`, you provide a `DiffUtil.ItemCallback`: `areItemsTheSame()` checks identity (usually a stable ID) and `areContentsTheSame()` checks whether the displayed data changed. For large lists, the diff calculation should run off the main thread, which `ListAdapter` handles for you.

**Code example:**
```kotlin
object UserDiff : DiffUtil.ItemCallback<User>() {
    override fun areItemsTheSame(old: User, new: User) = old.id == new.id
    override fun areContentsTheSame(old: User, new: User) = old == new
}

class UserAdapter : ListAdapter<User, UserViewHolder>(UserDiff) {
    // onCreateViewHolder / onBindViewHolder as usual
}

// Update the list:
adapter.submitList(newUsers)
```

**In simple words (Hinglish):** Puri list ko dobara banane ki jagah `DiffUtil` sirf yeh dekhta hai ki kya badla — kaunsa item aaya, kaunsa gaya, kaunsa change hua. Sirf utna hi update hota hai, isliye list smooth chalti hai, animation sahi aata hai aur scroll idhar-udhar nahi kudta.

**Galat jawab:** "`notifyDataSetChanged()` hi kaafi hai, `DiffUtil` sirf animation ke liye hai." Galat — `notifyDataSetChanged()` puri list rebind karta hai, animation aur scroll state kharab ho sakte hain, aur performance bhi girti hai.

**Follow-up:** `areItemsTheSame()` aur `areContentsTheSame()` mein galti ho to kya bug aayega? `getChangePayload()` partial update ke liye kaise use hota hai?

---

## 20. What are Activity launch modes in Android?

**Full explanation:** Launch modes control how an Activity instance is created and placed in a task's back stack. `standard` creates a new instance every time. `singleTop` reuses the instance if it is already at the top of the stack, delivering the new intent via `onNewIntent()`. `singleTask` keeps one instance in its task, clearing activities above it. `singleInstance` keeps the activity alone in its own task. Choose based on navigation behaviour: for example `singleTop`/`singleTask` for a home or notification-target screen to avoid duplicate copies stacking up.

**Code example:**
```xml
<activity
    android:name=".MainActivity"
    android:launchMode="singleTop" />

<activity
    android:name=".HomeActivity"
    android:launchMode="singleTask" />
```

```kotlin
override fun onNewIntent(intent: Intent) {
    super.onNewIntent(intent)
    setIntent(intent) // handle the new intent in the existing instance
}
```

**In simple words (Hinglish):** Launch mode batata hai ki jab hum kisi screen ko dobara kholenge to nayi copy banegi ya purani wali hi use hogi. `standard` har baar nayi copy, `singleTop` upar wali copy hi reuse, `singleTask` pure task mein ek hi copy, aur `singleInstance` bilkul akela apne task mein. Galat mode chunoge to back dabane par wahi screen baar-baar dikhegi.

**Galat jawab:** "Launch mode sirf manifest ki setting hai, back stack par iska koi asar nahi hota." Galat — launch mode hi decide karta hai ki back stack mein kitni copies hongi aur Back dabane par user kahan jayega.

**Follow-up:** `singleTask` aur `singleInstance` mein kya farak hai? Intent flags (`FLAG_ACTIVITY_CLEAR_TOP`, `FLAG_ACTIVITY_SINGLE_TOP`) launch mode ko kaise override karte hain?

---

## Get the complete kit

Full PDF kit with detailed answers, code examples, Hinglish explanations and follow-up questions:

https://topmate.io/nityagstudio/2476330
