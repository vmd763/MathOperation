# MathOperation architecture

MathOperation is a single-target UIKit app. It ships one binary, `MathOperation.app` (`com.test.MathOperation`), built with Swift 5 for iOS 13.6 and later on iPhone and iPad. The process uses UIKit and Foundation only. There is no network client, database, shared framework, or test target.

The arithmetic engine is compiled into the app. The screen that launches does not call it.

## System context

```mermaid
flowchart LR
  User([Person]) --> App[MathOperation.app]
  App --> SDK[UIKit and Foundation]
```

Nothing leaves the device. The only inputs are the system launch and the empty root view.

## Components

```mermaid
flowchart TB
  subgraph app [MathOperation.app]
    direction TB

    subgraph lifecycle [Application lifecycle]
      AppDelegate["AppDelegate"]
      SceneDelegate["SceneDelegate"]
      AppDelegate -->|"UISceneConfiguration<br/>Default Configuration"| SceneDelegate
    end

    subgraph ui [User interface]
      Launch["LaunchScreen.storyboard"]
      Main["Main.storyboard"]
      ViewController["ViewController"]
      Main --> ViewController
    end

    subgraph engine [Arithmetic engine]
      MathOps["MathOperations"]
    end

    InfoPlist["Info.plist"]
    Assets["Assets.xcassets"]
  end

  InfoPlist -.->|scene manifest| lifecycle
  SceneDelegate -->|storyboard window| Main
  Launch -.->|shown before the first scene| SceneDelegate
  ViewController -.->|not called| MathOps
```

`Main.storyboard` names `ViewController` as its initial controller. `viewDidLoad` prints `A dummy app` and stops. The dashed edge is the missing link: `MathOperations` is in the target, and no screen creates or uses it.

`Info.plist` turns multiple scenes off and binds the name `Default Configuration` to `SceneDelegate` plus `Main.storyboard`. `SceneDelegate` declares `window` and does not build it in code. UIKit attaches the storyboard window. Launch uses `LaunchScreen.storyboard`, a blank view. `Assets.xcassets` holds the app icon. The Frameworks build phase is empty.

## Startup

```mermaid
sequenceDiagram
  participant iOS
  participant AppDelegate
  participant SceneDelegate
  participant Storyboard as Main.storyboard
  participant VC as ViewController

  iOS->>AppDelegate: didFinishLaunching
  AppDelegate-->>iOS: true
  iOS->>AppDelegate: configurationForConnecting
  AppDelegate-->>iOS: Default Configuration
  Note over iOS: Info.plist maps that name to SceneDelegate and Main.storyboard
  iOS->>SceneDelegate: scene willConnectTo
  iOS->>Storyboard: load initial controller
  Storyboard->>VC: viewDidLoad
  VC->>VC: print A dummy app
```

`AppDelegate` is the `@UIApplicationMain` entry point. Its launch method returns immediately. Scene callbacks in `SceneDelegate` are empty.

## Arithmetic engine

`MathOperations` is a public class in the app module, not a separate Swift package. The file header still says `SwiftPackageDemo`. The Xcode project compiles `MathOperations.swift` into `MathOperation.app`.

Callers can use `MathOperations.shared` or `init()`. The type does not force the singleton. Operand, operator, and result live on the instance until `clear()`.

```mermaid
stateDiagram-v2
  [*] --> Empty
  Empty --> OneOperand: keep sets op1
  OneOperand --> Ready: operation set and keep sets op2
  Ready --> HasResult: calculateResult
  HasResult --> Ready: keep overwrites op2
  Empty --> Empty: clear
  OneOperand --> Empty: clear
  Ready --> Empty: clear
  HasResult --> Empty: clear
```

`calculateResult()` runs only when both operands are set. `operation` is `addition`, `subtraction`, `multiplication`, `division`, or `none`. The method stores `result` and copies it back into `op1`, so a later `keep` can supply the next right-hand value. `getFormattedResult()` returns an integer string for a whole number, the default `Double` text otherwise, and `nil` when there is no result.

Public surface: `Operation`, `shared`, `init`, `keep`, `calculateResult`, `clear`, and `getFormattedResult`. `operation`, `op1`, and `op2` are internal to the module. `result` is readable inside the module and writable only inside the type.

## Source map

| Piece | File | Role |
| --- | --- | --- |
| Process entry | `MathOperation/AppDelegate.swift` | Starts the process and returns the default scene configuration. |
| Scene | `MathOperation/SceneDelegate.swift` | Holds `window`. Scene callbacks are stubs. |
| Screen | `MathOperation/ViewController.swift` | Initial controller. No outlets and no engine calls. |
| Engine | `MathOperation/MathOperations.swift` | In-memory four-function calculator. |
| Layout | `MathOperation/Base.lproj/Main.storyboard` | One empty view-controller scene. |
| Launch | `MathOperation/Base.lproj/LaunchScreen.storyboard` | Blank launch view. |
| Manifest | `MathOperation/Info.plist` | Bundle metadata, one scene, launch storyboard. |
| Icon | `MathOperation/Assets.xcassets` | App icon catalog. |
| Project | `MathOperation.xcodeproj` | One application target. Debug and Release. iOS 13.6. Swift 5. |

## Outside this app

There is no second target, test bundle, or app extension. There are no Swift packages, CocoaPods, or linked frameworks. There is no networking, persistence, or background mode. There are no calculator controls, so the engine cannot be reached from the screen that ships today.
