ARFoundation is an API developed by Unity Technologies to allow developers to create cross platform AR applications with the Unity Editor. ARFoundation can compile to ARCore on Android, ARKit on iOS, Microsoft HoloLens, and the Magic Leap HMD. 

This purpose of this wiki page is to briefly cover the basics of AR Foundation. 

## XR Plugin Management
Different platforms can have different APIs to build to. For example, on Android, you can build for ARCore, but also Oculus's API, as the Meta Quest HMD runs an android-based OS. And on Windows, there are numerous different AR/VR APIs that Unity can build to. 

The XR Plugin Management Package adds a new menu option in the Project Settings that allows us to choose which API ARFoundation will compile for. For Android you should choose ARCore. You shouldn't need to choose anything for iOS as the only apple compatible API as of writing this is ARKit. 

If this option doesn't show up, check your Package Manager to see if this package, as well as the ARCore/ARKit/ARFoundation package is installed.

## Scene Structure
For ARFoundation to work, there must be an AR Session, AR Session Origin, and AR Camera. 

The AR Session is what handles all the AR calculations. There isn't much here, it just needs to be present. The way that the AR Session is handled in this project is that it sits in the ARFoundation scene. Since scenes are loaded Additively, they're simply stacked on top of each other. Since the ARFoundation scene is never unloaded, it will always be there to process AR.