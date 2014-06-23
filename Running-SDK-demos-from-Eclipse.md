After checking out project in Eclipse go to `File > New > Other` and select `Android Project from Existing Code`.

![Android Project from Existing Code](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse1.png)

As a `Root Directory` select `Demos` directory from SDK. From projects to import select only one that has `src/java` in the name.

![Selecting projects to import](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse2.png)

Now right click on project in Navigator and select Properties.

![Selecting project properties](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse3.png)

Select `Java Build Path > Source` and add `java` source folder. By default Eclipse adds `src` folder in which there are no sources. We follow Maven/Gradle directory structure and that's why there is this mismatch. You can safely remove `AllDemosActivity/src` from that list.

![Selecting project properties](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse4.png)

Now select `Libraries` and choose `Add External JARs`. Select `estimote-sdk-preview.jar` from `EstimoteSDK` directory.

![Add library](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse5.png)

Last thing is to go to `Order and Export` and select checkbox next to `estimote-sdk-preview.jar`. That indicates that jar will be added to assembled apk.

![Export library](https://raw.githubusercontent.com/wiki/Estimote/Android-SDK/eclipse6.png)

All done. Select `Project > Clean` for safety and run demos as Android application.