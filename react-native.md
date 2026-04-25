Very easy native splash screen on Xcode
https://medium.com/@kelleyannerose/react-native-ios-splash-screen-in-xcode-bd53b84430ec

Init rn app on specific rn version
(rn cli 2.0.1+)
react-native-cli init --version="react-native@0.59.10" my project

// rn network debug
https://github.com/jhen0409/react-native-debugger/issues/382
```
// add to index.js
global.XMLHttpRequest = global.originalXMLHttpRequest || global.XMLHttpRequest;
global.FormData = global.originalFormData || global.FormData;

if (window.FETCH_SUPPORT) {
  window.FETCH_SUPPORT.blob = false;
} else {
  global.Blob = global.originalBlob || global.Blob;
  global.FileReader = global.originalFileReader || global.FileReader;
}
```