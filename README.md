# PECD - Android Firebase and SharedPreferences lab

**Programming Energy Constrained Devices · FRI, University of Ljubljana**

**Updated 17 December 2026 · Kotlin · Android Studio · XML Views**

Firebase provides backend services for mobile and web applications. In this lab, we will build a small Android application that saves text on the device and uploads it to **Firebase Realtime Database**.

We will use **SharedPreferences** for local storage. This lets us distinguish two separate operations: saving something on the phone and sending it to a remote database.

## What is Firebase Realtime Database?

Realtime Database is a cloud-hosted NoSQL database. Data is organized as a JSON tree: a location can contain a value or a group of child locations. Applications can write to the tree and listen for changes.

For this exercise, remember three useful properties:

- You can inspect the database in the Firebase console while the application is running.
- `push()` creates a new child with a generated key. Repeated uploads therefore create separate entries.
- A write is asynchronous. Calling `setValue()` starts the operation; a completion callback tells us whether the server accepted it. If the device is offline, the SDK can keep a write pending and send it after reconnection while the application remains running.

## What are we going to build?

The screen contains an input field, three buttons, and a text display:

| Control | What it does |
| --- | --- |
| **Add** | Appends the input to text saved in SharedPreferences |
| **Read** | Reads the saved text and displays it |
| **Write DB** | Uploads a value to Realtime Database; the final exercise uploads the saved text |

We will first send a fixed `Hello, Firebase!` message. Then we will add local storage and connect the two parts.

## Step-by-step implementation

### Step 1: Create a new Android project

1. In Android Studio, create a project using **Empty Views Activity**.
2. Select **Kotlin** and a minimum SDK of **API 24 or higher**.
3. For the classroom example, use the application ID `si.unilj.fri.firebaseexample`. If you choose another ID, use that same value when registering the app in Firebase.
4. Run the initial app once on an emulator or device.

Use the XML Views template: the code below uses `activity_main.xml` and `findViewById()`.

### Step 2: Connect your app to Firebase

#### 2.1 Create a Firebase project

