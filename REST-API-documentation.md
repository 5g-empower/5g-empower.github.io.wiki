# EmPOWER REST API

The EmPOWER API consists of a set of RESTful resources and their attributes.
The base URL for the EmPOWER REST API is the following:

    http{s}://{username}:{password}@{hostname}:{port}/api/v1/{resource}

Of course you need to replace hostname and port with the hostname/port
combination for your controller.

The current (and only) version of the API is v1.

5G-EmPOWER uses HTTP basic authentication in order to control and limit access
to RESTful resource.

Notice that there are two kinds of accounts:

 * user accounts, which have complete CRUD access only to all the URLs that
 beging with /api/v1/projects/{project_id}, where 'project_id' is the id of a
 Project that belongs to the user making the request specified in the HTTP
 basic authentication.

 * root account, which has complete CRUD access to all URLs. All the URLs that
 DO NOT start with /api/v1/projects/{project_id} require a root account to
 be accessed. The only exception is the URL /api/v1/accounts/{user_id} which
 is fully accessible to all users.

# Handlers

[AccountsHandlers](#AccountsHandlers)


# <a name="AccountsHandlers"></a>AccountsHandler

All the accounts defined in the controller.

## URLs

    /api/v1/accounts/?
    /api/v1/accounts/([a-zA-Z0-9:.]*)/?


## GET

List the accounts.

Args:
    [0]: the username

Example URLs:

    GET /api/v1/accounts
    GET /api/v1/accounts/root

Example output:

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


# AuthLoginHandler

Login handler.

## URLs

    /auth/login


## GET

Render login page.


# AuthLogoutHandler

Logout handler.

## URLs

    /auth/logout


## GET

Process logout request.


# CatalogHandler

Access the workers catalog.

## URLs

    /api/v1/catalog/?


## GET

Access the workers catalog

Example URLs:
     GET /api/v1/catalog


# IndexHandler

Index handler.

## URLs

    /
    /index.html


## GET

Render index page.


# LVAPHandler

Handler for accessing LVAPs.

## URLs

    /api/v1/lvaps/?
    /api/v1/lvaps/([a-zA-Z0-9:]*)/?


## GET

List the LVAPs.

Args:
    [0]: the lvap address

Example URLs:
    GET /api/v1/lvaps
    GET /api/v1/lvaps/11:22:33:44:55:66


# ProjectAppAttributesHandler

Access VAP within a given Project.

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?


## GET

Access an attribute of the app.

Args:
    [0]: the project id
    [1]: the app id
    [2]: the attribute of the app to be accessed

Example URLs:
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        7069c865-8849-4840-9d96-e028663a5dcf/storage


# ProjectAppsHandler

Access VAP within a given Project.

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/apps/?
    /api/v1/projects/([a-zA-Z0-9-]*)/apps/([a-zA-Z0-9-]*)/?


## GET

List the apps.

Args:
    [0]: the project id
    [1]: the app id

Example URLs:
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/apps/
        7069c865-8849-4840-9d96-e028663a5dcf


# ProjectCatalogHandler

Access the applications catalog.

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/catalog/?


## GET

Access the applications catalog

Example URLs:
     GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/catalog


# ProjectsHandler

Projects handler

## URLs

    /api/v1/projects/?
    /api/v1/projects/([a-zA-Z0-9-]*)/?


## GET

Lists all the projects.

Args:
    [0], the project id

Example URLs:
    GET /api/v1/projects
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26


# ProjectsLTESlicesHandler

Projects handler

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/?
    /api/v1/projects/([a-zA-Z0-9-]*)/lte_slices/([0-9]*)/?


## GET

Lists all slices in a project.

Args:
    [0], the project id
    [1], the slice id

Example URLs:
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        lte_slices
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        lte_slices/1


# ProjectsLVAPHandler

Handler for accessing LVAPs.

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/?
    /api/v1/projects/([a-zA-Z0-9-]*)/lvaps/([a-zA-Z0-9:]*)/?


## GET

List the LVAPs.

Args:
    [0], the project id
    [1]: the lvap address

Example URLs:
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/lvaps
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/lvaps/
        11:22:33:44:55:66


# ProjectsWiFiSlicesHandler

Projects handler

## URLs

    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/?
    /api/v1/projects/([a-zA-Z0-9-]*)/wifi_slices/([0-9]*)/?


## GET

Lists all slices in a project.

Args:
    [0], the project id
    [1], the slice id

Example URLs:
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_slices
    GET /api/v1/projects/52313ecb-9d00-4b7d-b873-b55d3d9ada26/
        wifi_slices/1


# VAPHandler

Handler for accessing VAPs.

## URLs

    /api/v1/vaps/?
    /api/v1/vaps/([a-zA-Z0-9:]*)/?


## GET

List the VAPs.

Args:
    [0]: the vap address

Example URLs:
    GET /api/v1/vaps
    GET /api/v1/vaps/11:22:33:44:55:66


# VBSHandler

Handler for accessing VBSes.

## URLs

    /api/v1/vbses/?
    /api/v1/vbses/([a-zA-Z0-9:]*)/?


## GET

List devices.

Args:
    [0]: the device address

Example URLs:
    GET /api/v1/vbses
    GET /api/v1/vbses/11:22:33:44:55:66


# WTPHandler

Handler for accessing WTPs.

## URLs

    /api/v1/wtps/?
    /api/v1/wtps/([a-zA-Z0-9:]*)/?


## GET

List devices.

Args:
    [0]: the device address

Example URLs:
    GET /api/v1/wtps
    GET /api/v1/wtps/11:22:33:44:55:66


# WorkerAttributesHandler

Access workers's attributes.

## URLs

    /api/v1/workers/([a-zA-Z0-9-]*)/([a-zA-Z0-9_]*)/?


## GET

Access workers's attributes

Args:
    [0]: the worker id
    [1]: the attribute of the worker to be accessed

Example URLs:
    GET /workers/7069c865-8849-4840-9d96-e028663a5dcf/storage


# WorkersHandler

Workers handler

## URLs

    /api/v1/workers/?
    /api/v1/workers/([a-zA-Z0-9-]*)/?


## GET

List the workers.

Args:
    [0]: the worker id

Example URLs:
    GET /api/v1/workers
    GET /api/v1/workers/08e14f40-6ebf-47a0-8baa-11d7f44cc228
