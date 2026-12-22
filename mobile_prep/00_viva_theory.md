# Viva Theory Topics — Detailed Guide (Units I–VI)

This guide explains every major theoretical concept in plain language, including **what it is**, **why we use it**, and **quick examples/analogies** you can say in a viva.

---

## Unit I — Introduction to iPhone, iOS & Swift

### 1. Difference between iOS and macOS
Both are built by Apple and share the same core Unix foundation, but they are designed for very different devices:
- **iOS** runs on iPhone and iPad. It is **touch-first**, designed for smaller screens and limited battery life. Apps run inside a strict **sandbox** (one app cannot freely read another app's files), and apps are normally installed only through the **App Store**.
- **macOS** runs on Mac computers. It is designed for **mouse, trackpad, and keyboard** with large screens, multiple resizable windows, and broader file-system access. Users can install apps from the App Store **or** directly from the internet (e.g., `.dmg` files).

### 2. Variables (`var`) vs Constants (`let`)
- **`var` (Mutable)**: Use when the value is expected to change while the program runs (e.g., `var score = 0` in a game).
- **`let` (Immutable)**: Use when the value should never change after being set (e.g., `let pi = 3.14` or `let birthYear = 2004`).
- **Why prefer `let`?** It prevents accidental bugs where code modifies a value that shouldn't change, and it lets the Swift compiler optimize your program.

### 3. Value Type vs Reference Type (`struct` vs `class`)
This is one of the **most common viva questions**:
- **`struct` (Value Type)**: When you assign a struct to a new variable (`var b = a`), Swift makes a **brand-new copy**. Changing `b` does **not** affect `a`. Think of it like photocopying a document and writing on the copy. Structs do **not** support inheritance and are usually stored on the **stack** (fast).
- **`class` (Reference Type)**: When you assign a class object to a new variable (`var b = a`), both variables point to the **exact same object in memory**. Changing `b` **also** changes `a`. Think of it like two people editing the same Google Doc. Classes **support inheritance** and are stored on the **heap**.

### 4. What is `enum` (Enumeration)?
An `enum` defines a custom type that can only hold one of a fixed set of related values (called **cases**).
- Example: `enum Direction { case north, south, east, west }`.
- **Why use it?** Instead of using error-prone strings like `"nroth"` (typo bug!), an enum forces you to use valid options only. Swift's `switch` statement also checks that you didn't forget any case.

### 5. What is `guard`?
`guard` is a control-flow statement used for **early exit**. It checks a condition that *must* be true to continue running the function.
- If the condition is **false** (or an optional is `nil`), the `else` block runs and **must exit** the current scope (using `return`, `break`, `continue`, or `throw`).
- **Why use it instead of `if`?** It avoids deeply nested `if { if { if { ... } } }` ("pyramid of doom") and keeps the "happy path" code clean and readable. Also, variables unwrapped with `guard let` stay usable for the *rest* of the function.

### 6. What is a Closure?
A closure is a **self-contained block of code** (like an anonymous function or lambda) that you can store in a variable, pass into another function, and run later.
- In iOS, closures are heavily used as **completion handlers** — e.g., "download this image, and *when you finish*, run this closure to put it in the `UIImageView`," or "when the user taps OK on an alert, run this closure."

### 7. Arrays vs Dictionaries
- **Array (`[Type]`)**: An **ordered** list of values of the same type, accessed by a numeric index starting at `0` (e.g., `fruits[0]`). Use when order matters.
- **Dictionary (`[Key: Value]`)**: An **unordered** collection of key-value pairs (e.g., `["Math": 90, "Swift": 95]`). Access values by their unique key (`marks["Swift"]`). Reading a dictionary returns an **Optional** because the key might not exist.

### 8. OOP Concepts in Swift
- **Encapsulation**: Bundling data (properties) and methods together inside a class/struct, and hiding internal details using `private`.
- **Abstraction**: Exposing only what is necessary to use an object while hiding complex implementation details.
- **Inheritance**: A child class reuses and extends properties/methods of a parent class (supported by **classes only**, not structs).
- **Polymorphism**: Same method name behaving differently depending on the object — achieved via method overriding (`override`) and protocols.

---

## Unit II — MVVM Architecture & Xcode

### 1. What is MVVM Architecture?
MVVM stands for **Model–View–ViewModel**. It is a design pattern that separates your app into three clear layers so code is easier to read, maintain, and test:
- **Model**: Pure data structures and raw data logic (e.g., `struct User { let name: String }`). It knows nothing about buttons or labels.
- **View**: What the user actually sees and taps (`Main.storyboard`, `UIViewController`, labels, buttons). It should be "dumb" — it only displays data and forwards user taps.
- **ViewModel**: The middleman between Model and View. It takes raw data from the Model, formats/processes it (e.g., turning `name: "Asha"` into `"Hello, Asha!"`), and exposes it to the View.
- **Why use MVVM?** Without it, everything gets dumped into the `ViewController` (often called "Massive View Controller"). With MVVM, UI code and logic stay cleanly separated.

### 2. Key Parts of Xcode
- **Workspace Window**: The main window where you write Swift code and design screens.
- **Navigator Pane (Left)**: Shows your project folder structure, files, search results, compiler errors/warnings, and breakpoints.
- **Utility / Inspector Pane (Right)**: Lets you inspect and edit the currently selected UI element.
- **Interface Builder**: The visual drag-and-drop editor used for `.storyboard` files.
- **Attribute Inspector**: A tab inside the right pane where you change visual properties like text, font size, color, placeholder, or table cell identifier.
- **Simulator**: A virtual iPhone running on your Mac so you can test apps without needing a physical phone.

### 3. `@IBOutlet` vs `@IBAction`
Both connect your Storyboard UI to your Swift code:
- **`@IBOutlet`**: A *reference* (variable) pointing to a UI element on the screen so your code can **read or change** it (e.g., `greetingLabel.text = "Hi"`).
- **`@IBAction`**: A *function* triggered when the user **interacts** with a UI element (e.g., tapping a `UIButton`, toggling a `UISwitch`, dragging a `UISlider`).

### 4. What is `AppDelegate`?
`AppDelegate` manages **app-level** lifecycle events for the entire application — such as when the app finishes launching (`didFinishLaunchingWithOptions`), moves to the background (e.g., user presses Home), returns to the foreground, or is about to terminate.

### 5. `UIViewController` Life Cycle (Order of Calls)
Every screen (`UIViewController`) goes through these methods in order:
1. **`viewDidLoad()`**: Called **once** when the view is first loaded into memory. Do one-time setup here (e.g., setting `delegate`, `dataSource`, initial text).
2. **`viewWillAppear(_:)`**: Called **every time** right before the screen is about to appear on the display (good for refreshing data).
3. **`viewDidAppear(_:)`**: Called right **after** the screen is fully visible to the user (good for starting animations or timers).
4. **`viewWillDisappear(_:)`**: Called right **before** the user leaves the screen (good for saving drafts or hiding keyboards).
5. **`viewDidDisappear(_:)`**: Called right **after** the screen is no longer visible (good for stopping heavy tasks).

---

## Unit III — UIKit Controls & Navigation

### 1. Common UIKit Controls (What each does)
- **`UIButton`**: Interactive button that triggers an action when tapped.
- **`UITextField`**: **Single-line** text input (e.g., name, email, password). Supports placeholders, keyboard types (`.numberPad`, `.emailAddress`), and `isSecureTextEntry` for passwords.
- **`UITextView`**: **Multi-line**, scrollable text box (e.g., comments, notes, terms & conditions).
- **`UISwitch`**: Binary On/Off toggle switch (e.g., Dark Mode on/off).
- **`UIImageView`**: Displays static or animated images (including built-in SF Symbols).
- **`UISegmentedControl`**: A horizontal bar of 2 or more segments where only one can be selected at a time (e.g., Day / Week / Month).
- **`UISlider`**: Lets the user smoothly drag a thumb to pick a numeric value between a min and max (e.g., volume, brightness).
- **`UIProgressView`**: Read-only horizontal bar showing how much of a task is done, from `0.0` (0%) to `1.0` (100%).

### 2. Keyboard Handling
On iOS, the on-screen keyboard does not automatically close when you finish typing. You dismiss it using:
- `view.endEditing(true)` — tells whichever text field/view inside the view is currently active to give up focus and close the keyboard.
- `textField.resignFirstResponder()` — closes the keyboard specifically for that text field.

### 3. Alert vs Action Sheet (`UIAlertController`)
Both use `UIAlertController`:
- **Alert (`.alert`)**: Pops up in the **center** of the screen to demand the user's attention for critical messages or confirmations (e.g., "Delete this photo?").
- **Action Sheet (`.actionSheet`)**: Slides up from the **bottom** of the screen showing a list of choices related to the current action (e.g., "Take Photo / Choose from Library / Cancel").
- *Viva tip:* Mention that the old `UIAlertView` and `UIActionSheet` classes are **deprecated** and were replaced by `UIAlertController`.

### 4. Segue vs `UINavigationController`
- **Segue**: A transition arrow drawn in Storyboard connecting one screen to another. You can trigger it automatically from a button or manually in code with `performSegue(withIdentifier:sender:)`.
- **`UINavigationController`**: A container that manages a **stack** of screens (like a stack of cards). `pushViewController` puts a new screen on top (with a smooth slide animation and an automatic **Back** button); `popViewController` removes it and goes back.

### 5. Passing Data Between View Controllers
To send data from Screen A to Screen B:
1. Create a property on Screen B (e.g., `var receivedName: String = ""`).
2. Before Screen B appears (inside `prepare(for segue:sender:)` for segues, or right before `pushViewController` in code), set `destination.receivedName = nameField.text ?? ""`.
3. Inside Screen B's `viewDidLoad()`, display `receivedName` on a label.

---

## Unit IV — TableViews

### 1. What is `UITableView`?
A `UITableView` displays data as a **vertically scrolling, single-column list of rows** (called cells). Examples: Settings app, Contacts list, WhatsApp chat list.

### 2. `UITableViewDataSource` vs `UITableViewDelegate`
Always know this difference for vivas:
- **`UITableViewDataSource`** answers **"WHAT data should be shown?"**
  - `numberOfSections(in:)` — how many groups.
  - `tableView(_:numberOfRowsInSection:)` — how many rows in each group.
  - `tableView(_:cellForRowAt:)` — what text/image goes inside each row.
- **`UITableViewDelegate`** answers **"HOW should it look and behave?"**
  - `tableView(_:didSelectRowAt:)` — what happens when the user taps a row (e.g., push a detail screen).
  - Row height, custom header/footer views, swipe actions.

### 3. Why do we use `dequeueReusableCell` (Cell Reuse)?
If your table has 10,000 contacts, creating 10,000 cell objects would waste huge amounts of RAM and lag the phone. Instead, iOS only creates enough cells to fill the screen (~10–15). When a cell scrolls off the top, it is placed in a **reuse queue** and recycled for the new row entering at the bottom via `dequeueReusableCell(withIdentifier:for:)`.

### 4. Grouped & Indexed Sections
- **Grouped Style**: Visually separates sections into rounded/shaded groups with space between them (like the iOS Settings app).
- **Indexed Sections**: Adds the A–Z quick-jump sidebar on the right edge (like the Contacts app) using `sectionIndexTitles(for:)`.

### 5. Headers, Footers & Navigation
- Use `titleForHeaderInSection` to show a heading above a section and `titleForFooterInSection` to show a note below it.
- In `didSelectRowAt`, you can read the tapped item from your array using `indexPath.section` and `indexPath.row`, then push a detail ViewController onto the `navigationController`.

---

## Unit V — Project Templates, Auto Layout, Media & SQLite

### 1. What is Auto Layout?
Auto Layout is Apple's **constraint-based layout system**. Instead of hardcoding fixed pixel coordinates (which would break on smaller/larger iPhones), you define **rules (constraints)** like:
- "Keep this label centered horizontally and vertically."
- "Keep this button 20 points above the bottom edge."
- "Pin this TableView to all 4 edges of the screen (`0, 0, 0, 0`)."

This makes your UI **responsive** across every iPhone size and both portrait/landscape orientations.

### 2. `UITableView` vs `UICollectionView`
- **`UITableView`**: Strictly a **single vertical column** of rows (best for lists like Settings or Messages).
- **`UICollectionView`**: A **flexible layout** that can display grids, multi-column layouts, horizontal carousels, or custom layouts (best for Photos app, app stores, shopping product grids).

### 3. `UITabBar` vs `UIToolbar`
- **`UITabBar`**: Appears at the bottom of the screen to **switch between major top-level sections** of an app (e.g., Home, Search, Profile in Instagram). Managed by `UITabBarController`.
- **`UIToolbar`**: Appears at the bottom of a single screen to show **action buttons for the current screen** (e.g., Share, Delete, Edit, Save in Mail/Notes).

### 4. Playing Audio & Video (`AVKit` / `AVFoundation`)
- **`AVPlayer`** (from `AVFoundation`): The core engine that loads and plays audio or video files (local or streamed from an HTTPS URL).
- **`AVPlayerViewController`** (from `AVKit`): A ready-made full-screen video player UI that gives you Play/Pause, scrubbing bar, volume, and fullscreen controls automatically.

### 5. What is SQLite? (Theory Only)
- **SQLite** is a **lightweight, serverless, file-based relational database** embedded directly inside your iOS app.
- Unlike MySQL or PostgreSQL, it does **not** need a separate database server running — the entire database is just a single `.sqlite` file stored inside the app's sandboxed documents folder.
- You interact with it using standard SQL queries (`CREATE TABLE`, `INSERT`, `SELECT`, `UPDATE`, `DELETE`) to persist structured data offline even after the app is closed.

---

## Unit VI — Web Services, MapKit & WKWebView

### 1. What is MapKit?
`MapKit` is Apple's built-in framework for adding interactive maps inside an iOS app:
- **`MKMapView`**: The map view you drag onto the Storyboard. Supports panning, zooming, satellite/standard views.
- **`CLLocationCoordinate2D`**: Represents a point on Earth using `latitude` and `longitude`.
- **`MKCoordinateRegion`**: Defines *where* the map is centered and *how far* to zoom in (in meters).
- **`MKPointAnnotation`**: A pin/marker dropped on the map with a `title`.
- **`MKMapViewDelegate`**: Lets your code monitor changes — for example, `regionDidChangeAnimated` runs every time the user drags or zooms the map.

### 2. What is `WKWebView`?
`WKWebView` (from the `WebKit` framework) is a modern browser component that lets you display live web pages inside your app using a `URLRequest`.
- It replaced the older, deprecated `UIWebView`.
- **Why is it better?** It runs web content in a **separate process** (so a slow website won't freeze or crash your app) and uses Apple's fast Nitro JavaScript engine.
- *Security note:* iOS requires **HTTPS** URLs by default (App Transport Security). Plain `http://` URLs are blocked unless explicitly allowed in `Info.plist`.
