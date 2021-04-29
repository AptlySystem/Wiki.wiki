## Enrolling a device
When enrolling a device there are 3 options.
   Automatically enroll through apple business manager on device purchase. This is no touch deployment and configuration out of the box can be set up by changing the pre-stage enrollments options in Jamf pro.
If the device has been added into jamf by apple business manager but was not automatically enrolled you will need to download the profile with a terminal command
>Remote connect to users device through zoom <br/>
>Ask user to allow remote access through zoom <br/>
>Open spotlight and search for terminal <br/>
>Enter command below into terminal: <br/>
>*sudo profiles renew -type enrollment* <br/>
>Click the push notification in the top right corner <br/>
>This should bring up system preferences, if not select it manually. <br/>
>Press allow downloads if necessary. 
>Wait until Mdm profile system preferences and enforce file vault are installed as profiles <br/>
##