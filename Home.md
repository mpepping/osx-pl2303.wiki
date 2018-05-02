To all: 

The driver compiles on 10.13.  The following was needed to perform.

1) Get MacOS SDK.  I'd downloaded and targeted MacOS 10.10 and built on a 10.13 machine.
2) One of a) reboot computer to restore mode and disable kernel signing extensions, or b) get Developer ID signing credentials and sign after building.
3) Typical kernel deployment steps of chown 755, chmod root:wheel, and locate in /Library/Extensions (updated to this spot a few releases back)
