After creating Broadcast Upload extension and making changes in required files, you have to install `Agora` pod for this target.

1. Open Podfile and add below lines at the end of file as shown in Screenshot and run `pod install` command.
```ruby
target 'ScreenShareBroadcast' do
    pod 'AgoraRtcEngine_iOS'
end
```

_**Note 1: `ScreenShareBroadcast` is for reference. You have to set same name you have chosen for `Broadcast Upload Extension` target.**_

_**Note 2: Please make sure you have already installed `react-native-agora` node module.**_

![Pod file change](https://raw.githubusercontent.com/rohitphogat19/sample_mobile_videos/main/pod_file_changes.png)
