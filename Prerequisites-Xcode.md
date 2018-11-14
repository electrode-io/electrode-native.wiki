# Xcode Build issues

- Please install Xcode 10/10.1
- Remove rncache: `rm -rf ~/.rncache`
- Install platform version `0.24.5`: `ern platform use 0.24.5`
- Run `ern run-ios` from your miniapp directory.

If the issue still exists, please open `ErnRunner.xcodeproj` in Xcode. Run & build using Xcode. And please send us the error log.

Notes:
 - You should install iOS simulators before running `ern run-ios`
 - Eagle network of Walmart seems to block download some of the libraries. Please switch to `walmartwifi` (public wifi) 


# React Native mismatch error
- `rm -rf ~/.ern/containergen`
- `ern run-ios` 

