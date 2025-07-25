# Package List
### URI: /get-server-spec [GET]
### Response:
{
    "data": {
        "hostname": "bima.local",
        "total_disk": 20.17,
        "total_ram": 7.77,
        "used_disk": 0.91
    }
}

### URI: /bastille-pkg-list [POST]
### Request body (json)
{
    "jail": "[your jail name]",
    "package": "[package to search]"
}

### Response:
[
    {
        "name": "rust-1.87.0",
        "description": "Language with a focus on memory safety and concurrency"
    }
]

# List all jail
### URI: /bastille-list-all [GET]
### Response:
[
    {
        "jid": "-",
        "boot": "on",
        "prio": "99",
        "state": "Down",
        "ip_address": "10.2.1.1",
        "published_ports": "-",
        "hostname": "tesjail",
        "release": "14.3-RELEASE",
        "path": "/usr/local/bastille/jails/tesjail/root"
    }
]

# List all bootstrap
### URI: /bootstrap-list [GET]
### Response:
[
    "14.3-RELEASE",
    "14.2-RELEASE",
    "13.5-RELEASE",
    "13.4-RELEASE"
]

# Ping
### URI: / or /ping [GET]
### Response:
{
    "message": "pong"
}

# Create jail
### URI: /create-jail [POST]
### Request:
{
    "jail_name": "demo",
    "ip_address": "10.2.1.2",
    "release": "14.3-RELEASE"
}

### Response:
{
    "output": "Valid: (10.2.1.2).\nCreating a thinjail...\ndemo: created\n"
}

# Stop jail
### URI: /stop-jail [POST]
### Request:
{
    "jail_name": "demo"
}

### Response:
{
    "output": "[demo]:\nrdr-anchor not found in pf.conf\ndemo: removed\n"
}

# Destroy jail
### URI: /destroy-jail [POST]
### Request:
{
    "jail_name": "demo"
}

### Response:
{
    "output": "Deleting Jail: demo.\nNote: jail console logs archived.\n/var/log/bastille/demo_console.log-2025-07-25\n"
}

# Clone jail
### URI: /clone-jail [POST]
### Request:
{
    "jail_template": "demo",
    "jail_target": "demo1",
    "ip_address": "10.2.1.2"
}

### Response:
in progress