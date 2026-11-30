# iOS
This section documents the process to build your own sable_rapier_aarch64_ios.dylib and get Sable to work on iOS.

> It is not necessary to follow all of those steps! I've already done all of the work for you.
> You can skip to step 3 if you're not a developer or don't want to build everything yourself.

## The problem
The first issue with Sable is that it ships with system libraries for its physics engine (a fork of Rapier). In combination with the issue that it detects the operating system on iOS devices as "Mac OS X" and the previously mentioned one, it tries to load load that macOS system library on your device which is a) not signed and b) compiled for macOS, so it might not even work in the first place, as you can see on the image below:

<img alt="Library load error" src=".github/images/library-load-error.jpg" width="50%"/>

In my first fix I have just provided the compiled iOS library which is built against the iOS SDK. Problem a) didn't come to my mind until iOS 27 released. A workaround to still load unsigned libraries had been patched, so now the Amethyst launcher was unable to load it anyway:
`[DyldLVBypass] Hook disabled! Loading unsigned dylib will cause code signature error.`

That leads to this Sable error:
```log
[Server thread/ERROR] [de.ry.sa.Sable/]: Sable has failed to load the natives needed for its Rapier pipeline. Please report with system details and logs to https://github.com/ryanhcode/sable/issues
java.lang.UnsatisfiedLinkError: /private/var/mobile/Containers/Data/Application/610C235B-16A6-4E3D-ACA1-58C518063A41/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default/.sable/natives/sable_rapier_aarch64_macos.dylib: dlopen(/private/var/mobile/Containers/Data/Application/610C235B-16A6-4E3D-ACA1-58C518063A41/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default/.sable/natives/sable_rapier_aarch64_macos.dylib, 0x0001): tried: '/private/var/mobile/Containers/Data/Application/610C235B-16A6-4E3D-ACA1-58C518063A41/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default/.sable/natives/sable_rapier_aarch64_macos.dylib' (code signature invalid in <2034C9DD-F2A5-3DB3-8C18-48CB8DC9C8CD> '/private/var/mobile/Containers/Data/Application/610C235B-16A6-4E3D-ACA1-58C518063A41/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default/.sable/natives/sable_rapier_aarch64_macos.dylib' (errno=1) sliceOffset=0x0000
```

To fix that, I tried to sign the library first but later I found out that even if I would be able to sign it, it would still appear as unsigned to other devices. The next idea was "abusing" LiveContainers "Tweaks" feature, which still worked on iOS 27.

However, Sable extracts the library it wants to use into the game directory and uses that instead. 
This led to me patching the `Rapier3D` class to allow loading a custom library from your device and the `Sable` class to help users identify the path of the library on their device as iOS doesn't offer a simple "copy path" option.

And that's it! Now you can load a custom library that was built with the correct SDK and automatically signed by LiveContainer.

> If you're an experienced Apple developer and think that this could've been solved in a better was, feel free to leave feedback. I'm trying to get into Apple development, however this is my first attempt so far.

## Build Requirements
* A MacOS machine (or a VM, using for example reims-vgpu)
* An Apple Developer license (free)
* XCode and XCode Command line tools installed
* An iOS SDK installed through XCode
* Rust installed
* Java 21+ (JDK)
* L4Z, unzip and zip packages installed

## 0. Initial Setup
1. Clone the repo
2. Navigate to `sable_rapier/src/main/rust`
3. Run `rustup toolchain install nightly`
4. Run `rustup target add aarch64-apple-ios`

> Note: You can execute the commands from step 3 and 4 after the initial setup to update rust and dependencies

## 1. Build the library
1. Run `cargo build --release --target aarch64-apple-ios -p sable_rapier`
2. Rename the built `libsable_rapier.dylib` to `sable_rapier_aarch64_ios.dylib`

## 2. Incude Sable Natives
In some scenarios, only having the built dylib won't work. The more reliable way is to build the entire sable mod jar with the additional iOS library. This fork already contains a patch in Rapier3D.java to differentiate between iOS and macOS.

1. Navigate to `/sable_rapier/src/main/resources/natives/sable_rapier/`
2. Decompress and unzip the existing `sable_rapier_binaries.zip.l4z` using `lz4 -d sable_rapier_binaries.zip.l4z sable_rapier_binaries.zip && unzip sable_rapier_binaries.zip -d sable_rapier_binaries`
3. Move your built iOS dylib into the newly created `sable_rapier_binaries` directory
4. Repack the zip using `rm -f sable_rapier_binaries.zip && cd sable_rapier_binaries && zip -r ../sable_rapier_binaries.zip . && cd ..`
5. Compress the zip back to l4z using `rm -f sable_rapier_binaries.zip.l4z && lz4 -f sable_rapier_binaries.zip sable_rapier_binaries.zip.l4z`
6. Finally, build the mod by navigating back to the repo root and executing `./gradlew build`. The built jars will appear in `fabric/build/libs` and `neoforge/build/libs`

## 3. Play the game
> If you didn't build the mod and sable natives: All files mentioned here are available in the `Releases` tab on this GitHub repository.

> **Requirements**
> * LiveContainer
> * A Minecraft Launcher installed inside of LiveContainer (Amethyst in this example)
> * A working JIT setup

1. Put the patched Sable mod JAR into your instances' mods directory
2. Launch the game and try to open a world (You will crash)
3. In the crash log, look for those log lines:
```log
[13:05:53] [modloading-worker-0/INFO] [de.ry.sa.Sable/]: Working directory: /var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default (game directory: /var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/Data/Application/22069A45-D7ED-4780-BAC6-CB1279CC570D/Documents/instances/default)
[13:05:53] [modloading-worker-0/INFO] [de.ry.sa.Sable/]: Guessed LiveContainer directory: /private/var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/
[13:05:53] [modloading-worker-0/INFO] [de.ry.sa.Sable/]: Suggested tweak path for the iOS native: /private/var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/Tweaks/Sable/sable_rapier_aarch64_ios.dylib
```
4. Open LiveContainer, go to the `Tweaks` tab and create the `Sable` Tweak folder
5. Import the compiled (or downloaded) `sable_rapier_aarch64_ios.dylib` into that folder
6. Go to your launchers' app settings in LiveContainer and select the `Sable` tweak folder
7. Copy the suggested tweak path from the crash logs (In this case `/private/var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/Tweaks/Sable/sable_rapier_aarch64_ios.dylib`)
8. Start your Minecraft launcher
9. Open the settings of the instance you want to play on
10. Under `JVM Launch Arguments` enter `-Dsable.natives.path=<copied path from crash log>` (e.g. `-Dsable.natives.path=/private/var/mobile/Containers/Data/Application/B4B2AFF7-3B0B-4870-8D59-55125ED21227/Documents/Tweaks/Sable/sable_rapier_aarch64_ios.dylib`)
11. Launch the game and start playing!
