Since the OpenShift ephemeral cluster is only "ephemeral" in name and its number of available namespaces is small, developers should consciously reserve and release namespaces as their needs require.

## Reserve a namespace

By default, namespaces are reserved for one hour. However, for development or testing purposes that may not be sufficient. The following command reserves a namespace for 8 hours.

```sh
NAMESPACE=$(bonfire namespace reserve --duration 8)
oc project "${NAMESPACE}"
```

This new `NAMESPACE` environment variable contains the ephemeral cluster namespace/project we will be using (e.g. `ephemeral-17`) and will be used in subsequent example commands.

## Extend a reservation time

If your remaining namespace reservation time is almost finished and you still need to do additional work, you can extend your reservation as follows:

First, check to see how much time left you have, that is shown in the `EXPIRES IN` column:

```sh
bonfire namespace list --mine
```

```
NAME          RESERVED    READY    REQUESTER    EXPIRES IN
------------  ----------  -------  -----------  ------------
ephemeral-17  true        false    abellotti    1h10m13s
```

You can extend your reservation to 4 hours as follows:

```sh
bonfire namespace reserve --duration 4 ${NAMESPACE}
```

After several minutes (this is **not** an instantaneous change), you'll see the new expiration time:

```sh
bonfire namespace list --mine
```

```
NAME          RESERVED    READY    REQUESTER    EXPIRES IN
------------  ----------  -------  -----------  ------------
ephemeral-17  true        false    abellotti    3h59m50s
```

## Release a namespace

When you're finished using it, release your namespace so it can be used by other folks:

```sh
bonfire namespace release ${NAMESPACE}
```
