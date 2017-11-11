Design and Implementation of Attendance Tracking and Monitoring System using BLE Beacon

Mertcan Kökcür 201411036

Melihşah Akın 201411202

Berkan Gürel 201611672


* *1. Literature Review*

** *1.1. Related Technologies*

*** *1.1.1.	BLE Beacon*
       Following the position of the someone or indicating the location of the buildings in indoor and outdoor places, Global Positioning System has been an only technology option for years. However, for the indoor positioning, GPS is not beneficial because it requires untainted signals from some satellites. Naturally, buildings can’t provide this requirement. Although we can detect the position of people in the meaning of coordinates, we can’t detect the position of them when they are inside the building while we are using the GPS technology. Consequently, a new technology is produced called “Indoor Positioning System(IPS)”. This technology provides tracking the people when they are inside. To be able to implement this technology, Bluetooth Low Energy(BLE) can be used for IPS. BLE signals are used for detecting the position of someone inside the building with a short-range wireless transmission to ensure low energy consumption and small sized devices. [1]  For processing and implementing these signals, a device is produced that is called “BLE Beacon”. BLE Beacon devices can be called as “super-small” computers with Bluetooth radios. [2]

       If we want to talk about importance of BLE technology, we must say that this technology can provide to secure the information between two devices while they are in close range. Additionally, BLE Beacons can offer a cost-effective solution for indoor positioning. [3]

       In lectures or offices, this technology can be used for attendance tracking easily by developing a simple application which will be in touch with both server and the mobile phones of the employees. By placing the several BLE Beacon devices to different parts of lecture halls or offices, students and employees can easily be tracked inside of the building. What we are trying to do in this project is students can be tracked by BLE Beacon to ensure a consistent attendance in lectures and decrease the instructor’s workload on attendance tracking. 


** *** *1.1.2.	Beacon Proximity Technologies*

*** *A. Eddystone*

        BLE Beacon technology can be implemented in different platforms such as Android and iOS. Google is created a platform called “Eddystone” that can easily work with Android and iOS technologies. Eddystone is one of the platforms of the Beacon devices that works with Google Proximity Beacon API. By using this platform, Beacons can be deployed to both fixed places such as apartments, schools etc. and movable objects such as cars,  trains. [3]

*** *B. iBeacon*

       Nowadays, even the smartphones can be used as BLE Beacon device. Thus, the range of the BLE signals can be easily enhanced. In 2013, Apple Inc. introduced the iBeacon technology within the iOS7. iBeacon technology is one of the platforms of the Beacon devices [2]. If we want to talk about the benefits of this technology, we must say that iBeacon technology is a highly power-efficient solution for projects. Thus, the costs that can be spent on the power and energy can be decreased. Additionally, this technology is built with compatibility and portability. This means that this technology can be used both in iOS and Android platforms. So, this feature can minimize the difficulties which can occur when the requirements of the project are changed during the project development. [4][5]

*** *C. AltBeacon*

       AltBeacon is known as a protocol specification and can be used for defining a message format for beacon advertisements and these advertisements can be transmitted by devices (also can be called as sources) to nearby devices (also can be called receivers). Likewise, in the other platforms or protocols, AltBeacon has its own requirements. This protocol’s functionality is not limited with single-function devices, but can work as a feature with the devices that have Bluetooth Low Energy Signals and which have the requirements that are defined in Bluetooth Low Energy Specification 4.0. [6] 

** *1.1.3.	Web Services: Windows Communication Foundation*

        Today, desktop applications, mobile applications and web based applications become to run with the same data. In other words, same application data is used in different platforms at the same time. In multi-platform systems where you have accessed to the same resource, all these platforms accesses to data according to certain standards to protect data integrity. The name of the technology that provides these standards is web services [7].

	From the past to present day, different service models have been developed for web service communication. Although Service-Oriented Architecture (SOA) is not new, one of the popular IT concepts of today must be Service-Oriented Architecture. One of the popular example of the web services is .NET. Before WCF (Windows Communication Foundation), .NET provides different opportunities to create services under .NET framework. Now, the latest programming model for creating and managing service oriented applications is WCF. Windows Communication Foundation is Microsoft's next step in building service oriented applications after .NET framework. WCF provides features to applications to communicate with each other in different platforms [8]. The WCF architecture includes SOAP, WebHTTP, DATA, RIA, Workflow service models. In this architecture, SOAP is appropriate in interoperability standards and is a service model that can communicate with some languages like Java. WebHTTP service model includes skills that provides Uniform Resource Identifier (URI) based service operations with restful approaches. DATA service model is used when developers want to present data models within a restful interface. RIA is a middle layer service model that makes easy to be used and managed both client and server side of internet applications like Silverlight. Workflow service model is used for applications that has to be run in long term and requires continuity [9]. 


