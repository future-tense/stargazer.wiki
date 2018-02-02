## Major Stuff
* Implement ASCII block export of encrypted and unencrypted keypair material as alternative display option wherever QR codes are presented. (https://github.com/johansten/stargazer/issues/55)
Providing this will allow a user to obtain their secret key in order to perform operations such as an account merge using a separate service.  It would also allow for doing things like backing up your key material without having to get a QR reader involved.


## Minor Stuff
* Application -> About Application [NOOPs](https://github.com/johansten/stargazer/blob/master/electron/index.js#L27)  (at least on Linux... - looks like 'orderFrontStandardAboutPanel' might be a MacOS-only feature so we probably need some "process.platform !== 'darwin'" logic added.)  
* Package signing.  Let's improve the trustworthiness of code that's being distributed by signing release packages and publishing sha256sums.
* Upgrade AppImage to version 2 for releases.  
* Develop tests / CI pipeline, and have a 'testing' release rebuilt on every commit to speed up the testing process.