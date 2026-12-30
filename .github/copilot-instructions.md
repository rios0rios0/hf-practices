# Head First Practices Repository

This repository is a collection of five iOS practice applications built with Objective-C in Xcode, following the exercises from the "Head First iPhone and iPad Development" book series. Each sub-project explores different UIKit components and iOS SDK features, progressing from basic view management to Core Data persistence and Twitter integration. Development was discontinued on 2012-02-16 and the repository is preserved as a historical reference.

## Working Effectively

### Bootstrap and Test the Repository

There is no build system, package manager, or test suite. All sub-projects are standalone Xcode projects interpreted by macOS and iOS SDK tools.

To open and build a sub-project:

1. Install **Xcode 4.x** (or the closest available modern version on macOS)
2. Open any sub-project's `.xcodeproj` file:
   ```sh
   open "Hello World/Hello World.xcodeproj"
   open "iDecide/iDecide.xcodeproj"
   open "DrinkMixer/DrinkMixer.xcodeproj"
   open "InstaTwit/InstaTwit.xcodeproj"
   open "iBountyHunter/iBountyHunter.xcodeproj"
   ```
3. Select an iOS Simulator target in Xcode
4. Build: **Cmd+B** (takes 5-30 seconds depending on the sub-project)
5. Run: **Cmd+R** (launches the selected iOS Simulator)

> **Note:** These projects use manual reference counting (MRC, no ARC). Modern Xcode versions may require adding `-fno-objc-arc` to the compiler flags for each target, or disabling ARC migration prompts.

### Validating Source Files

There is no linter or automated checker. Manual code review is the only validation method:

- Review `.h` and `.m` files directly in Xcode or a text editor
- Confirm `#import` statements reference existing headers within the sub-project
- Check that XIB files are present for each `UIViewController` subclass that requires one
- Verify plist files (`DrinkDirections.plist`, `DBPickerView.plist`) are included in the appropriate target's "Copy Bundle Resources" build phase

## Validation

### Manual Testing Steps

- Build the affected sub-project in Xcode (`Cmd+B`) before submitting changes
- Run on the iOS Simulator to confirm the UI loads and interactions work (`Cmd+R`)
- **No automated linting or unit tests exist**, and CI never builds the code (see CI/CD Pipeline below) -- all validation is manual
- For `DrinkMixer`: verify add/edit/delete drink operations update the list. Changes are written to the bundle's `DrinkDirections.plist` only on `UIApplicationWillTerminateNotification`, which a suspended or killed app never receives, so a relaunch can show the original data -- this is the original code; leave it
- For `iBountyHunter`: verify Core Data entities load correctly and the tab bar navigation works

### Expected Timing

- **Xcode build (Cmd+B)**: 5-30 seconds per sub-project
- **Simulator launch**: 15-60 seconds (first launch may be slower)
- **App interaction test**: manual, typically <2 minutes per sub-project

## Repository Structure

