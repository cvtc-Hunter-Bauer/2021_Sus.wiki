There are some import steps that need to be taken when it comes to protecting your app against security threats. One of the main threats to apps are if your data can be accessed from other apps. This can be mitigated by using internal storage as Android itself protects against this by making it only accessible to your app. Apps that require permissions can cause security issues as it can give access to other features that can make your app vulnerable like the camera and microphone. To mitigate this, it is good practice to try to design your app with as few of permission requirements as possible. If you must use permissions, it’s a good idea to require a signature permission. This will only allow apps with the same signature permission. 

Input validation is another issue that can cause security issues. Using data with queries can cause SQL injection issues that could damage your app data. This can be mitigated by checking the user input and filtering out or disallowing user input of not normal characters are entered. There are several other security issues that can arise however, these are the main issues that could come to life within our app. 

One way that we could improve our apps security is to disallow access to apps content providers applying a signature permission. by adding the signature-based permissions only apps with the same security level will be able to share with our app. Next is to have our shared preferences in private mode. This will make the data that is passing between Activities less accessible. Third is to use data validation to protect against SQL injection. implementing this at our areas of user input will help protect against this issue.




References used-

https://developer.android.com/topic/security/best-practices 
https://developer.android.com/training/articles/security-tips
https://www.hokuapps.com/blogs/android-app-development-security-risks-what-you-should-know/ 