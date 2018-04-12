# Troubleshooting some issues

- Unable to debug application through Visual Studio
    #### Problem
    I'm trying to debug my application using Visual Studio, but I got this message:
    > Couldn't connect to logcat, GetProcessId returned: 0
    In LogCat, I can see the following error:
    ```
    > F/monodroid( 9918): Do you have a shared runtime build of your app with AndroidManifest.xml android:minSdkVersion < 10 while running on a 64-bit Android 5.0 target? This combination is not supported.
    > F/monodroid( 9918): Please either set android:minSdkVersion >= 10 or use a build without the shared runtime (like default Release configuration).
    ```
    #### Solution
    Thanks to [this comment](https://bugzilla.xamarin.com/show_bug.cgi?id=31807#c16) on Xamarin BugZilla
    - Uninstall `Mono Shared Runtime` package from the device
    - Uninstall the application from the device

- Unable to rebuild although I changed nothing!
    #### Problem:
    I'm not able to rebuild the application, but I changed nothing in the code!

    #### Solution 1:
    1. Clean the solution
    1. Rebuild the entire solution

    #### Solution 2:
    1. Clean the solution
    1. Close Visual Studio
    1. Delete all `bin`and `obj` folders in projects folders
    1. Start Visual Studio
    1. Rebuild the solution

- Xamarin.Messaging error while building on iOS
    #### Problem

    ```
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): warning : An error occured on the receiver while executing a post for topic xvs/Build/4.9.0.753/execute-task/NeovigieApp.iOS/d45a989002fIBTool and client build9812gra
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): warning : An error occured on client Build490753 while executing a reply for topic xvs/Build/4.9.0.753/execute-task/NeovigieApp.iOS/d45a989002fIBTool
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): warning :    at Xamarin.Messaging.Client.MessagingClient.<PostAsync>d__23`2.MoveNext() in E:\A\_work\16\s\External\messaging\src\Xamarin.Messaging.Client\MessagingClient.cs:line 178
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): error : AggregateException: One or more errors occurred.
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): error : MessagingRemoteException: An error occured on client Build490753 while executing a reply for topic xvs/Build/4.9.0.753/execute-task/NeovigieApp.iOS/d45a989002fIBTool
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): error : ArgumentException: Failed to parse PList data type: 
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): error : ArgumentException: Must specify valid information for parsing in the string.
    2>C:\Program Files (x86)\Microsoft Visual Studio\2017\Professional\MSBuild\Xamarin\iOS\Xamarin.iOS.Common.targets(1319,3): error : 
    ```
    #### Solution
    Check your provisioning profile, you might be using the wrong.