```
hf-practices/
├── Hello World/
│   ├── Hello World.xcodeproj/
│   └── Hello World/
│       ├── AppDelegate.{h,m}
│       ├── SwitchView.{h,m}              # UIViewController subclass
│       ├── SwitchViewController.{h,m}    # Multi-view switcher
│       ├── ViewController{2..6}.{h,m}    # Individual view controllers
│       ├── MainWindow.xib
│       ├── View{2..6}.xib                # View XIBs
│       └── DBPickerView.plist            # Picker data source
├── iDecide/
│   ├── iDecide.xcodeproj/
│   └── iDecide/
│       ├── AppDelegate.{h,m}
│       └── ViewController.{h,m}          # Single-button decision maker
├── DrinkMixer/
│   ├── DrinkMixer.xcodeproj/
│   └── DrinkMixer/
│       ├── AppDelegate.{h,m}
│       ├── MasterViewController.{h,m}    # Table view with drink list
│       ├── DetailViewController.{h,m}    # Drink detail display
│       ├── AddViewController.{h,m}       # Add/edit drink form
│       ├── DrinkConstats.h               # Key constants (NAME_KEY, INGREDIENTS_KEY, DIRECTIONS_KEY)
│       └── DrinkDirections.plist         # Drink recipe data (plist persistence)
├── InstaTwit/
│   ├── InstaTwit.xcodeproj/
│   └── InstaTwit/
│       ├── AppDelegate.{h,m}
│       └── ViewController.{h,m}          # Picker + Twitter posting
├── iBountyHunter/
│   ├── iBountyHunter.xcodeproj/
│   └── iBountyHunter/
│       ├── AppDelegate.{h,m}
│       ├── Fugitive.{h,m}                       # Core Data managed object
│       ├── FugitiveListViewController.{h,m}      # Fugitive list (NSFetchedResultsController)
│       ├── FugitiveDetailViewController.{h,m}    # Fugitive detail view
│       ├── CapturedListViewController.{h,m}      # Captured fugitives list
│       └── CapturedPhotoViewController.{h,m}     # Camera photo capture
├── .changes/unreleased/              # chlog fragments (CHANGELOG.md is generated from them)
├── .github/
│   ├── CODEOWNERS                        # @rios0rios0 owns every path
│   ├── copilot-instructions.md           # This file
│   ├── skills/code-review/SKILL.md       # Copilot code-review skill
│   └── workflows/
│       ├── release.yaml                  # Tag creation on push to main
│       ├── checks.yaml                   # Shared rebase + changelog gate on PRs
│       ├── claude-review.yaml            # Automated Claude PR review
│       └── claude-mention.yaml           # @claude mention responder
├── AGENTS.md                         # Shared agent instructions; keep consistent with this file
├── CHANGELOG.md
├── CLAUDE.md                         # Contains only `@AGENTS.md`
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## Technology Stack

| Component | Details |
|-----------|---------|
| **Language** | Objective-C (manual reference counting, no ARC) |
| **Platform** | iOS (iPhone), iOS SDK 5.x |
| **IDE** | Xcode 4.x with Interface Builder (XIB files) |
| **UI Framework** | UIKit -- `UITableView`, `UIPickerView`, `UINavigationController`, `UIActionSheet`, `UIAlertView` |
| **Persistence** | Plist serialization (`NSMutableArray`, `NSDictionary`) and Core Data (`NSManagedObjectContext`, `NSFetchedResultsController`) |
| **Networking** | `NSMutableURLRequest` with HTTP POST (Twitter API, InstaTwit) |
| **Frameworks** | Foundation, UIKit, Core Data; MapKit and CoreLocation in iBountyHunter (`Fugitive` conforms to `MKAnnotation`) |
| **Dependencies** | None -- all sub-projects are self-contained |

## Architecture and Design Patterns

### Common Patterns Across Sub-Projects

- **MVC** (Model-View-Controller): each sub-project separates view files (XIBs), controller classes (`.h`/`.m`), and data (plist or Core Data)
- **XIB-based UI**: Interface Builder `.xib` files, no programmatic layout and no storyboards. Most controllers have a matching XIB, but not all — e.g. `DrinkMixer/AddViewController`, `iBountyHunter/FugitiveListViewController`, and `iBountyHunter/CapturedListViewController` have none (their UI lives in a parent XIB or is built in code)
- **Manual memory management**: `retain`/`release`/`autorelease` calls throughout; the only ARC-era syntax is Xcode 4.2 template code (`@autoreleasepool` in `main.m`, `strong` on `AppDelegate` properties), which compiles under MRC and stays
- **AppDelegate as entry point**: `application:didFinishLaunchingWithOptions:` sets up the root view controller in every sub-project

### Sub-Project Patterns

- **Hello World**: `SwitchViewController` owns and swaps child `UIViewController` instances; each child has its own XIB and is created lazily on first display
- **iDecide**: single `ViewController` with one `IBAction`; no model layer
- **DrinkMixer**: `MasterViewController` (table view) owns an `NSMutableArray` of `NSDictionary` entries; `AddViewController` is presented modally, edits the shared `ArrDrinks` array directly (no delegate), and the table reloads in `viewWillAppear:`; data persisted to the bundle's plist via `NSNotificationCenter` on app termination
- **InstaTwit**: two-component `UIPickerView` backed by two `NSArray`s built with `initWithObjects:` in `viewDidLoad` (no modern literals); network request sent synchronously on main thread (historical anti-pattern)
- **iBountyHunter**: Core Data stack initialized in `AppDelegate`; `NSFetchedResultsController` with named cache drives both tab view controllers; camera integration via `UIImagePickerController`

## Coding Conventions

### Objective-C Style

```objc
// Header: declare properties and IBOutlets
@interface DrinkViewController : UIViewController
@property (nonatomic, retain) NSString *drinkName;
@property (nonatomic, retain) IBOutlet UILabel *nameLabel;
- (IBAction)saveDrink:(id)sender;
@end

