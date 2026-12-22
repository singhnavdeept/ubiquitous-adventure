# Unit V — Auto Layout, AVPlayer, CollectionView, Toolbar & TabBar (Storyboard Steps)

> **Note:** SQLite *code* is intentionally excluded as requested. (SQLite theory is included in `00_viva_theory.md`.)

---

## Part 1: Auto Layout (Storyboard Steps)
1. Create a new project: **iOS → App → Interface: Storyboard, Language: Swift**.
2. Open **`Main.storyboard`**.
3. Drag a **Label** onto the screen.
4. Click the **Align** button at the bottom-right of the Storyboard canvas (looks like `[-|-]`).
5. Check **Horizontally in Container** and **Vertically in Container** → click **Add 2 Constraints**.
6. Now the label stays perfectly centered on *every* iPhone screen size and orientation!

---

## Part 2: Play Video Using `AVPlayer` (Storyboard Steps)
1. In `Main.storyboard`, drag a **Button** onto the screen and change its Title to `Play Video`.
2. **Control-drag** the button into `ViewController.swift` as an `@IBAction` named `playVideoTapped`.
3. Paste the code below into `ViewController.swift` and click **Run (▶)**.

```swift
import UIKit
import AVKit         // Provides AVPlayerViewController (built-in video controls)
import AVFoundation  // Provides AVPlayer

class ViewController: UIViewController {

    // Called when the "Play Video" button is tapped
    @IBAction func playVideoTapped(_ sender: UIButton) {
        // Sample public MP4 video URL (must be HTTPS)
        guard let url = URL(string: "https://commondatastorage.googleapis.com/gtv-videos-bucket/sample/BigBuckBunny.mp4") else {
            return
        }

        // 1. Create the player with the video URL
        let player = AVPlayer(url: url)

        // 2. Create the built-in full-screen video controller
        let playerVC = AVPlayerViewController()
        playerVC.player = player

        // 3. Present it and start playing automatically
        present(playerVC, animated: true) {
            player.play()
        }
    }
}
```

---

## Part 3: `UICollectionView` (Simple Grid — Storyboard Steps)
1. In `Main.storyboard`, drag a **Collection View** onto the View Controller and pin all 4 sides (`0, 0, 0, 0`) using **Add New Constraints**.
2. Select the single square **Collection View Cell** inside it.
3. In **Attribute Inspector**, set **Identifier** to `item`.
4. **Control-drag** from the Collection View into `ViewController.swift` as an `@IBOutlet` named `collectionView`.
5. Paste the code below and click **Run (▶)**.

```swift
import UIKit

class GridViewController: UIViewController, UICollectionViewDataSource {

    // Connected from Main.storyboard
    @IBOutlet weak var collectionView: UICollectionView!

    // Simple data source for 6 grid items
    let items = ["1", "2", "3", "4", "5", "6"]

    override func viewDidLoad() {
        super.viewDidLoad()
        // Tell the collectionView this controller supplies its data
        collectionView.dataSource = self
    }

    // How many items in the grid?
    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {
        return items.count
    }

    // Configure each square cell
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        // Identifier "item" MUST match the Storyboard cell identifier
        let cell = collectionView.dequeueReusableCell(withReuseIdentifier: "item", for: indexPath)
        cell.backgroundColor = .systemBlue
        return cell
    }
}
```

---

## Part 4: `UIToolbar` (Storyboard Steps)
1. Select your View Controller → **Editor → Embed In → Navigation Controller**.
2. Click the **`+` (Library)** button and drag a **Toolbar** to the bottom of the screen.
3. Double-click the default **Item** button inside the toolbar and rename it `Save`.
4. **Control-drag** from the `Save` bar button into `ViewController.swift` as an `@IBAction` named `saveTapped`.

```swift
import UIKit

class ToolbarViewController: UIViewController {
    // Called when the bottom Toolbar "Save" button is tapped
    @IBAction func saveTapped(_ sender: UIBarButtonItem) {
        print("Toolbar Save button tapped!")
    }
}
```

---

## Part 5: `UITabBarController` (Storyboard Steps — No Code Needed!)
1. Select your first View Controller in `Main.storyboard`.
2. Go to **Editor → Embed In → Tab Bar Controller**.
3. Drag a second **View Controller** onto the canvas.
4. **Control-drag** from the **Tab Bar Controller** to the second View Controller → choose **Relationship Segue → view controllers**.
5. Click each tab item at the bottom of the screens → **Attribute Inspector** → set **Title** (e.g., `Home`, `Profile`) and **Image** (e.g., `house`, `person`).
6. Run the app — you now have a working bottom tab bar!
