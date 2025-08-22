# Tapo Protocol Packets

### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: component_nego
```json
"request": {
    "method": "component_nego",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "error_code": 0,
    "result": {
        "component_list": [
            {
                "id": "device",
                "ver_code": 2
            },
            {
                "id": "firmware",
                "ver_code": 2
            },
            {
                "id": "quick_setup",
                "ver_code": 3
            },
            {
                "id": "time",
                "ver_code": 1
            },
            {
                "id": "wireless",
                "ver_code": 1
            },
            {
                "id": "schedule",
                "ver_code": 2
            },
            {
                "id": "countdown",
                "ver_code": 2
            },
            {
                "id": "antitheft",
                "ver_code": 1
            },
            {
                "id": "account",
                "ver_code": 1
            },
            {
                "id": "synchronize",
                "ver_code": 1
            },
            {
                "id": "sunrise_sunset",
                "ver_code": 1
            },
            {
                "id": "led",
                "ver_code": 1
            },
            {
                "id": "cloud_connect",
                "ver_code": 1
            },
            {
                "id": "iot_cloud",
                "ver_code": 1
            },
            {
                "id": "device_local_time",
                "ver_code": 1
            },
            {
                "id": "default_states",
                "ver_code": 1
            },
            {
                "id": "auto_off",
                "ver_code": 2
            },
            {
                "id": "localSmart",
                "ver_code": 1
            },
            {
                "id": "energy_monitoring",
                "ver_code": 2
            },
            {
                "id": "power_protection",
                "ver_code": 1
            },
            {
                "id": "charging_protection",
                "ver_code": 2
            },
            {
                "id": "overheat_protection",
                "ver_code": 1
            },
            {
                "id": "current_protection",
                "ver_code": 1
            }
        ]
    }
}
```
---
### Method: get_device_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "hw_ver": "1.0",
        "type": "SMART.TAPOPLUG",
        "model": "P115",
        "mac": "3C-6A-D2-9A-33-19",
        "hw_id": "C37D248E3837952796AB2C2FBE6489C8",
        "fw_id": "00000000000000000000000000000000",
        "oem_id": "FA9D0489126356B7FD38EA52D994E110",
        "ip": "192.168.1.38",
        "time_diff": -300,
        "ssid": "VG9tYXRvMjQ=",
        "rssi": -48,
        "signal_level": 3,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "method": "get_auto_off_config",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {},
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -41,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_energy_usage"
}
"response": {
    "result": {
        "today_runtime": 0,
        "month_runtime": 840,
        "today_energy": 0,
        "month_energy": 132,
        "local_time": "2025-08-20 16:36:58",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {},
    "error_code": 0
}
```
---
### Method: set_device_info
```json
"request": {
    "method": "set_device_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "device_on": true
    }
}
"response": {
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "method": "get_auto_off_config",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -41,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": true,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: set_device_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "device_on": false
    },
    "method": "set_device_info"
}
"response": {
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -48,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_protection_power
```json
"request": {
    "method": "get_protection_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "protection_power": 0,
        "enabled": false
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": null
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 0,
        "month_runtime": 840,
        "today_energy": 0,
        "month_energy": 132,
        "local_time": "2025-08-20 16:37:05",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "params": {
        "start_timestamp": 1704085200,
        "end_timestamp": 1735621200,
        "interval": 43200
    },
    "method": "get_energy_data",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:37:05",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1704085200,
        "end_timestamp": 1735621200,
        "interval": 43200
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755147600,
        "end_timestamp": 1755722218,
        "interval": 60
    },
    "method": "get_energy_data"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:37:06",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            3,
            7,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            6,
            8,
            10,
            9,
            9,
            9,
            9,
            4,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            2,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            5,
            9,
            9,
            9,
            9,
            9,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755147600,
        "end_timestamp": 1755722218,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "params": {
        "start_timestamp": 1755636000,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_power_data"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755636000,
        "end_timestamp": 1755679200,
        "interval": 5
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755679200,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "method": "get_power_data"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755679200,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "params": {
        "start_timestamp": 1748754000,
        "end_timestamp": 1755722218,
        "interval": 1440
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_energy_data"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:37:07",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            2,
            2,
            0,
            10,
            64,
            0,
            2,
            52,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1748754000,
        "end_timestamp": 1755722218,
        "interval": 1440
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "params": {
        "start_timestamp": 1755118800,
        "end_timestamp": 1755723600,
        "interval": 60
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_power_data"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            9,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            -1,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            9,
            9,
            9,
            8,
            8,
            9,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            8,
            9,
            8,
            9,
            8,
            8,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755118800,
        "end_timestamp": 1755637200,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "params": {
        "start_timestamp": 1735711200,
        "end_timestamp": 1755722218,
        "interval": 43200
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_energy_data"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:37:07",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            132,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1735711200,
        "end_timestamp": 1755722218,
        "interval": 43200
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "method": "get_power_data",
    "params": {
        "start_timestamp": 1755637200,
        "end_timestamp": 1755723600,
        "interval": 60
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755637200,
        "end_timestamp": 1755723600,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -41,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {},
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "method": "get_auto_off_config",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 0,
        "month_runtime": 840,
        "today_energy": 0,
        "month_energy": 132,
        "local_time": "2025-08-20 16:37:22",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "method": "get_latest_fw",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_countdown_rules
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_countdown_rules"
}
"response": {
    "result": {
        "enable": false,
        "countdown_rule_max_count": 1,
        "rule_list": [
            {
                "enable": false,
                "id": "C1",
                "delay": 10,
                "remain": 0,
                "desired_states": {
                    "on": true
                }
            }
        ]
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -48,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_electricity_price_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_electricity_price_config"
}
"response": {
    "result": {
        "type": "constant",
        "constant_price": 0,
        "time_of_use_config": {
            "summer": {
                "period": [
                    0,
                    0,
                    0,
                    0
                ],
                "weekday_config": [
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1
                ],
                "weekend_config": [
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1
                ],
                "offpeak": 0,
                "midpeak": 0,
                "onpeak": 0
            },
            "winter": {
                "period": [
                    0,
                    0,
                    0,
                    0
                ],
                "weekday_config": [
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1
                ],
                "weekend_config": [
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1,
                    1
                ],
                "offpeak": 0,
                "midpeak": 0,
                "onpeak": 0
            }
        }
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {},
    "error_code": 0
}
```
---
### Method: add_countdown_rule
```json
"request": {
    "params": {
        "enable": true,
        "delay": 60,
        "desired_states": {
            "type": 0,
            "motor_status": 1,
            "on": true
        }
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "add_countdown_rule"
}
"response": {
    "result": {
        "id": "C1"
    },
    "error_code": 0
}
```
---
### Method: get_countdown_rules
```json
"request": {
    "method": "get_countdown_rules",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": true,
        "countdown_rule_max_count": 1,
        "rule_list": [
            {
                "enable": true,
                "id": "C1",
                "delay": 60,
                "remain": 60,
                "desired_states": {
                    "on": true
                }
            }
        ]
    },
    "error_code": 0
}
```
---
### Method: edit_countdown_rule
```json
"request": {
    "params": {
        "id": "C1",
        "enable": false,
        "delay": 60,
        "desired_states": {
            "type": 0,
            "motor_status": 1,
            "on": true
        }
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "edit_countdown_rule"
}
"response": {
    "error_code": 0
}
```
---
### Method: add_countdown_rule
```json
"request": {
    "params": {
        "enable": true,
        "delay": 60,
        "desired_states": {
            "type": 0,
            "motor_status": 1,
            "on": true
        }
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "add_countdown_rule"
}
"response": {
    "result": {
        "id": "C1"
    },
    "error_code": 0
}
```
---
### Method: get_countdown_rules
```json
"request": {
    "method": "get_countdown_rules",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": true,
        "countdown_rule_max_count": 1,
        "rule_list": [
            {
                "enable": true,
                "id": "C1",
                "delay": 60,
                "remain": 59,
                "desired_states": {
                    "on": true
                }
            }
        ]
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -47,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_next_event"
}
"response": {
    "result": {
        "s_time": 1755722323,
        "e_time": 0,
        "id": "C1",
        "type": 2,
        "desired_states": {
            "on": true
        }
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_energy_usage"
}
"response": {
    "result": {
        "today_runtime": 0,
        "month_runtime": 840,
        "today_energy": 0,
        "month_energy": 132,
        "local_time": "2025-08-20 16:37:55",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_next_event"
}
"response": {
    "result": {
        "s_time": 1755722323,
        "e_time": 0,
        "id": "C1",
        "type": 2,
        "desired_states": {
            "on": true
        }
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -46,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_schedule_rules
```json
"request": {
    "method": "get_schedule_rules",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_index": 0
    }
}
"response": {
    "result": {
        "enable": false,
        "schedule_rule_max_count": 32,
        "start_index": 0,
        "sum": 0,
        "rule_list": []
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755722323,
        "e_time": 0,
        "id": "C1",
        "type": 2,
        "desired_states": {
            "on": true
        }
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -42,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 2,
        "rssi": -50,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755722323,
        "e_time": 0,
        "id": "C1",
        "type": 2,
        "desired_states": {
            "on": true
        }
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {},
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_device_running_info"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 2,
        "rssi": -50,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": true,
        "on_time": 1,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: add_schedule_rule
```json
"request": {
    "method": "add_schedule_rule",
    "params": {
        "enable": true,
        "s_type": "sunset",
        "e_type": "normal",
        "week_day": 127,
        "e_min": 0,
        "mode": "repeat",
        "time_offset": -1,
        "desired_states": {
            "motor_status": 1,
            "on": true
        },
        "s_min": 1000
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "id": "S1",
        "s_min": 1000
    },
    "error_code": 0
}
```
---
### Method: get_schedule_rules
```json
"request": {
    "method": "get_schedule_rules",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_index": 0
    }
}
"response": {
    "result": {
        "enable": true,
        "schedule_rule_max_count": 32,
        "start_index": 0,
        "sum": 1,
        "rule_list": [
            {
                "enable": true,
                "id": "S1",
                "s_type": "sunset",
                "s_min": 1192,
                "e_type": "normal",
                "e_min": 0,
                "e_action": "none",
                "week_day": 127,
                "mode": "repeat",
                "year": 2025,
                "month": 8,
                "day": 20,
                "time_offset": -1,
                "desired_states": {
                    "on": true
                }
            }
        ]
    },
    "error_code": 0
}
```
---
### Method: add_schedule_rule
```json
"request": {
    "method": "add_schedule_rule",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "enable": true,
        "s_type": "sunset",
        "e_type": "normal",
        "week_day": 127,
        "e_min": 0,
        "mode": "repeat",
        "time_offset": -120,
        "desired_states": {
            "motor_status": 1,
            "on": false
        },
        "s_min": 1000
    }
}
"response": {
    "result": {
        "id": "S2",
        "s_min": 1000
    },
    "error_code": 0
}
```
---
### Method: get_schedule_rules
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_schedule_rules",
    "params": {
        "start_index": 0
    }
}
"response": {
    "result": {
        "enable": true,
        "schedule_rule_max_count": 32,
        "start_index": 0,
        "sum": 2,
        "rule_list": [
            {
                "enable": true,
                "id": "S1",
                "s_type": "sunset",
                "s_min": 1192,
                "e_type": "normal",
                "e_min": 0,
                "e_action": "none",
                "week_day": 127,
                "mode": "repeat",
                "year": 2025,
                "month": 8,
                "day": 20,
                "time_offset": -1,
                "desired_states": {
                    "on": true
                }
            },
            {
                "enable": true,
                "id": "S2",
                "s_type": "sunset",
                "s_min": 1073,
                "e_type": "normal",
                "e_min": 0,
                "e_action": "none",
                "week_day": 127,
                "mode": "repeat",
                "year": 2025,
                "month": 8,
                "day": 20,
                "time_offset": -120,
                "desired_states": {
                    "on": false
                }
            }
        ]
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 1,
        "month_runtime": 841,
        "today_energy": 0,
        "month_energy": 132,
        "local_time": "2025-08-20 16:39:15",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 8842
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -42,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": true,
        "on_time": 31,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: get_antitheft_rules
```json
"request": {
    "method": "get_antitheft_rules",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "antitheft_rule_max_count": 1,
        "rule_list": []
    },
    "error_code": 0
}
```
---
### Method: add_antitheft_rule
```json
"request": {
    "method": "add_antitheft_rule",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "enable": true,
        "frequency": 5,
        "start_min": 1170,
        "week_day": 127,
        "mode": "repeat",
        "start_time_offset": 0,
        "end_min": 360,
        "end_time_type": "normal",
        "end_time_offset": 0,
        "start_time_type": "normal"
    }
}
"response": {
    "result": {
        "id": "A1"
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "method": "get_auto_off_config",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 1,
        "month_runtime": 841,
        "today_energy": 1,
        "month_energy": 133,
        "local_time": "2025-08-20 16:39:54",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 9509
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 3,
        "rssi": -43,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": true,
        "on_time": 69,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "method": "get_latest_fw",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_protection_power
```json
"request": {
    "method": "get_protection_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "protection_power": 0,
        "enabled": false
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 1,
        "month_runtime": 841,
        "today_energy": 1,
        "month_energy": 133,
        "local_time": "2025-08-20 16:39:57",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 9509
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "params": {
        "start_timestamp": 1755636000,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_power_data"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755636000,
        "end_timestamp": 1755679200,
        "interval": 5
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 9
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1704085200,
        "end_timestamp": 1735621200,
        "interval": 43200
    },
    "method": "get_energy_data"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:39:58",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1704085200,
        "end_timestamp": 1735621200,
        "interval": 43200
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755147600,
        "end_timestamp": 1755722394,
        "interval": 60
    },
    "method": "get_energy_data"
}
"response": null
```
---
### Method: get_next_event
```json
"request": {
    "method": "get_next_event",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "params": {
        "start_timestamp": 1755679200,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_power_data"
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755679200,
        "end_timestamp": 1755722400,
        "interval": 5
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "method": "get_power_data",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755118800,
        "end_timestamp": 1755723600,
        "interval": 60
    }
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            9,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            -1,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            9,
            9,
            9,
            8,
            8,
            9,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            8,
            9,
            8,
            9,
            8,
            8,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755118800,
        "end_timestamp": 1755637200,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_power_data
```json
"request": {
    "method": "get_power_data",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755637200,
        "end_timestamp": 1755723600,
        "interval": 60
    }
}
"response": {
    "result": {
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755637200,
        "end_timestamp": 1755723600,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1755147600,
        "end_timestamp": 1755722394,
        "interval": 60
    },
    "method": "get_energy_data"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:39:58",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            3,
            7,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            6,
            8,
            10,
            9,
            9,
            9,
            9,
            4,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            2,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            5,
            9,
            9,
            9,
            9,
            9,
            1,
            1,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            1,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1755147600,
        "end_timestamp": 1755722394,
        "interval": 60
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "params": {
        "start_timestamp": 1748754000,
        "end_timestamp": 1755722394,
        "interval": 1440
    },
    "method": "get_energy_data",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:39:58",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            2,
            2,
            0,
            10,
            64,
            0,
            2,
            52,
            0,
            1,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1748754000,
        "end_timestamp": 1755722394,
        "interval": 1440
    },
    "error_code": 0
}
```
---
### Method: get_energy_data
```json
"request": {
    "method": "get_energy_data",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "start_timestamp": 1735711200,
        "end_timestamp": 1755722394,
        "interval": 43200
    }
}
"response": {
    "result": {
        "local_time": "2025-08-20 16:39:58",
        "data": [
            0,
            0,
            0,
            0,
            0,
            0,
            0,
            133,
            0,
            0,
            0,
            0
        ],
        "start_timestamp": 1735711200,
        "end_timestamp": 1755722394,
        "interval": 43200
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_next_event"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "method": "get_auto_off_config",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_energy_usage
```json
"request": {
    "method": "get_energy_usage",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "today_runtime": 1,
        "month_runtime": 841,
        "today_energy": 1,
        "month_energy": 133,
        "local_time": "2025-08-20 16:39:59",
        "electricity_charge": [
            0,
            0,
            0
        ],
        "current_power": 9327
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 2,
        "rssi": -51,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": true,
        "on_time": 74,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_latest_fw
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_latest_fw"
}
"response": {
    "result": {
        "type": 0,
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "release_date": "",
        "release_note": "",
        "fw_size": 0,
        "hw_id": "",
        "oem_id": "",
        "need_to_upgrade": false
    },
    "error_code": 0
}
```
---
### Method: get_next_event
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_next_event"
}
"response": {
    "result": {
        "s_time": 1755726780,
        "e_time": 0,
        "id": "S2",
        "type": 1,
        "desired_states": {
            "on": false
        }
    },
    "error_code": 0
}
```
---
### Method: set_device_info
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "params": {
        "device_on": false
    },
    "method": "set_device_info"
}
"response": {
    "error_code": 0
}
```
---
### Method: get_auto_off_config
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_auto_off_config"
}
"response": {
    "result": {
        "enable": false,
        "delay_min": 120
    },
    "error_code": 0
}
```
---
### Method: get_device_running_info
```json
"request": {
    "method": "get_device_running_info",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "device_id": "802208829250B053FB7791A764482BAE2406E868",
        "fw_ver": "1.1.3 Build 240523 Rel.175054",
        "ip": "192.168.1.38",
        "signal_level": 2,
        "rssi": -51,
        "auto_off_status": "off",
        "auto_off_remain_time": 0,
        "longitude": -777775,
        "latitude": 342866,
        "lang": "en_US",
        "avatar": "plug",
        "region": "America/New_York",
        "specs": "US",
        "nickname": "R2FyYWdlIEhlYXRlciBQbHVn",
        "has_set_location_info": true,
        "device_on": false,
        "on_time": 0,
        "default_states": {
            "type": "last_states",
            "state": {}
        },
        "overheat_status": "normal",
        "power_protection_status": "normal",
        "overcurrent_status": "normal",
        "charging_status": "normal"
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3",
    "method": "get_current_power"
}
"response": {
    "result": {
        "current_power": 9
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---
### Method: get_current_power
```json
"request": {
    "method": "get_current_power",
    "terminalUUID": "483736C3-D56D-4CA5-8259-A198907A67E3"
}
"response": {
    "result": {
        "current_power": 0
    },
    "error_code": 0
}
```
---

