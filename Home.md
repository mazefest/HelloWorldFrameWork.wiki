
### Creating XCFramework
You will have to create a xcarchive for the specific sdk you want the framework to be compatible with, you can get a list of the sdks with the command; 

`xcodebuild -showsdks`

You will get the following output

```
iOS SDKs:
	iOS 14.5                      	-sdk iphoneos14.5

iOS Simulator SDKs:
	Simulator - iOS 14.5          	-sdk iphonesimulator14.5

macOS SDKs:
	DriverKit 20.4                	-sdk driverkit.macosx20.4
	macOS 11.3                    	-sdk macosx11.3

tvOS SDKs:
	tvOS 14.5                     	-sdk appletvos14.5

tvOS Simulator SDKs:
	Simulator - tvOS 14.5         	-sdk appletvsimulator14.5

watchOS SDKs:
	watchOS 7.4                   	-sdk watchos7.4

watchOS Simulator SDKs:
	Simulator - watchOS 7.4       	-sdk watchsimulator7.4
```

If you wanted to create a framework for only the phone and watch simulator you will need to use;
`watch simulator` and `iphonesimulator` when archiving the framework in the following commands.


### Creating XCArchives

Create xcarchive for watch simulator with the following command 
```
XCODEBUILD archive \
-scheme HelloWorldFramework \
-archivePath ~/Desktop/HellowWorld-watchsimulator.xarchive \
-sdk watchsimulator \
SKIP_INSTALL=NO
```

Create xcarchive for phone simulator with the following command 
```
XCODEBUILD archive \                                                          
-scheme HelloWorldFramework \                                                                                           
-archivePath ~/Desktop/HellowWorld-iphonesimulator.xarchive \                                                                  
-sdk iphonesimulator \                                                                                                        
SKIP_INSTALL=NO   
```

Once you run these commands you will see `** ARCHIVE SUCCEEDED **` and the XCArchives will appear where you specified.

![](https://user-images.githubusercontent.com/45981131/120826472-1a8cea00-c520-11eb-8a73-e3edd0a846fe.png)

Next to combine these frame works you will run the following command;

```
xcodebuild -create-xcframework \                                              
-framework ~/Desktop/HellowWorld-iphonesimulator.xarchive.xcarchive/Products/Library/Frameworks/HelloWorldFramework.framework \
-framework ~/Desktop/HellowWorld-watchsimulator.xarchive.xcarchive/Products/Library/Frameworks/HelloWorldFramework.framework \
-output ~/Desktop/HelloWorldFramework.xcframework
````

After running this command correctly you will be prompted with
`xcframework successfully written out to: /Users/****/Desktop/HelloWorldFramework.xcframework`

and the .xcframework should appear where specified.

![](https://user-images.githubusercontent.com/45981131/120827552-29c06780-c521-11eb-9056-52c609d9eca4.png)

## Adding to your Project

Open up the project you wish to add the framework to and navigate to the targets you wish to add it to. Under the general tab you will find a category `Frameworks, Libraries and Embedded Content` simply drag and drop the .xcframework folder to this area and make sure the status is set to `embed and sign`

![](https://user-images.githubusercontent.com/45981131/120828099-bd923380-c521-11eb-9e66-810170a56f57.png)

## Importing your Framework

Simply import your framework and your done!

![](https://user-images.githubusercontent.com/45981131/120828472-2ed1e680-c522-11eb-9361-34b8dbf97064.png)


