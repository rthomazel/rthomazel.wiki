# make macos always open an app in full screen.
System Preferences > General > "close windows when quitting an app" turn this off
Open app, make it full-screen.
Quit while in full screen to "remember" full screen for that app

# mac linux compatibility

## mktemp

macos mktemp from 2022 accepts six X as placeholder, like linux mktemp, but the placeholders must be at the end of the string; besides this invocation is the same

## sed

avoid omitting `-e` to `sed` to pass expression as it could cause parse issues if multiple expressions.

`-i` on linux means to edit in place but on mac sed it makes a backup of the file.
Mac usage looks like this: `sed -i '' -e matchme files.txt` to create no backup.
Providing `-i ''` avoids strange errors like `invalid command code .`

overall it's easier to require gsed to be installed and code for gnu sed

## sleep

Takes only a number, seconds, as argument, contrary to linux sleep that can take "1s"