// Implementation: synthesize properties, release in dealloc
@implementation DrinkViewController
@synthesize drinkName, nameLabel;

- (void)dealloc {
    [drinkName release];
    [nameLabel release];
    [super dealloc];
}
@end
```

### Key Patterns

- Use `@property (nonatomic, retain)` for object properties; `(nonatomic, assign)` for primitives and delegates
- Always pair `retain` with `release` in `dealloc`
- Use `IBOutlet` for view references and `IBAction` for event handlers wired in Interface Builder
- Plist persistence: load with `[[NSMutableArray alloc] initWithContentsOfFile:]`; save with `[array writeToFile:atomically:YES]`
- Core Data: obtain `NSManagedObjectContext` from `AppDelegate`; read `Fugitive` objects through an `NSFetchedResultsController` and edit them in place — no code path inserts entities; the data comes from the bundled seed `iBountyHunter.sqlite`
- Constants declared in header files as `#define` macros (e.g., `DrinkConstats.h` defines `NAME_KEY`, `INGREDIENTS_KEY`, `DIRECTIONS_KEY`)

### File Organization

- Each sub-project is entirely self-contained in its own directory with its own `.xcodeproj`
- Header files (`.h`) declare the public interface; implementation files (`.m`) contain all logic
- Most XIB files are named after their view controller class; exceptions: Hello World's `ViewController2`–`6` load `View2`–`View6.xib`, and DrinkMixer's `AddViewController` loads `DetailViewController.xib`

## CI/CD Pipeline

Every workflow delegates to a shared `rios0rios0/pipelines` reusable workflow and none build or test the code — all Xcode validation remains manual on macOS.

- **`release.yaml`**: on push to `main`, creates a Git tag.
- **`checks.yaml`**: on pull-request events, runs the shared rebase and changelog gate (`contents: read` granted per job).
- **`claude-review.yaml`**: on pull-request events, runs an automated Claude code review.
- **`claude-mention.yaml`**: on issue/PR comments, reviews, and new/assigned issues, responds to `@claude` mentions.

## Development Workflow

