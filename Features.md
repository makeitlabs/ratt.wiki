# Features

## Required
* Robust, reliable hardware & firmware
  - Tolerant of electrically noisy industrial environment - EMI & RFI
  - Robust error handling, timeouts, etc. in firmware
* Tolerant to network, server, and other infrastructure outages
  - Do not depend on live backend connection for authorizations - cache ACL locally and use it
  - Pain-point from legacy system which had a dependency on Internet connectivity to a Google Apps server
* Fast from cold boot to authorization - 15 seconds or better
  - Not all equipment powered up full-time, e.g. welders
* Configurable time-out scheme based on tool activity (where applicable)
  - Not reasonable to require RFID for every time a tool is powered up
  - Unlocking tool starts a countdown timer of configurable length
  - Whenever tool is in use, countdown timer resets
  - Audible and visual indications when timer is near running out and has run out
* Informative user experience
  - Whenever possible favor giving user useful information at the access control node
  - e.g. LCD with words "Training Required" better than LED indicating "access denied"

## Desired
* Tool attention required
  - Simple mechanism for tool users to report issues with the tool back to Resource Manager
  - May be binary, or may allow user to select from configurable canned status messages indicating why tool needs attention (e.g. "damaged," "low on consumables," etc.)
* Remote lockout feature
  - Combination of backend and access control node features
  - Allow Resource Managers to disable a tool via the backend web interface
  - Allows Resource Managers to "close the loop" on the tool attention required reports
* Tool usage reporting
  - Access control nodes collect and report who has used tools and for how long
  - Backend collects usage data and provide it to Resource Managers via web interface
* Enhanced user experience via backend
  - Many potential opportunities
  - When users denied access to a tool, this is reported to backend and emails/slack messages/etc. could be sent to user informing them of training classes, links to wiki, etc.

## Back Burner
