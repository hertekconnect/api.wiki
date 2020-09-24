Each element has a `status` and `statusCategory`. 

The status is the current, specific `status` of the element, e.g. `DEVICE MISSING`. The `statusCategory` groups different statuses into, well, a category, so an element with status `DEVICE MISSING` will have `statusCategory: MALFUCTION`.

**Note** when an element is disabled, it will retain its original `status`, but the `statusCategory` will be `DISABLEMENT` regardless. 

Following is a list of `statusCategory` and the `status`es that are mapped to that category. This is a prioritized list. This means that status categories higher on this list take precedence over lower items. If an installation has an element with `statusCategory: DIRTY` and another with `statusCategory: FIRE`, the installation status will be `FIRE`. 

## FIRE
A fire alarm can be triggered by a detector. 

 * `FIRE_ALARM`
 * `FIRE_EVACUATE`
 * `NETWORK FIRE`
 * `FIRE ROUTING ACK`
 * `FIRE PROTECTION ACK`

## ALARM
An alarm in this statusCategory is not a fire alarm, but is used for something else i.e. CO-detectors/ bomb / amok alarm (stay where you are) /Tornado

 * `ALARM 1`
 * `ALARM 2`
 * `ALARM 3`
 * `FSD DOOR OPEN`
 * `SECURITY_ALERT`

## VERIFYING
Verifying is a status that can be created when verification is configured in the fire system to reduce nuisance. Verifying means a fire alarm with 4 minutes to verify, only the sounders in that area will sound. After 4 minutes, verifying becomes a real fire alarm, and all sounders in the system will sound. A verifying status can become a fire alarm within the 4 minutes: by a positive verification of a user, or by a second detector or multi sensor that also detects something. 

 * `VERIFYING`

## PRE_ALARM
A pre alarm is created when the detector value rises but does not clearly indicate fire (i.e. slowly developing fire)

 * `PRE_ALARM`

## MALFUNCTION
There are different malfunction states possible. Each status says something specific about the element it applies to. For example "too high" can be a malfunction of a deviceType: battery. 

 * `DEVICE MISSING`
 * `NEW DEVICE`
 * `CORRUPT DATA`
 * `DOUBLE ADDRESS`
 * `TYPE CHANGE`
 * `UNABLE TO CALIBRATE`
 * `MODE FAILED`
 * `NOT COMMISSIONED`
 * `OPEN CIRCUIT`
 * `SHORT CIRCUIT`
 * `DEVICE FAULT`
 * `TOO HIGH`
 * `TOO LOW`
 * `PROGRAM MEMORY FAULT`
 * `CONFIG MEMORY FAULT`
 * `DISPLAY FAULT`
 * `CPU RESET`
 * `SOUNDER MISSING`
 * `SOUNDER FAULT`
 * `SUPPLY FAULT`
 * `INPUT FAULT`
 * `NETWORK LOST`
 * `NETWORK NODE MISSING`
 * `RTC FAULT`
 * `FT NETWORK FAULT`
 * `UNAPPROVED`
 * `OVERLOAD`
 * `EARTH FAULT`
 * `DUPLICATE ZONE`
 * `ISOLATOR OPEN`
 * `SEQUENTIAL ADDRESSING`
 * `MAIN BATTERY LOW`
 * `BACKUP BATTERY LOW`
 * `EXTERNAL INTERFERENCE`
 * `FATAL FAULT`
 * `CONFIGURATION CHANGED`
 * `BATTERY FAULT`
 * `SIGNAL STRENGTH FAULT`
 * `TAMPER`
 * `HIGH RESISTANCE FAULT`
 * `OUT OF PAPER`

## SUPERVISORY
A supervisory warning is a warning outside of the fire system, i.e. water level of the connected sprinkler system is too low. Supervisory is a malfunction warning for external systems. 

 * `SUPERVISORY`

## DISABLEMENT
This statuscategory means that outputs, elements, groups of zones are disabled. It might look like the status of disabled elements are still functioning, but the fire system does not react to it or show this status except for the status: fire. So for al statusses (except fire) the following behaviour is expected: if an element with a malfunctioning status is disabled, the malfunction led on the fire panel goes off. If this element is enabled the malfunction status will appear again. In contrast: If an element in status "fire" is disabled, the statuscategory is still fire. This is the case till the status "fire" is changed by a reset.     

 * `GROUP_DISABLE`
 * `DEVICE DISABLE`
 * `OUTPUTS DISABLE`
 * `ZONE DISABLE`


## TEST
When the fire panel is put into test mode by a technician, fire alarms will appear as fire test alarms.

 * `FIRE_TEST`
 * `LED TEST`
 * `FIRE ROUTING TEST`

## MAINTENANCE
Some fire systems are configured with a service request that is triggered on a specific date and time, when the Service date is exceeded. 

 * `SERVICE_REQD`

## DIRTY
All detectors in the statusCategory dirty are polluted, and might need attention to prevent malfunction or unwanted/false fire alarms. This statusCategory can be used for predictive maintenance. XP95 detectors are dirty when they have an high analoge value, Discovery and Soteria detectors are dirty when they have reached the max. drift compensation, this means the detector has a few points left before creating an alarm. 

 * `DEVICE DIRTY`
 * `SLIGHTLY DIRTY`

## UNKNOWN
In the unlikely event that an unknown status appears, it will be flagged as unknown.
 
 * `UNKNOWN`

## NORMAL
The statuses below are all positioned in the statusCategory normal. When everything is working, the statusCategory will be normal. 
           
 * `NORMAL`
 * `RECORD`
 * `RESET`
 * `KEYLOCK OPERATED`
 * `CONTROL`
 * `CALIBRATING`
 * `STANDBY`
 * `DEVICE ENABLE`
 * `GROUP ENABLE`
 * `OUTPUTS ENABLE`
 * `ZONE ENABLE`
 * `DELAY MODE OFF`
 * `INITIALISING`
