Each element has a `status` and `statusCategory`. 

The status is the current, specific `status` of the element, e.g. `DEVICE MISSING`. The `statusCategory` groups different statuses into, well, a category, so an element with status `DEVICE MISSING` will have `statusCategory: MALFUCTION`.

**Note** when an element is disabled, it will retain its original `status`, but the `statusCategory` will be `DISABLEMENT` regardless. 

Following is a list of `statusCategory` and the `status`es that are mapped to that category. This is a prioritized list. This means that status categories higher on this list take precedence over lower items. If an installation has an element with `statusCategory: DIRTY` and another with `statusCategory: FIRE`, the installation status will be `FIRE`. 

## FIRE

 * `FIRE_ALARM`
 * `FIRE_EVACUATE`
 * `NETWORK FIRE`
 * `FIRE ROUTING ACK`
 * `FIRE PROTECTION ACK`

## ALARM

 * `ALARM 1`
 * `ALARM 2`
 * `ALARM 3`
 * `FSD DOOR OPEN`
 * `SECURITY_ALERT`

## VERIFYING
Verifying is a status that can be created when verification is programmed in the fire panels to reduce nuisance. Verifying means a fire alarm with 4 minutes to verify, only the sounders in that area will sound. After 4 minutes, verifying becomes a real fire alarm, and all sounders in the system will sound. A verifying status can become a fire alarm earlier by a positive verification of a user, or by a second detector or multi sensor that also detects something. 

 * `VERIFYING`

## PRE_ALARM
A pre alarm is created when the detector value rises but does not clearly indicate fire (i.e. slowly developing fire)

 * `PRE_ALARM`

## MALFUNCTION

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

 * `SUPERVISORY`

## DISABLEMENT

 * `GROUP_DISABLE`
 * `DEVICE DISABLE`
 * `OUTPUTS DISABLE`
 * `ZONE DISABLE`


## TEST

 * `FIRE_TEST`
 * `LED TEST`
 * `FIRE ROUTING TEST`

## MAINTENANCE

 * `SERVICE_REQD`

## DIRTY

 * `DEVICE DIRTY`
 * `SLIGHTLY DIRTY`

## UNKNOWN

 * `UNKNOWN`

## NORMAL
            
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
