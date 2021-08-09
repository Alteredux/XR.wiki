# Convert to Mirror with MirrorConverter

1. Install Mirror [from the Unity Asset Store](https://assetstore.unity.com/packages/tools/network/mirror-129321)
2. Download and open latest unity package of https://github.com/Lymdun/MirrorConverter/releases
3. Click on Import  
![image](uploads/0dc01fffae0cc43c0da6f041adc550d9/image.png)
4. Restart Unity
5. Convert prefabs, scenes and scripts  
![image](uploads/fec26902e3476213f1707f1036c80213/image.png)

# Fix Compile Time Errors  
1. Comment out code blocks causing errors in Assets/Scripts/Network/NetworkHelper.cs  
2. [Install Dissonance Integration for Mirror](https://api.unity.com/v1/oauth2/authorize?client_id=asset_store_v2&locale=en_US&redirect_uri=https%3A%2F%2Fassetstore.unity.com%2Fauth%2Fcallback%3Fredirect_to%3D%252Fpackages%252Ftools%252Fintegration%252Fdissonance-for-mirror-networking-143290&response_type=code&state=d986fb45-82f6-4aec-b4c1-2eefa1dca23b)  
3. Delete Assets/Dissonance/Integration/UNet_HLAPI folder  
4. Discard changes in Assets/HTC.UnityPlugin/ViveInputUtility/Scripts/Editor/VIUVersionCheck.cs with Git  
5. Discard changes in Assets/Oculus with Git

# Fix Runtime Errors
1. `Exception: Cannot find a voice network component. Please attach a voice network component appropriate to your network system to the DissonanceVoiceComms' entity. Dissonance.DissonanceComms.Start () (at Assets/Plugins/Dissonance/DissonanceComms.cs:339)`  
Add Mirror Ignorance Comms Network script to DissonanceSetup Variant object in the Unity main scene.
2. `NetworkAvatar.GetInstance is null in Assets/Scripts/UI Scripts/JustOnServer.cs`  
Remove deleted script reference (HLAPI Player) on DissonanceSetup Variant object in the Unity main scene.

# Configure NetworkManager
1. Set the NetworkAvatar prefab as Player Prefab
2. Add registered Spawnable Prefabs