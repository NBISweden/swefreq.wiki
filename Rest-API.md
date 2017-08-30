Documentation of the REST API.



## List dataset structure

A list of json objects (filtered on server so unavilable datasets are not shown):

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

    
    },
    ...
]
```

This is a big join over the `dataset`, `dataset_version`, `dataset_access`, `user` and `dataset_logo` tables. It's possible to also include study information on the main page, but then we're joining 2 more tables.

## Get single dataset information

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