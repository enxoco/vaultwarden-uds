## Vaultwarden UDS
This project is my first attempt at building a UDS bundle.  I wanted to include `uds-core` as well as `zarf-init` in my initial proof of concept.

## Building
You will need to have the `zarf` cli as well as the `uds` cli installed.
```shell
zarf package create . --confirm
uds create . --confirm
```

## Deploying
```shell
uds deploy
```
