# Flight Info 

A small Android app (Kotlin) that uses Skyscanner's **Backpack** UI library
to show three cards: flight number, departure (airport code + time), and
arrival (airport code + time).

## ⚠️ Important — read this first

The exact Backpack component names, XML attributes, and text style names
(`BpkCardView`, `cornerStyle`, `@style/bpkTextHeading1`, etc.) used in this
project are based on what's shown in the task PDF and Backpack's general
conventions — I don't have live access to Backpack's current documentation
to verify every attribute name and style name is exactly right for v43.0.0.
**Once you open this in Android Studio and sync Gradle, check the
Backpack docs / autocomplete for the exact component and style names** and
adjust `activity_main.xml` if anything doesn't resolve. Autocomplete in
Android Studio (Ctrl+Space) will show you the real available styles once
the dependency is synced.

## Recommended setup (avoids Gradle wrapper headaches)

Rather than trying to open this raw folder directly (Android Studio
projects need a Gradle wrapper — `gradlew`, `gradle-wrapper.jar` — which
isn't practical to hand-generate as plain text), the safest path is:

1. Open Android Studio → **New Project** → **Empty Activity** (Phone and
   Tablet) → Language: **Kotlin** → Minimum SDK: **API 33 (Tiramisu)**.
   Name it whatever you like (e.g. "Flight Info").
2. Let it finish initializing and syncing.
3. Copy these files from this project **into** your new Android Studio
   project, overwriting the generated versions:
   - `app/build.gradle` → add the Backpack dependency line into your
     generated file's `dependencies { }` block (don't just overwrite the
     whole file — your generated one has the right plugin versions for
     your Android Studio install):
     ```
     implementation 'net.skyscanner.backpack:backpack-android:43.0.0'
     ```
   - `app/src/main/res/layout/activity_main.xml` → replace your generated
     one with this file
   - `app/src/main/java/.../MainActivity.kt` → replace your generated one
     (just make sure the `package` line matches your project's actual
     package name)
4. Click **Sync Now** when prompted.
5. Hit the green **Run** button to launch it on the emulator.

## What's in this folder anyway?

I've still included a full project skeleton (`settings.gradle`,
`build.gradle`, manifest, layout, activity) so you can see exactly what
every file should contain and copy from it — just don't expect `git clone`
+ open-in-Android-Studio to work out of the box without the wrapper files.

## Submitting

Once your UI looks right (three cards: flight number, departure, arrival),
push the project to a public GitHub repo the same way as your last task:

```bash
cd your-project-folder
git init
git add .
git commit -m "Flight info UI with Backpack components"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/flight-info.git
git push -u origin main
```

Or use the GitHub web upload method (drag files into a new repo) if you'd
rather skip the command line — same as before.
