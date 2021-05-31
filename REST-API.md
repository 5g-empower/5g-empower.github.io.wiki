# REST API

The REST API consists of a set of RESTful resources and their attributes.
The base URL for the REST API is the following:

    http{s}://{username}:{password}@{hostname}:{port}/api/v1/{resource}

Of course, you need to replace hostname and port with the hostname/port
combination for your controller.

The current (and only) version of the API is v1.

The REST API uses HTTP basic authentication control access to RESTful resource.

Notice that there are two kinds of accounts:

 * user accounts, which have complete CRUD access only to all the URLs that
 begins with /api/v1/projects/{project_id}.

 * root account, which has complete CRUD access to all URLs. All the URLs that
 DO NOT start with /api/v1/projects/{project_id} require a root account to
 be accessed. The only exception is the URL /api/v1/accounts/{user_id} which
 is fully accessible to all users.
 
## <a name='handlers'></a>Handlers

 * [AccountsHandler](#AccountsHandler)
 * [AppCallbacksHandler](#AppCallbacksHandler)
 * [AppsHandler](#AppsHandler)
 * [AuthLoginHandler](#AuthLoginHandler)
 * [AuthLogoutHandler](#AuthLogoutHandler)
 * [AuthSwitchProjectHandler](#AuthSwitchProjectHandler)
 * [CatalogHandler](#CatalogHandler)
 * [CatalogHandler](#CatalogHandler)
 * [EnvHandler](#EnvHandler)
 * [IndexHandler](#IndexHandler)
 * [LVAPHandler](#LVAPHandler)
 * [ManagersHandler](#ManagersHandler)
 * [ProjectsHandler](#ProjectsHandler)
 * [ProjectsLTESlicesHandler](#ProjectsLTESlicesHandler)
 * [ProjectsLVAPsHandler](#ProjectsLVAPsHandler)
 * [ProjectsUsersHandler](#ProjectsUsersHandler)
 * [ProjectsWiFiACLHandler](#ProjectsWiFiACLHandler)
 * [ProjectsWiFiSlicesHandler](#ProjectsWiFiSlicesHandler)
 * [UserHandler](#UserHandler)
 * [VBSHandler](#VBSHandler)
 * [WTPHandler](#WTPHandler)
 * [WorkerCallbacksHandler](#WorkerCallbacksHandler)
 * [WorkersHandler](#WorkersHandler)


# <a name='AccountsHandler'></a>AccountsHandler ([Top](#handlers))

All the accounts defined in the controller.

### URLs

    /api/v1/accounts/?
    /api/v1/accounts/([a-zA-Z0-9:.]*)/?


### GET

List the accounts.

Args:

    [0]: the username

Example URLs:

    GET /api/v1/accounts

    [
        {
            "email": "admin@empower.it",
            "name": "admin",
            "username": "root"
        },
        {
            "email": "foo@empower.it",
            "name": "Foo",
            "username": "foo"
        },
        {
            "email": "bar@empower.it",
            "name": "Bar",
            "username": "bar"
        }
    ]

    GET /api/v1/accounts/root

    {
        "email": "admin@empower.it",
        "name": "admin",
        "username": "root"
    }


### PUT

Update an account.

Args:

    [0]: the username

Request:

    version: protocol version (1.0)
    name: name (mandatory)
    email: email (mandatory)
    password: password (optional)
    new_password: new_password (optional)
    new_password_confirm: new_password_confirm (optional)

Example URLs:

    PUT /api/v1/accounts/test

    {
      "version" : 1.0,
      "name" : "foo",
      "email" : "foo@empowr.io",
      "new_password" : "new",
      "new_password_confirm" : "new",
    }

    PUT /api/v1/accounts/test

    {
      "version" : 1.0,
      "name" : "foo",
      "email" : "foo@empowr.io",
    }


### POST

Create a new account.

Request:

    version: protocol version (1.0)
    username: username (mandatory)
    password: password (mandatory)
    name: name (mandatory)
    email: email (mandatory)

Example URLs:

    POST /api/v1/accounts

    {
      "version" : 1.0,
      "username" : "foo",
      "password" : "foo",
      "name" : "foo",
      "email" : "foo@empower.io"
    }


### DELETE

Delete an account.

Args:

    [0]: the username

Example URLs:

    DELETE /api/v1/accounts/foo


# <a name='AppCallbacksHandler'></a>AppCallbacksHandler ([Top](#handlers))

Apps handler.

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/callbacks/?
    /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/callbacks/([a-z]*)/?


### GET

List the callback.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (optional)
    [2]: the callback (optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0/callbacks
    {
        default: {
            type: "url",
            name: "default",
            callback: "http://www.domain.io/resource"
        }
    }

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0/callbacks/default

    {
        type: "url",
        name: "default",
        callback: "http://www.domain.io/resource"
    }


### POST

Add a callback.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (mandatory)

Request:

    version: protocol version (1.0)
    name: the name of the callback (mandatory)
    callback: the callback URL (mandatory)

Example URLs:

    POST /api/v1/workers
    {
        "version": "1.0",
        "name": "default",
        "callback_type": "rest"
        "callback": "http://www.domain.io/resource"
    }


### DELETE

Stop a worker.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (mandatory)
    [2]: the callback (mandatory)

Example URLs:

    DELETE /api/v1/workers/08e14f40-6ebf-47a0-8baa-11d7f44cc228/default


# <a name='AppsHandler'></a>AppsHandler ([Top](#handlers))

Applications handler.

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/apps/?
    /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/?


### GET

List the apps.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps

    [
        {
            "counters": {},
            "name":
                "empower.apps.wifimobilitymanager.wifimobilitymanager",
            "params": {
                "every": 2000,
                "project_id": "52313ecb-9d00-4b7d-b873-b55d3d9ada26",
                "service_id": "7069c865-8849-4840-9d96-e028663a5dcf"
            },
            "stats": {
                "last_run": "2019-08-23 09:45:20.234651"
            }
        }
    ]

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        7069c865-8849-4840-9d96-e028663a5dcf

    {
        "counters": {},
        "name": "empower.apps.wifimobilitymanager.wifimobilitymanager",
        "params": {
            "every": 2000,
            "project_id": "52313ecb-9d00-4b7d-b873-b55d3d9ada26",
            "service_id": "7069c865-8849-4840-9d96-e028663a5dcf"
        },
        "stats": {
            "last_run": "2019-08-23 09:47:04.361268"
        }
    }


### PUT

Update the configuration of an applications.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (mandatory)

Request:

    version: protocol version (1.0)
    params: the list of parmeters to be set

Example URLs:

    PUT /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        7069c865-8849-4840-9d96-e028663a5dcf

    {
        "version": "1.0",
        "params": {
            "every": 5000
        }
    }


### POST

Start a new app.

Args:

    [0]: the project id (mandatory)

Request:

    version: protocol version (1.0)
    params: the list of parmeters to be set

Example URLs:

    POST /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps

    {
        "version": "1.0",
        "name": "empower.apps.wifimobilitymanager.wifimobilitymanager",
        "params": {
            "every": 5000
        }
    }


### DELETE

Stop an app.

Args:

    [0]: the project id (mandatory)
    [1]: the app id (mandatory)

Example URLs:

    DELETE /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        7069c865-8849-4840-9d96-e028663a5dcf


# <a name='AuthLoginHandler'></a>AuthLoginHandler ([Top](#handlers))

Login page handler.

### URLs

    /auth/login


### GET

Render login page.


### POST

Process login credentials.


# <a name='AuthLogoutHandler'></a>AuthLogoutHandler ([Top](#handlers))

Logout page handler.

### URLs

    /auth/logout


### GET

Process logout request.


# <a name='AuthSwitchProjectHandler'></a>AuthSwitchProjectHandler ([Top](#handlers))

Login page handler.

### URLs

    /auth/switch_project


### GET

Set the active project.


# <a name='CatalogHandler'></a>CatalogHandler ([Top](#handlers))

Access the applications catalog.

### URLs

    /api/v1/projects/catalog/?
    /api/v1/projects/catalog/(.*)/?


### GET

List of available applications

Example URLs:

     GET /api/v1/projects/catalog

    {
        empower.apps.wifimobilitymanager.wifimobilitymanager: {
            params: {
                service_id: {
                    desc: "The unique UUID of the application.",
                    mandatory: true,
                    type: "UUID"
                },
                project_id: {
                    desc: "The project on which this app must
                        be executed.",
                    mandatory: true,
                    type: "UUID"
                },
                every: {
                    desc: "The control loop period (in ms).",
                    mandatory: false,
                    default: 2000,
                    type: "int"
                }
            },
            name:
                "empower.apps.wifimobilitymanager.wifimobilitymanager",
            desc: "A simple Wi-Fi mobility manager."
        }
    }


# <a name='CatalogHandler'></a>CatalogHandler ([Top](#handlers))

Access the workers catalog.

### URLs

    /api/v1/catalog/?
    /api/v1/catalog/(.*)/?


### GET

List of available workers.

Example URLs:

     GET /api/v1/catalog

    [
        {
            "name":
                "empower.workers.wifichannelstats.wifichannelstats",
            "params": {
                "every": 2000,
                "project_id": "4cd2bca2-8c28-4e66-9c8a-7cbd1ba4e6f9",
                "service_id": "0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0"
            }
        }
    ]


# <a name='EnvHandler'></a>EnvHandler ([Top](#handlers))

Access the system services.

### URLs

    /api/v1/env/?


### GET

Get environment

Example URLs:

     GET /api/v1/env

    {
        "empower.managers.envmanager.envmanager": {
            "name": "empower.managers.envmanager.envmanager",
            "params": {
                "service_id": "b7d872a2-fee1-442e-b6d9-f33e5ce9fca1",
                "every": -1
            }
        }
    }


# <a name='IndexHandler'></a>IndexHandler ([Top](#handlers))

Index page handler.

### URLs

    /
    /([a-z]*).html


### GET

Render index page.


# <a name='LVAPHandler'></a>LVAPHandler ([Top](#handlers))

Handler for accessing LVAPs.

### URLs

    /api/v1/lvaps/?
    /api/v1/lvaps/([a-zA-Z0-9:]*)/?


### GET

List the LVAPs.

Args:

    [0]: the lvap address (optional)

Example URLs:

    GET /api/v1/lvaps

    [
        {
            "addr": "60:F4:45:D0:3B:FC",
            "assoc_id": 732,
            "association_state": false,
            "authentication_state": false,
            "blocks": [
                ...
            ],
            "bssid": null,
            "encap": "00:00:00:00:00:00",
            "ht_caps": true,
            "ht_caps_info": {
                "DSSS_CCK_Mode_in_40_MHz": false,
                "Forty_MHz_Intolerant": false,
                "HT_Delayed_Block_Ack": false,
                "HT_Greenfield": false,
                "LDPC_Coding_Capability": true,
                "L_SIG_TXOP_Protection_Support": false,
                "Maximum_AMSDU_Length": false,
                "Reserved": false,
                "Rx_STBC": 0,
                "SM_Power_Save": 3,
                "Short_GI_for_20_MHz": true,
                "Short_GI_for_40_MHz": true,
                "Supported_Channel_Width_Set": true,
                "Tx_STBC": false
            },
            "networks": [
                [
                    "52:31:3E:D0:3B:FC",
                    "EmPOWER"
                ]
            ],
            "pending": [],
            "ssid": null,
            "state": "running",
            "wtp": {
                ...
            }
        }
    ]

    GET /api/v1/lvaps/60:F4:45:D0:3B:FC

    {
        "addr": "60:F4:45:D0:3B:FC",
        "assoc_id": 732,
        "association_state": false,
        "authentication_state": false,
        "blocks": [
            ...
        ],
        "bssid": null,
        "encap": "00:00:00:00:00:00",
        "ht_caps": true,
        "ht_caps_info": {
            "DSSS_CCK_Mode_in_40_MHz": false,
            "Forty_MHz_Intolerant": false,
            "HT_Delayed_Block_Ack": false,
            "HT_Greenfield": false,
            "LDPC_Coding_Capability": true,
            "L_SIG_TXOP_Protection_Support": false,
            "Maximum_AMSDU_Length": false,
            "Reserved": false,
            "Rx_STBC": 0,
            "SM_Power_Save": 3,
            "Short_GI_for_20_MHz": true,
            "Short_GI_for_40_MHz": true,
            "Supported_Channel_Width_Set": true,
            "Tx_STBC": false
        },
        "networks": [
            [
                "52:31:3E:D0:3B:FC",
                "EmPOWER"
            ]
        ],
        "pending": [],
        "ssid": null,
        "state": "running",
        "wtp": {
            ...
        }
    }


### PUT

Modify the LVAP

Args:

    [0]: the lvap address (mandatory)

Example URLs:

    PUT /api/v1/lvaps/60:F4:45:D0:3B:FC

    {
        "version": "1.0",
        "wtp": "04:F0:21:09:F9:AA"
    }


# <a name='ManagersHandler'></a>ManagersHandler ([Top](#handlers))

Handle managers.

### URLs

    /api/v1/managers/?
    /api/v1/managers/([a-zA-Z0-9-]*)/?


### GET

Get the active managers
Args:
    [0]: the manager name


# <a name='ProjectsHandler'></a>ProjectsHandler ([Top](#handlers))

Projects handler

### URLs

    /api/v1/projects/?
    /api/v1/projects/([a-zA-Z0-9-]*)/?


### GET

Lists all the projects.

Args:

    [0], the project id (optional)

Example URLs:

    GET /api/v1/projects

    [
        {
            "bootstrap": {
            },
            "desc": "5G-EmPOWER Wi-Fi Network",
            "lte_props": null,
            "lte_slices": {
                "0": {
                    "devices": {},
                    "properties": {
                        "rbgs": 2,
                        "ue_scheduler": 0
                    },
                    "slice_id": 0
                }
            },
            "owner": "foo",
            "project_id": "52313ecb-9d00-4b7d-b873-b55d3d9ada26",
            "wifi_props": {
                "allowed": {
                    "04:46:65:49:e0:1f": {
                        "addr": "04:46:65:49:e0:1f",
                        "desc": "Some laptop"
                    },
                    "04:46:65:49:e0:11": {
                        "addr": "04:46:65:49:e0:1f",
                        "desc": "Some other laptop"
                    },
                    "04:46:65:49:e0:12": {
                        "addr": "04:46:65:49:e0:1f",
                        "desc": "Yet another laptop"
                    }
                },
                "bssid_type": "unique",
                "ssid": "EmPOWER"
            },
            "wifi_slices": {
                "0": {
                    "devices": {
                        "00:0D:B9:30:3E:18": {
                            "amsdu_aggregation": false,
                            "quantum": 10000,
                            "sta_scheduler": 1
                        }
                    },
                    "properties": {
                        "amsdu_aggregation": false,
                        "quantum": 10000,
                        "sta_scheduler": 1
                    },
                    "slice_id": 0
                },
                "80": {
                    "devices": {
                        "00:0D:B9:30:3E:18": {
                            "amsdu_aggregation": false,
                            "quantum": 10000,
                            "sta_scheduler": 1
                        }
                    },
                    "properties": {
                        "amsdu_aggregation": false,
                        "quantum": 10000,
                        "sta_scheduler": 1
                    },
                    "slice_id": 80
                }
            }
        }
    ]

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26

    {
        "bootstrap": {
        },
        "desc": "5G-EmPOWER Wi-Fi Network",
        "lte_props": null,
        "lte_slices": {
            "0": {
                "devices": {},
                "properties": {
                    "rbgs": 2,
                    "ue_scheduler": 0
                },
                "slice_id": 0
            }
        },
        "owner": "foo",
        "project_id": "52313ecb-9d00-4b7d-b873-b55d3d9ada26",
        "wifi_props": {
            "allowed": {
                "04:46:65:49:e0:1f": {
                    "addr": "04:46:65:49:e0:1f",
                    "desc": "Some laptop"
                },
                "04:46:65:49:e0:11": {
                    "addr": "04:46:65:49:e0:1f",
                    "desc": "Some other laptop"
                },
                "04:46:65:49:e0:12": {
                    "addr": "04:46:65:49:e0:1f",
                    "desc": "Yet another laptop"
                }
            },
            "bssid_type": "unique",
            "ssid": "EmPOWER"
        },
        "wifi_slices": {
            "0": {
                "devices": {
                    "00:0D:B9:30:3E:18": {
                        "amsdu_aggregation": false,
                        "quantum": 10000,
                        "sta_scheduler": 1
                    }
                },
                "properties": {
                    "amsdu_aggregation": false,
                    "quantum": 10000,
                    "sta_scheduler": 1
                },
                "slice_id": 0
            },
            "80": {
                "devices": {
                    "00:0D:B9:30:3E:18": {
                        "amsdu_aggregation": false,
                        "quantum": 10000,
                        "sta_scheduler": 1
                    }
                },
                "properties": {
                    "amsdu_aggregation": false,
                    "quantum": 10000,
                    "sta_scheduler": 1
                },
                "slice_id": 80
            }
        }
    }


### PUT

Update a project.

Args:

    [0], the project id (mandatory)

Request:

    version: protocol version (1.0)
    desc: a human-readable description of the project


### POST

Create a new project.

Args:

    [0], the project id (optional)

Request:

    version: protocol version (1.0)
    desc: a human-readable description of the project
    owner: the username of the requester
    wifi_props: the Wi-Fi properties
    lte_props: the LTE properties


### DELETE

Delete one or all projects.

Args:

    [0], the projects id

Example URLs:

    DELETE /api/v1/projects
    DELETE /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26


# <a name='ProjectsLTESlicesHandler'></a>ProjectsLTESlicesHandler ([Top](#handlers))

LTE Slices handler

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/?
    /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/([0-9]*)/?


### GET

Lists all slices in a project.

Args:

    [0], the project id (mandatory)
    [1], the slice id (optional)


### PUT

Update slice.

Args:

    [0], the project id (mandatory)
    [1], the slice id (mandatory)

Request:

    version: protocol version (1.0)
    slice_id: the slice id
    properties: the properties for this slice
    devices: the properties for the devices


### POST

Create a new slice.

Args:

    [0], the project id (mandatory)

Request:

    version: protocol version (1.0)
    slice_id: the slice id
    properties: the properties for this slice
    devices: the properties for the devices


### DELETE

Delete a slice.

Args:

    [0], the project id (mandatory)
    [1], the slice id (mandatory)

Example URLs:

    DELETE /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        lte_slices/80


# <a name='ProjectsLVAPsHandler'></a>ProjectsLVAPsHandler ([Top](#handlers))

Handler for accessing LVAPs. in a project

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/?
    /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/([a-zA-Z0-9:]*)/?


### GET

List the LVAPs.

Args:

    [0], the project id (mandatory)
    [1]: the lvap address (optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/lvaps

    [
        {
            "addr": "60:F4:45:D0:3B:FC",
            "assoc_id": 732,
            "association_state": true,
            "authentication_state": true,
            "blocks": [
                ...
            ],
            "bssid": "52:31:3E:D0:3B:FC",
            "encap": "00:00:00:00:00:00",
            "ht_caps": true,
            "ht_caps_info": {
                "DSSS_CCK_Mode_in_40_MHz": false,
                "Forty_MHz_Intolerant": false,
                "HT_Delayed_Block_Ack": false,
                "HT_Greenfield": false,
                "LDPC_Coding_Capability": true,
                "L_SIG_TXOP_Protection_Support": false,
                "Maximum_AMSDU_Length": false,
                "Reserved": false,
                "Rx_STBC": 0,
                "SM_Power_Save": 3,
                "Short_GI_for_20_MHz": true,
                "Short_GI_for_40_MHz": true,
                "Supported_Channel_Width_Set": true,
                "Tx_STBC": false
            },
            "networks": [
                [
                    "52:31:3E:D0:3B:FC",
                    "EmPOWER"
                ]
            ],
            "pending": [],
            "ssid": "EmPOWER",
            "state": "running",
            "wtp": {
                ...
            }
        }
    ]

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/lvaps/
        60:F4:45:D0:3B:FC

    {
        "addr": "60:F4:45:D0:3B:FC",
        "assoc_id": 732,
        "association_state": true,
        "authentication_state": true,
        "blocks": [
            ...
        ],
        "bssid": "52:31:3E:D0:3B:FC",
        "encap": "00:00:00:00:00:00",
        "ht_caps": true,
        "ht_caps_info": {
            "DSSS_CCK_Mode_in_40_MHz": false,
            "Forty_MHz_Intolerant": false,
            "HT_Delayed_Block_Ack": false,
            "HT_Greenfield": false,
            "LDPC_Coding_Capability": true,
            "L_SIG_TXOP_Protection_Support": false,
            "Maximum_AMSDU_Length": false,
            "Reserved": false,
            "Rx_STBC": 0,
            "SM_Power_Save": 3,
            "Short_GI_for_20_MHz": true,
            "Short_GI_for_40_MHz": true,
            "Supported_Channel_Width_Set": true,
            "Tx_STBC": false
        },
        "networks": [
            [
                "52:31:3E:D0:3B:FC",
                "EmPOWER"
            ]
        ],
        "pending": [],
        "ssid": "EmPOWER",
        "state": "running",
        "wtp": {
            ...
        }
    }


### PUT

Modify the LVAP

Args:

    [0], the project id (mandatory)
    [1]: the lvap address (mandatory)

Example URLs:

    PUT /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/lvaps/
        60:F4:45:D0:3B:FC

    {
        "version": "1.0",
        "wtp": "04:F0:21:09:F9:AA"
    }


# <a name='ProjectsUsersHandler'></a>ProjectsUsersHandler ([Top](#handlers))

Handler for accessing LVAPs. in a project

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/users/?
    /api/v1/projects/([a-zA-Z0-9-]*)/users/([0-9]*)/?


### GET

List the users.

Args:

    [0]: the UE IMSI(optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/users

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/users/
        222930100001114


# <a name='ProjectsWiFiACLHandler'></a>ProjectsWiFiACLHandler ([Top](#handlers))

Wi-Fi ACL handler

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_acl/?
    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_acl/([a-zA-Z0-9:]*)/?


### GET

Lists all clients in the ACL.

Args:

    [0], the project id (mandatory)
    [0]: the device address (optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_acl/

    {
        "60:57:18:B1:A4:B8": {
            "addr": "60:57:18:B1:A4:B8",
            "desc": "Dell Laptop"
        },
        "18:5E:0F:E3:B8:68": {
            "addr": "18:5E:0F:E3:B8:68",
            "desc": "Dell Laptop"
        },
        "60:F4:45:D0:3B:FC": {
            "addr": "60:F4:45:D0:3B:FC",
            "desc": "Roberto's iPhone"
        }
    }

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_acl/60:57:18:B1:A4:B8

    {
        "addr": "60:57:18:B1:A4:B8",
        "desc": "Dell Laptop"
    }


### PUT

Update entry in ACL.

Args:

    [0], the project id (mandatory)
    [1]: the device address (mandatory)

Example URLs:

    PUT /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_acl/60:57:18:B1:A4:B8

    {
        "desc": "Dell Laptop"
    }


### POST

Add entry in ACL.

Args:

    [0], the project id (mandatory)

Example URLs:

    POST /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_acl

    {
        "addr": "60:57:18:B1:A4:B8",
        "desc": "Dell Laptop"
    }


### DELETE

Delete an entry in ACL.

Args:

    [0], the project id (mandatory)
    [0]: the device address (mandatory)

Example URLs:

    DELETE /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_acl/60:57:18:B1:A4:B8


# <a name='ProjectsWiFiSlicesHandler'></a>ProjectsWiFiSlicesHandler ([Top](#handlers))

Wi-Fi slices handler

### URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/?
    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/([0-9]*)/?


### GET

Lists all slices in a project.

Args:

    [0], the project id (mandatory)
    [1], the slice id (optional)

Example URLs:

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_slices

    [
        {
            "devices": {
                "00:0D:B9:30:3E:18": {
                    "amsdu_aggregation": false,
                    "quantum": 10000,
                    "sta_scheduler": 1
                }
            },
            "properties": {
                "amsdu_aggregation": false,
                "quantum": 10000,
                "sta_scheduler": 1
            },
            "slice_id": 0
        },
        {
            "devices": {
                "00:0D:B9:30:3E:18": {
                    "amsdu_aggregation": false,
                    "quantum": 10000,
                    "sta_scheduler": 1
                }
            },
            "properties": {
                "amsdu_aggregation": false,
                "quantum": 10000,
                "sta_scheduler": 1
            },
            "slice_id": 80
        }
    ]

    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_slices/0

    {
        "devices": {
            "00:0D:B9:30:3E:18": {
                "amsdu_aggregation": false,
                "quantum": 10000,
                "sta_scheduler": 1
            }
        },
        "properties": {
            "amsdu_aggregation": false,
            "quantum": 10000,
            "sta_scheduler": 1
        },
        "slice_id": 0
    }


### PUT

Update a slice.

Args:

    [0], the project id (mandatory)
    [1], the slice id (mandatory)

Request:

    version: protocol version (1.0)
    slice_id: the slice id
    properties: the properties for this slice
    devices: the properties for the devices


### POST

Create a new slice.

Args:

    [0], the project id (mandatory)

Request:

    version: protocol version (1.0)
    slice_id: the slice id
    properties: the properties for this slice
    devices: the properties for the devices


### DELETE

Delete a slice.

Args:

    [0], the project id
    [1], the slice id

Example URLs:

    DELETE /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_slices/80


# <a name='UserHandler'></a>UserHandler ([Top](#handlers))

Handler for accessing Users.

### URLs

    /api/v1/users/?
    /api/v1/users/([0-9]*)/?


### GET

List the users.

Args:

    [0]: the UE IMSI(optional)

Example URLs:

    GET /api/v1/users

    {
        "222930100001114": {
            "imsi": 222930100001114,
            "tmsi": 12643,
            "rnti": 71,
            "cell": {
                "addr": "00:00:00:00:01:9B",
                "pci": 3,
                "dl_earfcn": 3400,
                "ul_earfcn": 21400,
                "n_prbs": 25,
                "cell_measurements": {},
                "ue_measurements": {}
            },
            "plmnid": "22293",
            "status": "connected"
        }
    }

    GET /api/v1/users/222930100001114

    {
        "imsi": 222930100001114,
        "tmsi": 12643,
        "rnti": 71,
        "cell": {
            "addr": "00:00:00:00:01:9B",
            "pci": 3,
            "dl_earfcn": 3400,
            "ul_earfcn": 21400,
            "n_prbs": 25,
            "cell_measurements": {},
            "ue_measurements": {}
        },
        "plmnid": "22293",
        "status": "connected"
    }


# <a name='VBSHandler'></a>VBSHandler ([Top](#handlers))

Handler for accessing VBSes.

### URLs

    /api/v1/vbses/?
    /api/v1/vbses/([a-zA-Z0-9:]*)/?


### GET

List devices.

Args:

    [0]: the device address (optional)

Example URLs:

    GET /api/v1/vbses

    [
        {
            "addr": "00:00:00:00:00:01",
            "cells": {},
            "connection": null,
            "desc": "Ettus B210",
            "last_seen": 0,
            "last_seen_ts": "1970-01-01T01:00:00.000000Z",
            "period": 0,
            "state": "disconnected"
        }
    ]

    GET /api/v1/vbses/00:00:00:00:00:01

    {
        "addr": "00:00:00:00:00:01",
        "cells": {},
        "connection": null,
        "desc": "Ettus B210",
        "last_seen": 0,
        "last_seen_ts": "1970-01-01T01:00:00.000000Z",
        "period": 0,
        "state": "disconnected"
    }


### PUT

Update the description of the device.

Request:

    version: protocol version (1.0)
    desc: a human readable description of the device (optional)

Example URLs:

    PUT /api/v1/vbses/00:0D:B9:2F:56:64

    {
        "version":"1.0",
        "desc": "SrsLTE eNB"
    }


### POST

Add a new device.

Request:

    version: protocol version (1.0)
    addr: the device address (mandatory)
    desc: a human readable description of the device (optional)

Example URLs:

    POST /api/v1/vbses

    {
        "version":"1.0",
        "addr": "00:00:00:00:00:01"
    }

    POST /api/v1/vbses

    {
        "version":"1.0",
        "addr": "00:00:00:00:00:01",
        "desc": "Ettus B210"
    }


### DELETE

Delete one or all devices.

Args:

    [0]: the device address

Example URLs:

    DELETE /api/v1/vbses
    DELETE /api/v1/vbses/00:00:00:00:00:01


# <a name='WTPHandler'></a>WTPHandler ([Top](#handlers))

Handler for accessing WTPs.

### URLs

    /api/v1/wtps/?
    /api/v1/wtps/([a-zA-Z0-9:]*)/?


### GET

List devices.

Args:

    [0]: the device address (optional)

Example URLs:

    GET /api/v1/wtps

    [
        {
            "addr": "00:0D:B9:2F:56:64",
            "blocks": {},
            "connection": null,
            "desc": "PC Engines ALIX 2D",
            "last_seen": 0,
            "last_seen_ts": "1970-01-01T01:00:00.000000Z",
            "period": 0,
            "state": "disconnected"
        }
    ]

    GET /api/v1/wtps/00:0D:B9:2F:56:64 (disconnected)

    {
        "addr": "00:0D:B9:2F:56:64",
        "blocks": {},
        "connection": null,
        "desc": "PC Engines ALIX 2D",
        "last_seen": 0,
        "last_seen_ts": "1970-01-01T01:00:00.000000Z",
        "period": 0,
        "state": "disconnected"
    }

    GET /api/v1/wtps/00:0D:B9:2F:56:64 (connected)

    {
        "addr": "00:0D:B9:30:3E:18",
        "blocks": {
            "0": {
                "addr": "00:0D:B9:30:3E:18",
                "band": "HT20",
                "channel": 36,
                "ht_supports": [
                    0,
                    1,
                    2,
                    3,
                    4,
                    5,
                    6,
                    7,
                    8,
                    9,
                    10,
                    11,
                    12,
                    13,
                    14,
                    15
                ],
                "hwaddr": "04:F0:21:09:F9:9E",
                "supports": [
                    6,
                    9,
                    12,
                    18,
                    24,
                    36,
                    48,
                    54
                ],
                "tx_policies": {
                    "60:F4:45:D0:3B:FC": {
                        "addr": "60:F4:45:D0:3B:FC",
                        "ht_mcs": [
                            0,
                            1,
                            2,
                            3,
                            4,
                            5,
                            6,
                            7,
                            8,
                            9,
                            10,
                            11,
                            12,
                            13,
                            14,
                            15
                        ],
                        "max_amsdu_len": 3839,
                        "mcast": "legacy",
                        "mcs": [
                            6.0,
                            9.0,
                            12.0,
                            18.0,
                            24.0,
                            36.0,
                            48.0,
                            54.0
                        ],
                        "no_ack": false,
                        "rts_cts": 2436,
                        "ur_count": 3
                    }
                }
            },
            "1": {
                "addr": "00:0D:B9:30:3E:18",
                "band": "HT20",
                "channel": 6,
                "ht_supports": [
                    0,
                    1,
                    2,
                    3,
                    4,
                    5,
                    6,
                    7,
                    8,
                    9,
                    10,
                    11,
                    12,
                    13,
                    14,
                    15
                ],
                "hwaddr": "D4:CA:6D:14:C2:09",
                "supports": [
                    1,
                    2,
                    5,
                    6,
                    9,
                    11,
                    12,
                    18,
                    24,
                    36,
                    48,
                    54
                ],
                "tx_policies": {}
            }
        },
        "connection": {
            "addr": [
                "192.168.1.9",
                46066
            ]
        },
        "desc": "PC Engines ALIX 2D",
        "last_seen": 8560,
        "last_seen_ts": "2019-08-23T13:09:43.140533Z",
        "period": 0,
        "state": "online"
    }


### PUT

Update the description of the device.

Request:

    version: protocol version (1.0)
    desc: a human readable description of the device (optional)

Example URLs:

    PUT /api/v1/wtps/00:0D:B9:2F:56:64

    {
        "version":"1.0",
        "desc": "D-Link DIR-401"
    }


### POST

Add a new device.

Request:

    version: protocol version (1.0)
    addr: the device address (mandatory)
    desc: a human readable description of the device (optional)

Example URLs:

    POST /api/v1/wtps

    {
        "version":"1.0",
        "addr": "00:0D:B9:2F:56:64"
    }

    POST /api/v1/wtps

    {
        "version":"1.0",
        "addr": "00:0D:B9:2F:56:64",
        "desc": "D-Link DIR-401"
    }


### DELETE

Delete one or all devices.

Args:

    [0]: the device address (mandatory)

Example URLs:

    DELETE /api/v1/wtps
    DELETE /api/v1/wtps/00:0D:B9:2F:56:64


# <a name='WorkerCallbacksHandler'></a>WorkerCallbacksHandler ([Top](#handlers))

Workers handler.

### URLs

    /api/v1/workers/([a-zA-Z0-9-]*)/callbacks/?
    /api/v1/workers/([a-zA-Z0-9-]*)/callbacks/([a-z]*)/?


### GET

List the callbacks.

Args:

    [0]: the worker id (mandatory)
    [1]: the callback (optional)

Example URLs:

    GET /api/v1/workers/0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0/callbacks
    {
        default: {
            type: "url",
            name: "default",
            callback: "http://www.domain.io/resource"
        }
    }

    GET /api/v1/workers/0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0/
        callbacks/default

    {
        type: "url",
        name: "default",
        callback: "http://www.domain.io/resource"
    }


### POST

Add a callback.

Args:

    [0]: the worker id (mandatory)

Request:

    version: protocol version (1.0)
    name: the name of the callback (mandatory)
    callback: the callback URL (mandatory)

Example URLs:

    POST /api/v1/workers
    {
        "version": "1.0",
        "name": "default",
        "callback_type": "rest"
        "callback": "http://www.domain.io/resource"
    }


### DELETE

Delete a callback.

Args:

    [0]: the worker id (mandatory)
    [1]: the callback (mandatory)

Example URLs:

    DELETE /api/v1/workers/08e14f40-6ebf-47a0-8baa-11d7f44cc228/default


# <a name='WorkersHandler'></a>WorkersHandler ([Top](#handlers))

Workers handler.

### URLs

    /api/v1/workers/?
    /api/v1/workers/([a-zA-Z0-9-]*)/?


### GET

List the workers.

Args:

    [0]: the worker id (optional)

Example URLs:

    GET /api/v1/workers

    [
        {
            "name":
                "empower.workers.wifichannelstats.wifichannelstats",
            "params": {
                "every": 2000,
                "project_id": "4cd2bca2-8c28-4e66-9c8a-7cbd1ba4e6f9",
                "service_id": "0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0"
            }
        }
    ]

    GET /api/v1/workers/0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0

    {
        "name": "empower.workers.wifichannelstats.wifichannelstats",
        "params": {
            "every": 2000,
            "project_id": "4cd2bca2-8c28-4e66-9c8a-7cbd1ba4e6f9",
            "service_id": "0f91e8ad-1c2a-4b06-97f9-e34097c4c1d0"
        }
    }


### PUT

Update the configuration of a worker.

Args:

    [0], the worker id (mandatory)

Request:

    version: protocol version (1.0)
    params: the list of parmeters to be set (optional)

Example URLs:

    PUT /api/v1/workers/08e14f40-6ebf-47a0-8baa-11d7f44cc228
    {
        "version": "1.0",
        "params":
        {
            "every": 5000
        }
    }


### POST

Start a new worker.

Args:

    [0], the service id (optional)

Request:

    version: protocol version (1.0)
    name: the name of the worker (mandatory)
    params: the list of parmeters to be set (optional)

Example URLs:

    POST /api/v1/workers
    {
        "version": "1.0",
        "name": "empower.workers.wifichannelstats.wifichannelstats",
        "params": {
            "every": 5000
        }
    }


### DELETE

Stop a worker.

Args:

    [0], the worker id

Example URLs:

    DELETE /api/v1/workers/08e14f40-6ebf-47a0-8baa-11d7f44cc228