1. Open the [Firebase console](https://console.firebase.google.com/).
2. Select **Create a new Firebase project** and enter a project name.
3. For this exercise, the Google Developer Programme, Gemini assistance, and Google Analytics are optional. The screenshot project was created with these options switched off.
4. Create the project and open its overview.

![Current Firebase project-creation screen](assets/screenshots/01-create-firebase-project.png)

*Figure 1. Creating the dedicated PECD demonstration project. Your project name and generated project ID can differ.*

Firebase creates an underlying Google Cloud project. You can also open the [Google Cloud Console](https://console.cloud.google.com/) and select that project using the project selector at the top. The display name, project ID, and Android application ID have different purposes:

| Name | Example | Meaning |
| --- | --- | --- |
| Project display name | `PECD Firebase Lab 2026` | A readable name in the consoles |
| Google Cloud / Firebase project ID | `pecd-firebase-lab-2026` | Identifies the backend project |
| Android application ID | `si.unilj.fri.firebaseexample` | Identifies the Android application registered in that project |

![The Firebase project in Google Cloud Console](assets/screenshots/06-google-cloud-project.png)

*Figure 2. The same project in Google Cloud Console. Match the project ID when switching between consoles. This lab uses Realtime Database in Firebase; it does not require setting up OAuth credentials in Google Cloud Console.*

#### 2.2 Create a Realtime Database

1. In Firebase, open **Databases and storage → Realtime Database**. It may also appear under project shortcuts after you use it.
2. Click **Create database** and select a database location. Use the European location offered for the classroom example.
3. Review the initial Security Rules options. For this exercise, use a disposable classroom database containing only dummy text and select **Start in Test mode**. This temporarily allows anyone with the database URL to read and write data; check the expiry date shown in the console and restrict the database again after the exercise. **Locked mode** rejects this exercise's unauthenticated app writes.
4. Finish setup and copy the database URL from the **Data** tab.

![Realtime Database setup and Security Rules options](assets/screenshots/02-create-realtime-database.png)

*Figure 3. Database setup in the current Firebase console. Locked mode is selected initially; choose Test mode for the disposable classroom exercise described above.*

A European URL has a form such as:

```text
https://YOUR-DATABASE-NAME.europe-west1.firebasedatabase.app
```

Copy the actual URL from your console. Do not construct it from the display name.

#### 2.3 Register the Android application

1. From **Project Overview**, select **Add app → Android**.
2. Enter the **Android package name / application ID** from your module's `app/build.gradle.kts`.
3. Optionally enter an app nickname, then register the app. A SHA certificate fingerprint is not needed for this simple Realtime Database exercise.
4. Download `google-services.json` and place it directly inside the project's `app/` directory.

![Registering an Android application with Firebase](assets/screenshots/03-register-android-app.png)

*Figure 4. Register the application ID used by your Android project.*

![Downloading the Android Firebase configuration](assets/screenshots/04-download-google-services.png)

*Figure 5. Download the configuration for your own registered app and place it at `app/google-services.json`.*

The configuration filename must remain `google-services.json`, without a suffix such as `(1)`. It connects this Android app to the selected Firebase project. Each student should use the configuration for their own project.

**Alternative connection workflow:** Android Studio still provides **Tools → Firebase**. You can connect the app and add Realtime Database through its assistant. Whichever workflow you use, check the configuration file, Gradle plugin, and dependency below.

#### 2.4 Add the Firebase SDK and sync Gradle

The example project uses a version catalog. In `gradle/libs.versions.toml`, merge the following entries into the existing sections. Do not create a second `[versions]`, `[libraries]`, or `[plugins]` section.

```toml
[versions]
googleGmsGoogleServices = "4.4.4"
firebaseDatabase = "22.0.1"

[libraries]
firebase-database = { group = "com.google.firebase", name = "firebase-database", version.ref = "firebaseDatabase" }

[plugins]
google-gms-google-services = { id = "com.google.gms.google-services", version.ref = "googleGmsGoogleServices" }
```

In the project-level `build.gradle.kts`, make the plugin available:

```kotlin
plugins {
    // Keep the existing Android and Kotlin entries.
    alias(libs.plugins.google.gms.google.services) apply false
}
```

In **app-level** `app/build.gradle.kts`, apply the plugin and add the library:

```kotlin
plugins {
    // Keep the existing Android and Kotlin entries.
    alias(libs.plugins.google.gms.google.services)
}

dependencies {
    // Keep the existing Android UI dependencies.
    implementation(libs.firebase.database)
}
```

These are the versions used by the classroom example, rather than a claim that they are the latest releases. The dependency is the main `firebase-database` module. New integrations should use main Firebase modules; the separate `-ktx` modules are no longer maintained.

If your project uses direct dependency declarations instead of a catalog, the equivalent database dependency is:

```kotlin
implementation("com.google.firebase:firebase-database:22.0.1")
```

Use ordinary straight quotation marks and Kotlin DSL syntax in `.gradle.kts` files. Choose one dependency style and avoid duplicate entries. Click **Sync Now**.

**Checkpoint:** Gradle sync completes, and the Firebase imports are recognized.

### Step 3: Add the internet permissions

In `app/src/main/AndroidManifest.xml`, add these as children of `<manifest>`, before `<application>`:

```xml
<uses-permission android:name="android.permission.INTERNET" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

These are manifest permissions. The app does not show a runtime permission dialogue for them.

### Step 4: Prepare activity_main.xml

Use one input field, three buttons, and a TextView, as in the original exercise. Keep these IDs consistent with the Kotlin code:

| View | ID | Displayed text |
| --- | --- | --- |
| TextInputEditText | `textInputEditText` | Hint: Enter text |
| Button | `button` | Add |
| Button | `button2` | Read |
| Button | `button3` | Write DB |
| TextView | `textView` | Saved text will appear here |

Use the [provided layout](starter/activity_main.xml) as `app/src/main/res/layout/activity_main.xml`. It uses the example app's existing Material theme and arrangement.

The layout and code use string resources. Add these entries to `app/src/main/res/values/strings.xml`, merging them into the existing `<resources>` element and retaining your own `app_name` if it differs:

```xml
<resources>
    <string name="app_name">FirebaseExample</string>
    <string name="enter_text_hint">Enter text</string>
    <string name="add_button">Add</string>
    <string name="read_button">Read</string>
    <string name="write_db_button">Write DB</string>
    <string name="saved_text_placeholder">Saved text will appear here</string>
    <string name="no_saved_text">No text saved yet</string>
    <string name="enter_text_first">Please enter some text first</string>
    <string name="saved_locally">Text saved locally</string>
    <string name="save_before_upload">Tap Add to save text before uploading</string>
    <string name="upload_started">Uploading…</string>
    <string name="upload_succeeded">Value uploaded to Firebase</string>
    <string name="upload_failed">Upload failed: %1$s</string>
</resources>
```

**Checkpoint:** Run the app and confirm that all three buttons, the input field, and the text display are visible. Button actions will be added next.

### Step 5: Send a first message to Firebase

#### 5.1 Imports and class fields

In `MainActivity.kt`, keep the generated activity and edge-to-edge setup. Add the imports used by this lab:

```kotlin
import android.content.Context
import android.content.SharedPreferences
import android.util.Log
import android.widget.Button
import android.widget.EditText
import android.widget.TextView
import android.widget.Toast
import androidx.core.content.edit
import com.google.firebase.FirebaseApp
import com.google.firebase.database.DatabaseReference
import com.google.firebase.database.FirebaseDatabase
```

Inside `MainActivity`, before `onCreate()`, add:

```kotlin
companion object {
    private const val TAG = "FirebaseExample"
    private const val PREF_NAME = "MyPreferences"
    private const val KEY_ONE = "ONE"
    private const val NODE_NAME = "Test"
    private const val DATABASE_URL = "PASTE_YOUR_REALTIME_DATABASE_URL_HERE"
}

private lateinit var databaseReference: DatabaseReference
```

Replace `DATABASE_URL` with the URL copied from the **Realtime Database Data** tab. In particular, use the explicit URL for a European database instead of relying on `getInstance()` without an argument.

#### 5.2 Initialize the database and connect Write DB

In `onCreate()`, **after** `setContentView(...)` and the generated window-insets block, add:

```kotlin
FirebaseApp.initializeApp(this)
val firebaseDatabase = FirebaseDatabase.getInstance(DATABASE_URL)
databaseReference = firebaseDatabase.getReference(NODE_NAME)

val btnWriteDB = findViewById<Button>(R.id.button3)
btnWriteDB.setOnClickListener { writeFirebase() }
```

`getReference("Test")` selects the `/Test` branch of the JSON tree. You can use another node name, but keep the name consistent when inspecting the console.

#### 5.3 Implement writeFirebase()

Add this complete method **inside the class, outside `onCreate()`**:

```kotlin
private fun writeFirebase() {
    val stringValue = "Hello, Firebase!"
    Toast.makeText(this, R.string.upload_started, Toast.LENGTH_SHORT).show()

    databaseReference.push().setValue(stringValue)
        .addOnSuccessListener {
            Log.d(TAG, "Firebase upload completed")
            Toast.makeText(this, R.string.upload_succeeded, Toast.LENGTH_SHORT).show()
        }
        .addOnFailureListener { error ->
            Log.e(TAG, "Firebase upload failed", error)
            Toast.makeText(
                this,
                getString(R.string.upload_failed, error.localizedMessage ?: error.toString()),
                Toast.LENGTH_LONG
            ).show()
        }
}
```

`push()` creates a new child; `setValue()` writes its value. **Uploading…** means the operation has started. The success message is shown only when the Firebase write task succeeds. A write can remain pending while offline, so an immediate lack of a success message is not itself a reported failure.

#### 5.4 Test it

1. Run the app with network access.
2. In Firebase Console, open **Realtime Database → Data**.
3. Click **Write DB** once.
4. Check the app's completion message and expand `/Test` in the console.
5. Click again. A second generated child should appear.

![The current Realtime Database Data tab](assets/screenshots/05-realtime-database-data.png)

*Figure 6. The Data tab shows the database URL and JSON tree. Your exercise should create a `Test` branch containing generated keys and uploaded strings.*

**Checkpoint:** You can identify a newly uploaded value in the console. The button being clicked alone does not establish that the database accepted it.

### Step 6: Save and read text using SharedPreferences

Now we will store input on the device. This part works independently of the cloud connection.

#### 6.1 Initialize local storage

Add this field beside `databaseReference`:

```kotlin
private lateinit var sharedPreferences: SharedPreferences
```

In `onCreate()`, after the Firebase initialization, add:

```kotlin
sharedPreferences = getSharedPreferences(PREF_NAME, Context.MODE_PRIVATE)

val btnWrite = findViewById<Button>(R.id.button)
val btnRead = findViewById<Button>(R.id.button2)
btnWrite.setOnClickListener { addToSharedPref() }
btnRead.setOnClickListener { readFromSharedPref() }
```

`PREF_NAME` identifies the preferences file. `KEY_ONE` identifies the value inside it. `MODE_PRIVATE` makes the preferences private to this app.

#### 6.2 Implement Add

Add the following complete method beside `writeFirebase()`:

```kotlin
private fun addToSharedPref() {
    val editText = findViewById<EditText>(R.id.textInputEditText)
    val text = editText.text.toString().trim()
    if (text.isEmpty()) {
        Toast.makeText(this, R.string.enter_text_first, Toast.LENGTH_SHORT).show()
        return
    }

    val currentValue = sharedPreferences.getString(KEY_ONE, "").orEmpty()
    val newValue = if (currentValue.isEmpty()) text else "$currentValue,$text"
    sharedPreferences.edit {
        putString(KEY_ONE, newValue)
    }
    Toast.makeText(this, R.string.saved_locally, Toast.LENGTH_SHORT).show()
}
```

The first entry is saved without a leading comma. Subsequent entries are appended, for example `first,second`. The AndroidX Kotlin `edit { ... }` extension calls `apply()` automatically by default: it updates the preferences in memory immediately and writes them to disk asynchronously.

#### 6.3 Implement Read

```kotlin
private fun readFromSharedPref() {
    val textView = findViewById<TextView>(R.id.textView)
    val savedText = sharedPreferences.getString(KEY_ONE, "").orEmpty()
    textView.text = savedText.ifEmpty { getString(R.string.no_saved_text) }
}
```

Read gets the stored value, rather than taking the current contents of the input field.

#### 6.4 Test it

1. Enter `first`, click **Add**, then **Read**. The TextView should display `first`.
2. Replace the input with `second`, click **Add**, then **Read**. It should display `first,second`.
3. Close and reopen the app, then click **Read** again. The saved value should remain.
4. Try adding an empty or whitespace-only input. The app should ask for text.

> **A note on modern Android:** SharedPreferences is retained here to teach simple local key-value storage. For new applications, Android recommends DataStore, which uses coroutines and Flow. The local-versus-cloud distinction in this exercise is the same.

## Assignment: Upload the saved text

Modify `writeFirebase()` so it uploads the value from SharedPreferences instead of the fixed `Hello, Firebase!` string.

Your implementation should:

1. Read the stored text using the same preferences file and key as **Add** and **Read**.
2. If no text has been saved, show the `save_before_upload` message and stop without starting an upload.
3. Upload the stored text using the existing generated-child write and completion listeners.

Test the complete chain:

1. Enter text and select **Add**.
2. Select **Read** to verify the locally stored value.
3. Select **Write DB** and verify the same value in Firebase Console.
4. Change the input **without clicking Add**, then select **Write DB**. The uploaded value should still be the previously saved text.
5. Reopen the app, select **Read**, and upload again.

Be ready to explain what each button does, where the data lives after each operation, and why a cloud upload needs a completion callback.

Happy coding!

## If it does not work

| What you see | What to check |
| --- | --- |
| Firebase initialization or database-URL error | `app/google-services.json` belongs to this application ID; `DATABASE_URL` is the actual Realtime Database URL |
| Permission denied during upload | The Realtime Database Rules permit the exercise's unauthenticated write and any test-mode deadline has not expired |
| Nothing appears after uploading | Correct project, correct database, network connectivity, `/Test` node, and the completion/error message in Logcat |
| An unresolved `R.id` reference | Use `textInputEditText`, `button`, `button2`, `button3`, and `textView` consistently |
| “Please enter some text first” | Enter non-whitespace input before selecting Add |
| After the final assignment, the uploaded text differs from the input field | Write DB should upload the saved value; select Add first to save new input |
| A Gradle syntax error | Use Kotlin DSL syntax and straight quotes; add catalog entries to existing sections and avoid duplicate declarations |

## Starter resources and sources

- [Starter layout](starter/activity_main.xml). Create the Android Studio project yourself and add the string resources shown in Step 4.
- Adapted from the original PECD course handout, which is partially based on the [GeeksforGeeks Firebase exercise](https://www.geeksforgeeks.org/how-to-save-data-to-the-firebase-realtime-database-in-android/).
- [Firebase Android setup](https://firebase.google.com/docs/android/setup), [Realtime Database setup](https://firebase.google.com/docs/database/android/start), and [read/write operations](https://firebase.google.com/docs/database/android/read-and-write).
- [Firebase main-module/KTX migration](https://firebase.google.com/docs/android/kotlin-migration) and [Android SharedPreferences documentation](https://developer.android.com/training/data-storage/shared-preferences).

Console screenshots were captured from a fresh course demonstration project on 17 December 2026. Account photos and the numeric project number have been redacted. Project names, IDs, and screen details may differ in your own console.
