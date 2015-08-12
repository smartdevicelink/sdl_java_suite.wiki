In order to support USB connectivity to SDL head units your AndroidManifest.xml will have to include the following.

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest ...>
    <!-- Minimum SDK version 12 is required -->
    <uses-sdk android:minSdkVersion="12"/>

    <!-- Required to use the USB Accessory mode -->
    <uses-feature android:name="android.hardware.usb.accessory"/>

    <application>
        <!-- Receive intent for USB Accessory connections -->
        <intent-filter>
            <action android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"/>
        </intent-filter>
        <meta-data
         android:name="android.hardware.usb.action.USB_ACCESSORY_ATTACHED"
         android:resource="@xml/accessory_filter"/>
    </application>

</manifest>
```

You should also include an `accessory_filter.xml` resource with the following information.
```xml
<?xml version="1.0" encoding="utf-8"?>
<resource>
    <usb-accessory
        manufacturer="SDL"
        model="Core"
        version="1.0"/>
</resource>
```