** *1.1.4.	Major Mobile Platforms*

*** *A. Android*

       Android is developed by Google. Google improved Android in November 2007. Android is an open source arena for software developers. Android is used Linux Kernel based and Java libraries. [10] Android Studio is used for developing Android Application. Android Studio is better designer then other IDE. Developers used Android Studio for JetBrains Intellij Idea because JetBrains comforting good designs. Google provide own libraries reach Android Studio. Application development is easy. Android Studio provide writing code, publish and debugger is easier.
Android is using sql database from SQLite. SQLite is an Open Source Coded Database embedded in Android. The memory capacity required for operation is very small. SQLite is available on all Android devices. On Android, you do not need to install or configure anything to use the SQLite database.

***


*** *B. iOS*

       iOS is developed by Apple. Apple improved IOS in 2007. [10] Applications for iOS are written in Swift. The powerful programming language that is also easy to learn. Swift is a powerful and intuitive programming language for macOS, iOS, watchOS and tvOS. Writing Swift code is interactive and fun, the syntax is concise yet expressive, and Swift includes modern features developers love. Swift code is safe by design, yet also produces software that runs lightning-fast. Swift is an open source. Swift 4 was developed in the open at Swift.org, with source code, a bug tracker, mailing lists, and regular development builds available for everyone. [13]







** *1.2.	Related Studies*

//TODO












*  *References*

[1]- Subedi, S., Kwon, G. R., Shin, S., Hwang, S. S., & Pyun, J. Y. (2016, July). Beacon based indoor positioning system using weighted centroid localization approach. In Ubiquitous and Future Networks (ICUFN), 2016 Eighth International Conference on (pp. 1016-1019). IEEE.

[2]- Newman, N. (2014). Apple iBeacon technology briefing. Journal of Direct, Data and Digital Marketing Practice, 15 (3), 222-225.

[3]- “Google	 Eddystone™	 and Platform	 Overview” Available at: https://developers.google.com/beacons/overview

[4]- Conte, G., De Marchi, M., Nacci, A. A., Rana, V., & Sciuto, D. (2014, November).BlueSentinel: a first approach using iBeacon for an energy efficient occupancy detection system. In BuildSys@ SenSys (pp. 11-19).

[5]- Zou, H., Jiang, H., Luo, Y., Zhu, J., Lu, X., & Xie, L. (2016). Bluedetect: An ibeacon-enabled scheme for accurate and energy-efficient indoor-outdoor detection and seamless location-based service. Sensors, 16(2), 268.

[6]-Altbeacon[Online]. Avaliable at: https://github.com/AltBeacon/spec

[7]- S. Klein, Professional WCF programming. Indianapolis, IN: Wiley Pub, 2007, pp. 3-37.

[8]- E. Newcomer and G. Lomow, Understanding SOA with web services. Upper Saddle River, NJ ; Munich [u.a.]: Addison-Wesley, 2007.



[9]- "What Is Windows Communication Foundation", Docs.microsoft.com, 2017. [Online]. 
Available: https://docs.microsoft.com/en-us/dotnet/framework/wcf/whats-wcf. 
[Accessed: 29- Oct- 2017].
 

[10]- Gronli, T. M., Hansen, J., Ghinea, G., & Younas, M. (2014, May). Mobile application platform heterogeneity: Android vs Windows Phone vs iOS vs Firefox OS. In Advanced Information Networking and Applications (AINA), 2014 IEEE 28th International Conference on (pp. 635-641). IEEE.

[11]- Android Studio The Official IDE for Android. (2017, October 25). Retrieved October 29, 2017, from https://developer.android.com/studio/index.html.

[12]- SQLite Home Page. (n.d.). Retrieved October 29, 2017, from https://www.sqlite.org/

[13]- Swift Apple Developer. (2017, November). Retwieved November 01,2017 from https://developer.apple.com/swift/


***
