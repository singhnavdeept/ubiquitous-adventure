# Unit II — MVVM Architecture, Lifecycle & Xcode Storyboard

## Step-by-Step Setup in Xcode (Using Storyboard)
1. Open **Xcode → File → New → Project…**
2. Select **iOS → App** and click **Next**.
3. Fill in:
   - **Product Name**: `Unit2MVVM`
   - **Interface**: **Storyboard**
   - **Language**: **Swift**
4. Click **Next → Create**.
5. In the **Navigator Pane (Left)**, click **`Main.storyboard`**.
6. Click the **`+` (Library)** button at the top-right corner of Xcode.
7. Drag a **Label** onto the screen (center it).
8. Drag a **Button** below the Label. In the **Attribute Inspector (Right Pane)**, change its Title to `Show Greeting`.
9. Open the **Assistant Editor** (top-right icon with two overlapping circles, or press `Control + Option + Command + Enter`) so `Main.storyboard` and `ViewController.swift` sit side by side.
10. **Create `@IBOutlet` for Label**:
    - Hold **Control (`Ctrl`)**, click the **Label**, and drag into `ViewController.swift` just *below* `class ViewController: UIViewController {`.
    - Release → Connection: **Outlet**, Name: `greetingLabel` → click **Connect**.
11. **Create `@IBAction` for Button**:
    - Hold **Control (`Ctrl`)**, click the **Button**, and drag into `ViewController.swift` *above* the closing `}`.
    - Release → Connection: **Action**, Name: `showGreetingTapped`, Type: `UIButton` → click **Connect**.
12. Replace the code inside `ViewController.swift` with the code below.
13. Select an iPhone Simulator at the top bar and click **Run (▶)** (`Command + R`).

---

## Complete Heavily Commented Code (`ViewController.swift`)

```swift
import UIKit

// ==========================================
// 1. MODEL (Stores the raw data)
// ==========================================
struct User {
    let name: String
}

// ==========================================
// 2. VIEW MODEL (Prepares data for the View)
// Keeps logic OUT of the ViewController!
// ==========================================
class UserViewModel {
    // Private model instance
    private let user = User(name: "Asha")

    // Computed property that formats the text for the Label
    var greetingText: String {
        return "Hello, \(user.name)!"
    }
}

// ==========================================
// 3. VIEW / VIEW CONTROLLER (Handles UI only)
// ==========================================
class ViewController: UIViewController {

    // Connected to the Label on Main.storyboard
    @IBOutlet weak var greetingLabel: UILabel!

    // Instance of our ViewModel
    private let viewModel = UserViewModel()

    // --- VIEW CONTROLLER LIFE CYCLE METHODS ---

    // 1st: Called ONCE when the screen is loaded into memory
    override func viewDidLoad() {
        super.viewDidLoad()
        greetingLabel.text = "Tap the button!"
        print("1. viewDidLoad called")
    }

    // 2nd: Called every time just BEFORE the screen becomes visible
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        print("2. viewWillAppear called")
    }

    // 3rd: Called right AFTER the screen is completely visible
    override func viewDidAppear(_ animated: Bool) {
        super.viewDidAppear(animated)
        print("3. viewDidAppear called")
    }

    // 4th: Called just BEFORE the screen disappears
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        print("4. viewWillDisappear called")
    }

    // 5th: Called AFTER the screen has disappeared
    override func viewDidDisappear(_ animated: Bool) {
        super.viewDidDisappear(animated)
        print("5. viewDidDisappear called")
    }

    // Connected to the Button's "Touch Up Inside" event on Main.storyboard
    @IBAction func showGreetingTapped(_ sender: UIButton) {
        // Ask the ViewModel for the text and display it
        greetingLabel.text = viewModel.greetingText
    }
}
```

---

## AppDelegate (Already Created by Xcode in `AppDelegate.swift`)
Xcode automatically creates `AppDelegate.swift`. The main method asked in vivas is:

```swift
import UIKit

@main
class AppDelegate: UIResponder, UIApplicationDelegate {

    // Called once when the app finishes launching
    func application(
        _ application: UIApplication,
        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?
    ) -> Bool {
        print("App started!")
        return true
    }
}
```
