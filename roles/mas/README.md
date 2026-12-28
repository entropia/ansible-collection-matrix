# `entropia.matrix.mas`

Deploys one instance of the
[Matrix Authentication Service](https://github.com/element-hq/matrix-authentication-service)
for synapse.

## Role Variables

See the [argument specs](meta/argument_specs.yml). `mas_config` is merged over the generated
[MAS config](https://element-hq.github.io/matrix-authentication-service/reference/configuration.html).

## Reverse proxy

`mas_public_base` goes to MAS, and so do these paths on the homeserver's domain:

```
^/_matrix/client/[^/]+/(login|logout|refresh)
```

## Synapse

```yaml
matrix_synapse_extra_config:
  matrix_authentication_service:
    enabled: true
    endpoint: http://127.0.0.1:8080/
    secret: "{{ mas_synapse_secret }}"
```

To [migrate an existing homeserver](https://element-hq.github.io/matrix-authentication-service/setup/migration.html),
deploy with `mas_started: false` first.

## License

AGPL-3.0-only

## Author Information

- Jan Christian Grünhage <jan.christian@gruenhage.xyz>
