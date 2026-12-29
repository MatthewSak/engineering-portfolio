# OpenWrt connectivity recovery

[Portfolio](README.md) · [Public case study](https://matthewsakhno.com/automating-captive-portal-reauthentication-student-residence-networks/)

| | |
|---|---|
| **Project** | Personal network reliability |
| **Platform** | OpenWrt |
| **My role** | Design, implementation, and validation |
| **Evidence** | Tested recovery after a disconnected internet session and after reconnecting to Wi-Fi |

My residence Wi-Fi could remain associated after my authorized internet session expired. My devices could communicate with the router, while internet access and remote access to my own devices stopped. I built a recovery check around what those devices needed to do.

## How I checked recovery

I handled two cases independently. A reconnect or reboot produces an interface event. An expired session can happen while the interface stays up, so I also checked on a schedule. Both checks used the same definition of working internet access.

An early test got a success response from the portal while the internet still failed. I changed the success criterion to an independent outbound request and logged the result. The important measurement was the first healthy request after recovery. [Read the full test write-up](https://matthewsakhno.com/automating-captive-portal-reauthentication-student-residence-networks/)
