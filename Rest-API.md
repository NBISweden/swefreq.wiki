Documentation of the REST API.

## Table of contents

- [Overview](#overview)
- [/api/users/me](#apiusersme)
- [/api/countries](#apicountries)
- [/api/datasets](#apidatasets)
- [/api/datasets/&lt;dataset&gt;](#apidatasetsdataset)
- [/api/datasets/&lt;dataset&gt;/logo](#apidatasetsdatasetlogo)
- [/api/datasets/&lt;dataset&gt;/users](#apidatasetsdatasetusers)
- [/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/request](#apidatasetsdatasetusersusersrequest)
- [/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/approve](#apidatasetsdatasetusersusersapprove)
- [/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/revoke](#apidatasetsdatasetusersusersrevoke)
- [/api/datasets/&lt;dataset&gt;/versions](#apidatasetsdatasetversions)
- [/api/datasets/&lt;dataset&gt;/versions/&lt;version&gt;](#apidatasetsdatasetversionsversion)
- [/api/beacon/info](#apibeaconinfo)
- [/api/beacon/query](#apibeaconquery)

## Overview

<dl>
<dt>/api/users/me<dd>Information about the current user
<dt>/api/countries<dd>A list of all countries on the planet.
<dt>/api/datasets<dd>List datasets (should paginate by default)
<dt>/api/datasets/&lt;dataset&gt;<dd>Detailed information on the current dataset. This one should also return information about the users access rights (unnecessary to add an extra API call for that).
<dt>/api/datasets/&lt;dataset&gt;/logo<dd>The dataset logo (in image)
<dt>/api/datasets/&lt;dataset&gt;/users<dd>Protected. List users for dataset
<dt>/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/request<dd>Request access
<dt>/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/approve<dd>Protected. Approve user
<dt>/api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/revoke<dd>Protected. Revoke user
<dt>/api/datasets/&lt;dataset&gt;/versions<dd>List available versions
<dt>/api/datasets/&lt;dataset&gt;/versions/&lt;version&gt;<dd>Information about a specific version.
<dt>/api/beacon/info<dd>Information about the beacon
<dt>/api/beacon/query<dd>Query the beacon
</dl>

## /api/users/me

```javascript
{
    user: "...",
    email: "..."
}
```

## /api/countries

```javascript
[
    'Angola',
    'Azerbadjan',
    ...
]
```

## /api/datasets

A list of json objects (filtered on server so unavilable datasets are not shown):

This is the source for the content on the main landing page.

```javascript
[
    {
        short_name: "...",
        full_name: "...",
        browser_uri: "...",
        beacon_uri: "...",
        avg_seq_depth: 0.0,
        seq_type: "...",
        seq_tech: "...",
        seq_center: "...",
        dataset_size: 0,

        version: {
            name: "...",
            version_ts: "2017-08-23T12:00:00",
            description: "...",
            terms: "...",
            var_call_ref: "...",
            available_from: "2017-08-23T12:00:00",
        },

        has_logo: False,

        is_admin: False,
        has_access: False,
    },
    ...
]
```

This is a big join over the `dataset`, `dataset_version`, `dataset_access`, `user` and `dataset_logo` tables. It's possible to also include study information on the main page, but then we're joining 2 more tables.

## /api/datasets/&lt;dataset&gt;

```javascript
{
    short_name: "...",
    full_name: "...",
    browser_uri: "...",
    beacon_uri: "...",
    avg_seq_depth: 0.0,
    seq_type: "...",
    seq_tech: "...",
    seq_center: "...",
    dataset_size: 0,

    version: {
        name: "...",
        version_ts: "2017-08-23T12:00:00",
        description: "...",
        terms: "...",
        var_call_ref: "...",
        available_from: "2017-08-23T12:00:00",
    },

    versions: [
        {
            name: "...",
            version_ts: "2017-08-23T12:00:00",
        },
        ...
    ],

    has_logo: False,

    is_admin: False,
    has_access: False,

    files: [
        {
           name: "...",
           uri: "..."
        },
        ...
    ],

    sample_set: {
        ethnicity: "...",
        collection: "...",
        sample_size: 0,
    },

    study: {
        pi_name: "...",
        pi_email: "...",
        contact_name: "...",
        contact_email: "...",
        title: "...",
        description: "...",
        ts: "2017-08-23T12:00:00",
        doi: "...",
    }
}
```

## /api/datasets/&lt;dataset&gt;/logo

Returns a binary stream representing the logo in the format of the Content-Type.

## /api/datasets/&lt;dataset&gt;/users

```javascript
[
    {
        name: "...",
        email: "...",
        affiliation: "...",
        country: "...",
        has_access: False,
        is_admin: False,
        wants_newsletter: False
    },
    ...
]
```

## /api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/request

POST with the following:
```javascript
{
    userName: "...",
    email: "...",
    affiliation: "...",
    country: "...",
    newsletter: "..."
}
```

Return value is either a 200 or a 400 HTTP status depending on success/failure of the action.

## /api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/approve

POST (can this be empty, it's the same information as in the URL)

```javascript
{
    email: "...",
    dataset: "...",
}
```

## /api/datasets/&lt;dataset&gt;/users/&lt;users&gt;/revoke

POST

```javascript
{
    email: "...",
    dataset: "...",
}
```

## /api/datasets/&lt;dataset&gt;/versions

```javascript
[
    {
        name: "...",
        version_ts: "2017-08-23T12:00:00",
    },
]
```

## /api/datasets/&lt;dataset&gt;/versions/&lt;version&gt;

This should be the same information as for the `/api/datasets/&lt;dataset&gt;` endpoint but from the perspective of the requested version.

```javascript
{
    short_name: "...",
    full_name: "...",
    browser_uri: "...",
    beacon_uri: "...",
    avg_seq_depth: 0.0,
    seq_type: "...",
    seq_tech: "...",
    seq_center: "...",
    dataset_size: 0,

    version: {
        name: "...",
        version_ts: "2017-08-23T12:00:00",
        description: "...",
        terms: "...",
        var_call_ref: "...",
        available_from: "2017-08-23T12:00:00",
    },

    versions: [
        {
            name: "...",
            version_ts: "2017-08-23T12:00:00",
        },
        ...
    ],

    has_logo: False,

    is_admin: False,
    has_access: False,

    files: [
        {
           name: "...",
           uri: "..."
        },
        ...
    ],

    sample_set: {
        ethnicity: "...",
        collection: "...",
        sample_size: 0,
    },

    study: {
        pi_name: "...",
        pi_email: "...",
        contact_name: "...",
        contact_email: "...",
        title: "...",
        description: "...",
        ts: "2017-08-23T12:00:00",
        doi: "...",
    }
}
```

## /api/beacon/info

```
{
    id: "...",
    name: "...",
    organisation: "...",
    api: "...",
    datasets: [
        id: "...",
        reference: "...",
    ],
    homepage: "...",
    queries: [
        "...",
        ...
    ]
}
```

## /api/beacon/query

Request has the get parameters:

```javascript
chrom: "...",
pos: 0,
dataset: "...",
referenceAllele: "...",
allele: "...",
refernce: "..."
```

Response JSON:

```javascript
{
    response: {
        exists: False,
        observed: 0,
        externalUrl: "..."
    },
    query: {
        chromosome: "...",
        position: 0,
        referenceAllele: "...",
        allele: "...",
        dataset: "...",
        reference: "..."
    }
    beacon: "..."
}
```