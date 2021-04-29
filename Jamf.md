## Enrolling a device
When enrolling a device there are 3 options.
   Automatically enroll through apple business manager on device purchase. This is no touch deployment and configuration out of the box can be set up by changing the pre-stage enrollments options in Jamf pro.
    Remote connect to users device through zoom
    Ask user to allow remote access through zoom
    Open spotlight and search for terminal
    Enter command below into terminal:
    sudo profiles renew -type enrollment
    Click the push notification in the top right corner
    This should bring up system preferences, if not select it manually.
    Press allow downloads if necessary. 
    Wait until Mdm profile system preferences and enforce file vault are installed as profiles
##