# Unit VI — MapKit & WKWebView (Storyboard Steps + Heavily Commented Code)

## Part 1: Displaying a Map & Monitoring Changes (`MapKit`)

### Step-by-Step Setup in Xcode (Using Storyboard)
1. Create a new project: **iOS → App → Interface: Storyboard, Language: Swift**. Name it `Unit6MapsWeb`.
2. Open **`Main.storyboard`**.
3. Click the **`+` (Library)** button and drag a **Map Kit View** onto the View Controller.
4. Click **Add New Constraints** (`|-□-|`) → set Top, Bottom, Left, Right to **`0`** → click **Add 4 Constraints**.
5. **Control-drag** from the Map Kit View into `ViewController.swift` and name the outlet `mapView`.
6. Replace `ViewController.swift` with the code below and click **Run (▶)**.

### Heavily Commented Code (`ViewController.swift`)

```swift
import UIKit
import MapKit   // Required for MKMapView, MKPointAnnotation, MKCoordinateRegion

// Conform to MKMapViewDelegate to monitor when the user moves/zooms the map
class ViewController: UIViewController, MKMapViewDelegate {

    // Connected from Main.storyboard
    @IBOutlet weak var mapView: MKMapView!

    override func viewDidLoad() {
        super.viewDidLoad()

        // Tell the mapView that this controller listens to map events
        mapView.delegate = self

        // 1. Define latitude & longitude (Example: New Delhi)
        let location = CLLocationCoordinate2D(latitude: 28.6139, longitude: 77.2090)

        // 2. Define the zoom area (5 km x 5 km around the location)
        let region = MKCoordinateRegion(
            center: location,
            latitudinalMeters: 5000,
            longitudinalMeters: 5000
        )

        // 3. Move the map camera to that region
        mapView.setRegion(region, animated: true)

        // 4. Add a red pin (annotation) at that location
        let pin = MKPointAnnotation()
        pin.coordinate = location
        pin.title = "New Delhi"
        mapView.addAnnotation(pin)
    }

    // Automatically called whenever the user drags or zooms the map
    func mapView(_ mapView: MKMapView, regionDidChangeAnimated animated: Bool) {
        let center = mapView.centerCoordinate
        print("Map moved to -> Lat: \(center.latitude), Lon: \(center.longitude)")
    }
}
```

---

## Part 2: Loading a Website Inside Your App (`WKWebView`)

### Step-by-Step Setup in Xcode (Using Storyboard)
1. Open **`Main.storyboard`** (in the same or a new project).
2. Click the **`+` (Library)** button and drag a **WebKit View** (`WKWebView`) onto the View Controller.
3. Click **Add New Constraints** (`|-□-|`) → set Top, Bottom, Left, Right to **`0`** → click **Add 4 Constraints**.
4. **Control-drag** from the WebKit View into `ViewController.swift` and name the outlet `webView`.
5. Replace `ViewController.swift` with the code below and click **Run (▶)**.

*(Make sure your URL starts with `https://` — iOS blocks plain `http://` by default for security.)*

### Heavily Commented Code (`ViewController.swift`)

```swift
import UIKit
import WebKit   // Required for WKWebView

class WebViewController: UIViewController {

    // Connected from Main.storyboard
    @IBOutlet weak var webView: WKWebView!

    override func viewDidLoad() {
        super.viewDidLoad()

        // 1. Convert the website address string into a URL object
        if let url = URL(string: "https://www.apple.com") {
            // 2. Wrap the URL in a URLRequest
            let request = URLRequest(url: url)

            // 3. Load the web page inside the WKWebView
            webView.load(request)
        }
    }
}
```
