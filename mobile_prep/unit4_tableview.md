# Unit IV — TableViews (Storyboard Steps + Heavily Commented Code)

## Step-by-Step Setup in Xcode (Using Storyboard)
1. Create a new project: **iOS → App → Interface: Storyboard, Language: Swift**. Name it `Unit4TableView`.
2. Open **`Main.storyboard`**.
3. Click the yellow icon on the View Controller → **Editor → Embed In → Navigation Controller** (so tapping a row can push to a detail screen).
4. Click the **`+` (Library)** button and drag a **Table View** onto the View Controller.
5. Make the Table View fill the screen:
   - Click the **Add New Constraints** button (bottom-right of Storyboard canvas, looks like `|-□-|`).
   - Set **Top = 0, Bottom = 0, Left = 0, Right = 0** (all 4 red lines enabled) → click **Add 4 Constraints**.
6. **Set Table Style to Grouped**:
   - Select the Table View → **Attribute Inspector (Right Pane)** → change **Style** to **Grouped**.
7. **Add a Prototype Cell**:
   - In Attribute Inspector, set **Prototype Cells** to **`1`**.
   - Click on the new cell row inside the Table View.
   - In Attribute Inspector:
     - **Style**: **Basic**
     - **Identifier**: `cell`  *(must match code exactly!)*
     - **Accessory**: **Disclosure Indicator** (shows the small `>` arrow on the right)
8. **Connect the Table View Outlet**:
   - **Control-drag** from the Table View into `ViewController.swift` and name the outlet `tableView`.
9. Paste the code below into `ViewController.swift` and click **Run (▶)**.

---

## Complete Heavily Commented Code (`ViewController.swift`)

```swift
import UIKit

// Conform to UITableViewDataSource (supplies data) & UITableViewDelegate (handles taps)
class ViewController: UIViewController, UITableViewDataSource, UITableViewDelegate {

    // Connected from Main.storyboard
    @IBOutlet weak var tableView: UITableView!

    // Section titles (also used for the A-Z index bar on the right)
    let sectionTitles = ["A", "B"]

    // 2D array: outer array = sections, inner array = rows inside each section
    let items = [
        ["Apple", "Avocado"],
        ["Banana", "Berry"]
    ]

    override func viewDidLoad() {
        super.viewDidLoad()
        title = "Fruits"

        // Tell the tableView that THIS ViewController provides its data & handles taps
        tableView.dataSource = self
        tableView.delegate = self
    }

    // --- UITableViewDataSource Methods ---

    // 1. How many sections?
    func numberOfSections(in tableView: UITableView) -> Int {
        return sectionTitles.count
    }

    // 2. How many rows in a given section?
    func tableView(_ tableView: UITableView, numberOfRowsInSection section: Int) -> Int {
        return items[section].count
    }

    // 3. Section Header text
    func tableView(_ tableView: UITableView, titleForHeaderInSection section: Int) -> String? {
        return "Group \(sectionTitles[section])"
    }

    // 4. Section Footer text
    func tableView(_ tableView: UITableView, titleForFooterInSection section: Int) -> String? {
        return "End of \(sectionTitles[section])"
    }

    // 5. Indexed letters shown on the right edge for quick jumping
    func sectionIndexTitles(for tableView: UITableView) -> [String]? {
        return sectionTitles
    }

    // 6. Configure and return each cell (reuses off-screen cells for performance)
    func tableView(_ tableView: UITableView, cellForRowAt indexPath: IndexPath) -> UITableViewCell {
        // Identifier "cell" MUST match the Prototype Cell identifier in Main.storyboard
        let cell = tableView.dequeueReusableCell(withIdentifier: "cell", for: indexPath)

        // Set the row text from our 2D array
        cell.textLabel?.text = items[indexPath.section][indexPath.row]

        // Add a built-in SF Symbol image to the left of the text
        cell.imageView?.image = UIImage(systemName: "leaf.fill")

        return cell
    }

    // --- UITableViewDelegate Methods ---

    // 7. Called when the user taps a row
    func tableView(_ tableView: UITableView, didSelectRowAt indexPath: IndexPath) {
        // Deselect the gray highlight smoothly
        tableView.deselectRow(at: indexPath, animated: true)

        // Get the name of the tapped item
        let selectedFruit = items[indexPath.section][indexPath.row]

        // Create a simple detail screen and push it onto the Navigation Controller
        let detailVC = UIViewController()
        detailVC.view.backgroundColor = .white
        detailVC.title = selectedFruit
        navigationController?.pushViewController(detailVC, animated: true)
    }
}
```
