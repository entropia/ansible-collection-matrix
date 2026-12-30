# `entropia.matrix.ketesa`

Deploys [Ketesa](https://github.com/etkecc/ketesa), a web UI for administrating synapse
and MAS. Browsers have to reach it over HTTPS, and the admin APIs of both
(`/_synapse/admin` and `/api/admin`).

Admins need to be allowed in MAS: `mas-cli manage promote-admin <username>`

## Role Variables

See the [argument specs](meta/argument_specs.yml).

## License

AGPL-3.0-only

## Author Information

- Jan Christian Grünhage <jan.christian@gruenhage.xyz>
