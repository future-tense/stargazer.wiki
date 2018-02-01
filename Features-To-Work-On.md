## Major Stuff
* Implement ASCII block export of encrypted and unencrypted keypair material as alternative display option wherever QR codes are presented. (https://github.com/johansten/stargazer/issues/55)


## Minor Stuff
* Application -> About Application [NOOPs](https://github.com/johansten/stargazer/blob/master/electron/index.js#L27)  (at least on Linux... - looks like 'orderFrontStandardAboutPanel' might be a MacOS-only feature so we probably need some "process.platform !== 'darwin'" logic added.)  