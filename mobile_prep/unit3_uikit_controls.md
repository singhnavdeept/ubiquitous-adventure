# Unit III — UIKit Controls, Alerts & Multi-View Navigation (Storyboard Steps)

## Step-by-Step Setup in Xcode (Using Storyboard)
1. Create a new project: **iOS → App → Interface: Storyboard, Language: Swift**. Name it `Unit3Controls`.
2. Open **`Main.storyboard`**.
3. **Embed in Navigation Controller** (for moving to a second screen):
   - Click on the yellow icon at the top of the View Controller.
   - Go to **Editor → Embed In → Navigation Controller**.
   - Now you have a Navigation Bar at the top of your screen!
4. Click the **`+` (Library)** button and drag these controls onto the first View Controller (stack them vertically):
   - **Text Field** (`placeholder`: `"Enter name"`)
   - **Text View** (for multi-line text)
   - **Switch**
   - **Image View** (in Attribute Inspector → Image → pick a system symbol like `star.fill`)
   - **Segmented Control** (`First` / `Second`)
   - **Slider** (Min: `0`, Max: `1`, Value: `0.5`)
   - **Progress View** (Progress: `0.5`)
   - **Button** (Title: `"Show Alert & Go Next"`)
5. **Add a Second View Controller**:
   - Drag a new **View Controller** from the `+` Library to the right of the first one.
   - Drag a **Label** onto the center of the second View Controller.
   - Create a new file: **File → New → File… → Cocoa Touch Class**, Name: `SecondViewController`, Subclass of: `UIViewController`.
   - Select the second View Controller in `Main.storyboard` → **Identity Inspector** (4th icon on right) → set **Class** to `SecondViewController`.
   - **Control-drag** from the Label on the second screen into `SecondViewController.swift` and name the outlet `resultLabel`.
6. **Create a Segue between screens**:
   - Select the first View Controller's yellow icon → **Control-drag** to the second View Controller → choose **Show**.
   - Click the arrow (segue line) between them → **Attribute Inspector** → set **Identifier** to `goToSecond`.
7. **Connect Outlets & Actions on the First Screen** (`ViewController.swift`):
   - **Control-drag** each control into `ViewController.swift` as `@IBOutlet`:
     `nameField`, `notesView`, `toggleSwitch`, `starImage`, `segment`, `slider`, `progressBar`.
   - **Control-drag** as `@IBAction`:
     - `toggleSwitch` → `switchChanged` (Event: Value Changed)
     - `segment` → `segmentChanged` (Event: Value Changed)
     - `slider` → `sliderChanged` (Event: Value Changed)
     - `Button` → `submitTapped` (Event: Touch Up Inside)
8. Paste the code below into `ViewController.swift` and `SecondViewController.swift`, then click **Run (▶)**.

---

## Code for First Screen (`ViewController.swift`)

```swift
import UIKit

class ViewController: UIViewController {

    // Outlets connected from Main.storyboard
    @IBOutlet weak var nameField: UITextField!
    @IBOutlet weak var notesView: UITextView!
    @IBOutlet weak var toggleSwitch: UISwitch!
    @IBOutlet weak var starImage: UIImageView!
    @IBOutlet weak var segment: UISegmentedControl!
    @IBOutlet weak var slider: UISlider!
    @IBOutlet weak var progressBar: UIProgressView!

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "UIKit Controls"

        // Customize TextField
        nameField.placeholder = "Enter your name"
        nameField.borderStyle = .roundedRect
        nameField.keyboardType = .default

        // Give TextView a visible border
        notesView.layer.borderWidth = 1
        notesView.layer.borderColor = UIColor.lightGray.cgColor

        // Sync progress bar with slider at startup
        progressBar.progress = slider.value

        // Tap anywhere on the blank background to hide the keyboard
        let tap = UITapGestureRecognizer(target: self, action: #selector(hideKeyboard))
        view.addGestureRecognizer(tap)
    }

    // Dismisses keyboard for both TextField and TextView
    @objc func hideKeyboard() {
        view.endEditing(true)
    }

    // Called when UISwitch is toggled ON/OFF
    @IBAction func switchChanged(_ sender: UISwitch) {
        // Hide the image when switch is OFF, show when ON
        starImage.isHidden = !sender.isOn
    }

    // Called when UISegmentedControl selection changes
    @IBAction func segmentChanged(_ sender: UISegmentedControl) {
        print("Selected segment index:", sender.selectedSegmentIndex)
    }

    // Called when UISlider is dragged
    @IBAction func sliderChanged(_ sender: UISlider) {
        // Update progress bar (both use 0.0 to 1.0)
        progressBar.progress = sender.value
    }

    // Called when Button is tapped
    @IBAction func submitTapped(_ sender: UIButton) {
        // Show an Alert popup (replaces deprecated UIAlertView)
        let alert = UIAlertController(
            title: "Confirm",
            message: "Go to next screen?",
            preferredStyle: .alert   // Change to .actionSheet for bottom sheet
        )

        // Cancel button
        alert.addAction(UIAlertAction(title: "Cancel", style: .cancel))

        // OK button triggers the segue to SecondViewController
        alert.addAction(UIAlertAction(title: "OK", style: .default) { _ in
            self.performSegue(withIdentifier: "goToSecond", sender: self)
        })

        // Display the alert
        present(alert, animated: true)
    }

    // Runs automatically right before the segue transitions to the next screen
    override func prepare(for segue: UIStoryboardSegue, sender: Any?) {
        // Verify this is our segue and get the destination controller
        if segue.identifier == "goToSecond",
           let destination = segue.destination as? SecondViewController {
            // Pass data to the second screen's property
            destination.receivedName = nameField.text ?? "Guest"
        }
    }
}
```

---

## Code for Second Screen (`SecondViewController.swift`)

```swift
import UIKit

class SecondViewController: UIViewController {

    // Label connected from Main.storyboard
    @IBOutlet weak var resultLabel: UILabel!

    // Property that receives data from the first screen
    var receivedName: String = ""

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Second Screen"

        // Display the passed data
        resultLabel.text = "Hello, \(receivedName)!"
    }
}
```