1. Fork and clone the repository
2. Create a branch: `git checkout -b feat/my-change`
3. Open the relevant sub-project `.xcodeproj` in Xcode
4. Make changes to `.h`, `.m`, `.xib`, or plist files
5. Build (`Cmd+B`) and fix any compiler errors or warnings
6. Run on the iOS Simulator (`Cmd+R`) and manually verify the expected behaviour
7. Create a changelog fragment with `chlog new` (see "Changelog (chlog)" below) and stage it with the change
8. Commit following the [commit conventions](https://github.com/rios0rios0/guide/wiki/Git-Flow)
9. Open a pull request against `main`

## Common Tasks

### Opening a Sub-Project

```sh
# From the repository root
open "Hello World/Hello World.xcodeproj"
open "DrinkMixer/DrinkMixer.xcodeproj"
open "iBountyHunter/iBountyHunter.xcodeproj"
```

### Adding a New View Controller (Objective-C)

1. In Xcode, select the sub-project target and add a new `UIViewController` subclass (File → New → File → Cocoa Touch Class)
2. Check "Also create XIB file" to generate the corresponding `.xib`
3. Wire `IBOutlet` and `IBAction` connections in Interface Builder
4. Present or push the new controller from an existing controller

### Modifying Plist Data (DrinkMixer)

1. Open `DrinkDirections.plist` in Xcode's property list editor or a text editor
2. Each entry is a dictionary with keys `name`, `ingredients`, and `directions` (defined in `DrinkConstats.h`)
3. Build and run to verify data loads correctly in `MasterViewController`

### Working with Core Data (iBountyHunter)

1. Open the `.xcdatamodeld` file in Xcode's data model editor to inspect or modify the `Fugitive` entity
2. The store is copied from the bundled seed on first launch and opened with lightweight migration; if a schema change is beyond lightweight migration, or the seed changes, delete the app from the Simulator before re-running
3. Fetch requests and sort descriptors are configured in `FugitiveListViewController` and `CapturedListViewController`

## Troubleshooting

- **"ARC is enabled" migration prompt**: dismiss the prompt and add `-fno-objc-arc` to Build Settings → Other C Flags for each target, or set "Objective-C Automatic Reference Counting" to `NO`
- **XIB file not found at runtime**: confirm the XIB is listed in the target's "Copy Bundle Resources" build phase
- **Drink changes lost on a device**: DrinkMixer reads and writes `DrinkDirections.plist` inside the app bundle, which is writable in the Simulator but read-only on a device -- this is the original code; leave it
- **Core Data crash on schema change**: the change is beyond lightweight migration -- delete the app from the Simulator to remove the Documents copy of `iBountyHunter.sqlite`, then re-run
- **Twitter POST fails (InstaTwit)**: the Twitter v1 API used by this app was retired in 2013; network requests will fail with a 410 or authentication error -- this is expected

## Prerequisites

- **macOS** with [Xcode](https://developer.apple.com/xcode/) installed (Xcode 4.x era; modern Xcode requires MRC flag adjustments)
- An **iOS Simulator** target configured in Xcode (iPhone 4/4S running iOS 5.x for best compatibility)
- No external dependencies, package managers, or build tools are required

<!-- chlog:start -->
## Changelog (chlog) — MANDATORY

If the repository you are working in uses chlog (a `.chlog.yaml` or `.chlog.yml`
config file, or a `.changes/` directory, exists at the project root), the
following is binding and ALWAYS applies: whenever you make ANY change, you MUST
create a changelog fragment as part of the same change — automatically, without
being asked, before committing.

- Do NOT edit CHANGELOG.md directly; it is generated from fragments.
- Create the fragment with:
  `chlog new --kind <Kind> --body '<past-tense description>'`
- Write an apostrophe inside the single-quoted body as `'\''`.
- Valid kinds: Added, Changed, Deprecated, Removed, Fixed, Security
- Choose the kind that best matches the change (e.g., new feature → Added,
  bug fix → Fixed, behavior change → Changed, removal → Removed, security fix → Security).
- If the change is backward-INCOMPATIBLE with the public API (a breaking
  change), you MUST add the `--breaking` flag:
  `chlog new --kind <Kind> --breaking --body '<past-tense description>'`.
  This is the ONLY thing that triggers a major version bump — the kind alone
  never does (per SemVer, major = incompatible change). When unsure whether a
  change breaks compatibility, ask the user instead of guessing.
- Fragments are YAML files in `.changes/unreleased/`; stage them with your commit.
- `chlog check` fails the build when a fragment is missing — never skip it.
<!-- chlog:end -->
