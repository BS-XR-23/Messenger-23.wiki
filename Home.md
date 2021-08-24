**Quick Start**

This section shows you how to prepare, build, and run the sample application.

**Obtain an App ID**

To build and run the sample application, get an App ID:

1. Create a developer account at [agora.io](https://dashboard.agora.io/signin/). Once you finish the signup process, you will be redirected to the Dashboard.
1. Navigate in Agora Console on the left to **Projects** > **More** > **Create** > **Create New Project**.
1. Save the **App ID** from the Dashboard for later use.

**Run the Application**

1. All the SDKs needed are already in the project. Please check the reference section for download links.
1. Open **Assets** > **V1.0** > **Scenes** in your Unity3D Editor. And Open platform specific scene.
1. Next go into your Hierarchy window and select **Managers**, in the Inspector add your **App ID** to to the **AppID** Input field in MessengerManager component.
1. Optional: to change token generator server address please change the base url and sub URLs, where needed. 

**How To Use The Messenger**

1. Run The application and login with any name you desire.
1. Ask another user for their username or open another instance. Click on the Add Friend button and type the name of the friend and Press Add friend.
1. A New Conversation will be created in your inbox.
1. Now you can Chat, Audio/Video Call with each other.


**Test in Editor**

1. Go to **File** > **Builds** > **Platform** and select either Windows or Mac depending on the device you are working on.
1. Press the Unity Play button to run the example scene

**Deploy to Windows, Mac, Android and iOS**

Simply follow the regular Unity deployment work flow.

**Resources**

- Dive into [Agora SDK Samples](https://github.com/AgoraIO) to see more tutorials
- Take a look at [Agora Use Case](https://github.com/AgoraIO-usecase) for more complicated real use case
- Repositories managed by developer communities can be found at [Agora Community](https://github.com/AgoraIO-Community)
- If you encounter problems during integration, you can ask question in [Stack Overflow](https://stackoverflow.com/questions/tagged/agora.io)


