# Unit I — Swift Basics (Code + Xcode Steps)

## How to Run in Xcode (Using a Playground — Simplest Way)
1. Open **Xcode**.
2. Go to **File → New → Playground…**
3. Select **iOS → Blank** and click **Next**.
4. Name it `Unit1Basics` and click **Create**.
5. Delete everything inside the editor and paste any code block below.
6. Click the **Play (▶)** button at the bottom-left (or next to a line number) to see the output in the **Debug Area** at the bottom.

*(If you want to run it inside an App project instead: **File → New → Project → iOS → App → Interface: Storyboard, Language: Swift**, then paste the code inside `ViewController.swift` inside `viewDidLoad()`.)*

---

## 1. Variables (`var`) and Constants (`let`)

```swift
import Foundation

// 'var' creates a variable whose value CAN be changed later.
var age = 20
age = 21                // Allowed because 'age' is a var
print("Age:", age)      // Output: Age: 21

// 'let' creates a constant whose value CANNOT be changed later.
let name = "Navdeep"
// name = "Other"       // ERROR: cannot assign to value: 'name' is a 'let' constant
print("Name:", name)    // Output: Name: Navdeep
```

---

## 2. Arrays (Ordered List)

```swift
import Foundation

// Create an array of Strings. Index starts at 0.
var fruits = ["Apple", "Mango", "Banana"]

// Add a new item to the end of the array
fruits.append("Orange")

// Access the first item (index 0)
print("First fruit:", fruits[0])    // Output: Apple

// Loop through every item in the array
for fruit in fruits {
    print("Fruit:", fruit)
}
```

---

## 3. Dictionary (Key-Value Pairs)

```swift
import Foundation

// Dictionary maps a String key to an Int value
var marks = ["Math": 90, "Swift": 95]

// Add or update a key-value pair
marks["iOS"] = 98

// Reading a dictionary returns an Optional because the key might not exist.
// '?? 0' means: if nil, use 0 as the default value.
print("Swift marks:", marks["Swift"] ?? 0)   // Output: 95
print("Art marks:", marks["Art"] ?? 0)       // Output: 0
```

---

## 4. `enum` (Group of Related Values)

```swift
import Foundation

// Define an enum with 4 possible cases
enum Direction {
    case north
    case south
    case east
    case west
}

// Create a variable of type Direction
let move = Direction.north

// Check the enum value using switch (must handle all cases)
switch move {
case .north:
    print("Going Up")
case .south:
    print("Going Down")
case .east:
    print("Going Right")
case .west:
    print("Going Left")
}
```

---

## 5. `struct` (Value Type)

```swift
import Foundation

// A struct is a VALUE type: assigning it copies the data.
struct Student {
    var name: String    // Stored property
    var rollNo: Int     // Stored property

    // Method inside the struct
    func show() {
        print("Student: \(name), Roll: \(rollNo)")
    }
}

// Swift automatically creates an initializer for structs!
let s1 = Student(name: "Asha", rollNo: 101)
s1.show()

// Copying s1 into s2 makes a completely separate copy
var s2 = s1
s2.name = "Rohan"
print("s1 name:", s1.name)   // Still "Asha"
print("s2 name:", s2.name)   // "Rohan"
```

---

## 6. `class` & OOP (Reference Type + Inheritance)

```swift
import Foundation

// Base class (Parent)
class Animal {
    var type: String

    // Classes require an explicit initializer (init)
    init(type: String) {
        self.type = type   // 'self.type' refers to the class property
    }

    // Method that child classes can override
    func sound() {
        print("Animal makes a sound")
    }
}

// Child class inheriting from Animal
class Dog: Animal {
    // 'override' replaces the parent's sound() method
    override func sound() {
        print("\(type) says Woof!")
    }
}

let d = Dog(type: "Dog")
d.sound()   // Output: Dog says Woof!

// Reference type proof: both variables point to the SAME object in memory
let d2 = d
d2.type = "Puppy"
print("d.type:", d.type)    // Output: Puppy (changed!)
```

---

## 7. `guard` Statement (Early Exit)

```swift
import Foundation

// Accepts an optional Int? (can be a number OR nil)
func checkAge(_ age: Int?) {
    // If age is nil OR less than 18, run the 'else' block and exit immediately
    guard let validAge = age, validAge >= 18 else {
        print("Not eligible")
        return   // 'guard' MUST exit the function/scope
    }

    // After guard, 'validAge' is unwrapped and guaranteed >= 18
    print("Eligible, age is \(validAge)")
}

checkAge(20)   // Output: Eligible, age is 20
checkAge(15)   // Output: Not eligible
checkAge(nil)  // Output: Not eligible
```

---

## 8. Closure (Anonymous Function)

```swift
import Foundation

// Closure that takes two Ints (a, b) and returns an Int
let add: (Int, Int) -> Int = { a, b in
    return a + b
}

// Call the closure like a normal function
let result = add(5, 3)
print("Sum:", result)   // Output: Sum: 8
```
