### Using [Carthage](https://github.com/Carthage/Carthage)

1. Create `Cartfile` ([example](https://github.com/ReactKit/ReactKitCatalog/blob/master/Cartfile))
2. `carthage update --use-submodules`
3. Drag-and-drop dependency xcodeproj files in `Carthage.checkout` to your app project.
4. Go to "General -> Targets -> Embedded Binaries -> + Add Items" and select each dependency framework.

**[WARNING]** As discussed in [Carthage/Carthage#188](https://github.com/Carthage/Carthage/issues/188),
Carthage 0.3 has issue in AppStore submission, so only use `Carthage.checkout` folder for a while (not `Carthage.build`), and let dependency-frameworks be built via Xcode-GUI.

For Carthage usage, see [Adding frameworks to an application](https://github.com/Carthage/Carthage/tree/0.3#adding-frameworks-to-an-application) for more information.

### Using git-submodules

1. `git submodule add [LIBRARY_GIT_URL]`
2. `git submodule update --init --recursive`
3. Drag-and-drop dependency xcodeproj files in `Carthage.checkout` to your app project.
4. Go to "General -> Targets -> Embedded Binaries -> + Add Items" and select each dependency framework.

### Using CocoaPods

Currently not supporting Swift framework.