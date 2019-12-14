|HTTPS Endpoint|Authentication|
|-|-|
|https://api.scoutalarm.com/|JWT|

# Authentication

## Request

```
POST /auth

{
  "email": "…",
  "password": "…",
}
```

## Response

```json
{
  "jwt": "…"
}
```

The JWT contains the following payload:

```json
{
  "id": "…",
  "fname": "…",
  "email": "…",
  "token": "…",
  "iat": 1576162454,
  "exp": 1578754454
}
```

# Pusher Authentication

## Request

The `$locationId` is the `id` from the *Get Locations* response.

I'm still unsure what the `$socketId` is supposed to be exactly, but it seems to always match the following regular expression: `^([0-9]{6})\.([0-9]{6})$`

```
POST /auth/pusher

Authorization: $jwt
Content-Type: application/x-www-form-urlencoded

channel_name=private-$locationId&socket_id=$socketId
```

## Response

The `auth` value is used to authenticate with [Pusher](https://pusherapp.com/), their web sockets client.

```json
{
    "auth": "…"
}
```

# Get Locations

The `$memberId` is the `id` from the JWT payload.

## Request

```
GET /members/$memberId/locations

Authorization: $jwt
```

## Response

```json
[{
    "aliases": {},
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "dealer_id": "scout",
    "name": "Home",
    "state": {
        "install": false,
        "visible": true
    },
    "amazon_user_id": "…",
    "connected_accounts": {…},
    "hub_id": "250037000651363037353631",
    "id": "548cb555314920eb3400000e",
    "pro_monitoring": {…},
    "subscription_id": "…",
    "structure_type": "S",
    "created": "2014-12-13T21:53:25.000Z",
    "plan": "…",
    "device_ids": ["000b57fffe8e576f", "000b57fffe8e57a2", "000b57fffe8e5ba0", "0022a300001e465a", "0022a300001f08c7", "0a700800641004509846a000a0000100", "0a70080064100450cc99a000a0000100", "0a70080064100450ec26a000a0000100", "0a7008006410045110a6a000a0000100", "0a700800641004524c85a000a0000100", "0a700800641004525ccaa000a0000100"],
    "rfid_ids": ["3545033c-b501-4610-9363-c0289e4274cb", "8bb8e6a4-638a-443f-8827-f6dbaae47f7f"],
    "address": {…},
    "subscription_required": false,
    "member_ids": ["54bf9528af12458ae8001395", "54bf9529af12458ae80013a5"],
    "updated": "2019-12-12T14:31:03.651Z",
    "monitoring_account_number": "…",
    "timezone": "America/Los_Angeles",
    "admin_ids": ["54bf9528af12458ae8001395", "54bf9529af12458ae80013a5"],
    "environmental": {
        "alarmed": []
    },
    "member_state": "admin",
    "camera_subscription_id": "…"
}]
```

# Get Devices

## Request

The `$locationId` is the `id` from the *Get Locations* response.

```
GET /locations/$locationId/devices

Authorization: $jwt
```

## Response

```json
[{
    "reported": {
        "timedout": false,
        "temperature": {
            "degrees": 16.6,
            "at": "2019-12-12T14:27:18.231Z"
        },
        "humidity": {
            "percent": 58,
            "at": "2019-12-12T14:17:32.276Z"
        },
        "model": "Door Panel 2",
        "trigger": {
            "tamper": false,
            "at": "2019-12-12T06:09:00.943Z",
            "state": "close"
        },
        "battery": {
            "at": "2019-12-12T00:37:14.812Z"
        },
        "zigbee": {
            "fingerprint": {
                "device_id": "0402",
                "profile_id": "0104",
                "out_clusters": "0003,0019",
                "model": "Door Panel 2",
                "join_name": "Scout Door Panel",
                "in_clusters": "0000,0001,0003,0402,0405,0500,0502,FC00,FC01,FC02,FC03",
                "manufacturer": "Scout"
            },
            "capabilities": "06"
        },
        "fw_version": 14,
        "manufacturer": "Scout"
    },
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "created": "2019-09-11T14:37:58Z",
    "name": "Front Door",
    "updated": "2019-09-11T14:39:30.099Z",
    "desired": {
        "chirp": {
            "enabled": false
        },
        "chirps": {
            "hub": false
        }
    },
    "pro_monitoring_label": "007",
    "heartbeat": 1576160838231,
    "location_id": "548cb555314920eb3400000e",
    "hub_id": "250037000651363037353631",
    "id": "0022a300001e465a",
    "type": "door_panel"
}, {
    "reported": {
        "timedout": false,
        "temperature": {
            "degrees": 19,
            "at": "2019-12-12T14:26:18.695Z"
        },
        "humidity": {
            "percent": 52,
            "at": "2019-12-12T13:47:15.569Z"
        },
        "model": "Door Panel 2",
        "trigger": {
            "tamper": false,
            "at": "2019-12-12T13:46:50.813Z",
            "state": "close"
        },
        "battery": {
            "at": "2019-12-12T08:54:26.871Z"
        },
        "zigbee": {
            "fingerprint": {
                "device_id": "0402",
                "profile_id": "0104",
                "out_clusters": "0003,0019",
                "model": "Door Panel 2",
                "join_name": "Scout Door Panel",
                "in_clusters": "0000,0001,0003,0402,0405,0500,0502,FC00,FC01,FC02,FC03",
                "manufacturer": "Scout"
            },
            "capabilities": "13"
        },
        "fw_version": 14,
        "manufacturer": "Scout"
    },
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "created": "2019-09-11T14:52:47Z",
    "name": "Garage Door",
    "updated": "2019-09-11T14:53:25.684Z",
    "desired": {
        "chirp": {
            "enabled": false
        },
        "chirps": {
            "hub": false
        }
    },
    "pro_monitoring_label": "008",
    "heartbeat": 1576160778695,
    "location_id": "548cb555314920eb3400000e",
    "hub_id": "250037000651363037353631",
    "id": "0022a300001f08c7",
    "type": "door_panel"
}, {
    "reported": {
        "timedout": false,
        "temperature": {
            "degrees": 14,
            "at": "2019-12-12T13:57:51.047Z"
        },
        "model": "SZ-DWS08N",
        "trigger": {
            "tamper": false,
            "at": "2019-12-12T14:31:02.479Z",
            "state": "close"
        },
        "battery": {
            "at": "2019-12-12T00:21:29.573Z"
        },
        "zigbee": {
            "fingerprint": {
                "device_id": "0402",
                "profile_id": "0104",
                "out_clusters": "0019",
                "model": "SZ-DWS08N",
                "join_name": "Access Sensor",
                "in_clusters": "0000,0001,0003,0020,0402,0500,0B05",
                "manufacturer": "Sercomm Corp."
            },
            "rssi": -72,
            "capabilities": "4A"
        },
        "fw_version": 21,
        "manufacturer": "Sercomm Corp."
    },
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "created": "2019-09-11T15:08:27Z",
    "name": "Back Door",
    "updated": "2019-09-11T15:11:50.267Z",
    "desired": {},
    "pro_monitoring_label": "009",
    "heartbeat": 1576161062481,
    "location_id": "548cb555314920eb3400000e",
    "hub_id": "250037000651363037353631",
    "id": "000b57fffe8e576f",
    "type": "access_sensor"
}, {
    "reported": {
        "timedout": true,
        "temperature": {
            "degrees": 13,
            "at": "2019-11-27T16:25:23.117Z"
        },
        "model": "SZ-DWS08N",
        "trigger": {
            "tamper": false,
            "at": "2019-11-27T16:25:19.775Z",
            "state": "close"
        },
        "battery": {
            "low": "2019-10-27T21:20:20.076Z",
            "at": "2019-11-27T16:25:17.924Z"
        },
        "zigbee": {
            "fingerprint": {
                "device_id": "0402",
                "profile_id": "0104",
                "out_clusters": "0019",
                "model": "SZ-DWS08N",
                "join_name": "Access Sensor",
                "in_clusters": "0000,0001,0003,0020,0402,0500,0B05",
                "manufacturer": "Sercomm Corp."
            },
            "rssi": 0,
            "capabilities": "5F"
        },
        "fw_version": 21,
        "manufacturer": "Sercomm Corp."
    },
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "created": "2019-09-11T17:59:18Z",
    "name": "Balcony",
    "updated": "2019-09-11T17:59:43.982Z",
    "desired": {},
    "pro_monitoring_label": "011",
    "heartbeat": 1574871923116,
    "location_id": "548cb555314920eb3400000e",
    "hub_id": "250037000651363037353631",
    "id": "000b57fffe8e5ba0",
    "type": "access_sensor"
}, {
    "reported": {
        "timedout": false,
        "temperature": {
            "degrees": 17,
            "at": "2019-12-12T14:01:05.622Z"
        },
        "model": "SZ-DWS08N",
        "trigger": {
            "tamper": false,
            "at": "2019-12-12T14:28:32.830Z",
            "state": "close"
        },
        "battery": {
            "at": "2019-12-12T09:40:26.561Z"
        },
        "zigbee": {
            "fingerprint": {
                "device_id": "0402",
                "profile_id": "0104",
                "out_clusters": "0019",
                "model": "SZ-DWS08N",
                "join_name": "Access Sensor",
                "in_clusters": "0000,0001,0003,0020,0402,0500,0B05",
                "manufacturer": "Sercomm Corp."
            },
            "rssi": -71,
            "capabilities": "52"
        },
        "fw_version": 21,
        "manufacturer": "Sercomm Corp."
    },
    "mode_ids": ["54bfb4b8af1245076d006543", "54bfb4b9af1245076d00654a"],
    "created": "2019-09-11T15:21:55Z",
    "name": "Bonus Room",
    "updated": "2019-09-11T15:22:14.106Z",
    "desired": {},
    "pro_monitoring_label": "010",
    "heartbeat": 1576160912832,
    "location_id": "548cb555314920eb3400000e",
    "hub_id": "250037000651363037353631",
    "id": "000b57fffe8e57a2",
    "type": "access_sensor"
}]
```

# Get Modes

## Request

```
GET /locations/$locationId/modes

Authorization: $jwt
```

## Response

```json
[{
    "updated": "2019-09-11T17:59:43.983Z",
    "created": "2015-01-21T14:16:24.224Z",
    "device_ids": ["000b57fffe8e576f", "000b57fffe8e57a2", "000b57fffe8e5ba0", "0022a300001e465a", "0022a300001f08c7"],
    "location_id": "548cb555314920eb3400000e",
    "id": "54bfb4b8af1245076d006543",
    "actions": {…},
    "name": "Home",
    "state": "disarmed"
}, {
    "updated": "2019-09-11T17:59:43.985Z",
    "created": "2015-01-21T14:16:25.482Z",
    "device_ids": ["000b57fffe8e576f", "000b57fffe8e57a2", "000b57fffe8e5ba0", "0022a300001e465a", "0022a300001f08c7"],
    "location_id": "548cb555314920eb3400000e",
    "id": "54bfb4b9af1245076d00654a",
    "actions": {…},
    "name": "Away",
    "state": "disarmed"
}]
```

## Set Mode

### Request

```
POST /modes/$modeId

Authorization: $jwt

{
  "state": "disarm"
}
```

## Response

```json
{
    "updated": "2019-09-11T17:59:43.983Z",
    "created": "2015-01-21T14:16:24.224Z",
    "device_ids": [
        "000b57fffe8e576f",
        "000b57fffe8e57a2",
        "000b57fffe8e5ba0",
        "0022a300001e465a",
        "0022a300001f08c7"
    ],
    "location_id": "548cb555314920eb3400000e",
    "id": "54bfb4b8af1245076d006543",
    "actions": {…},
    "name": "Home",
    "state": "disarmed"
}
```