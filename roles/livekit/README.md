# LiveKit WebRTC SFU

Deploys [LiveKit](https://docs.livekit.io/home/self-hosting/vm) and configures it.

## Requirements

A working docker installation `enable_docker: true` is required, and a reverse proxy,
see [below](#network).

## Variables

See [defaults](defaults/main.yml) for default variables.
`livekit_config` is merged over the generated LiveKit config.
The following mandatory variables have to be declared in the inventory on a per-host basis:

```yaml
enable_livekit: true
livekit_domain: # the fqdn for livekit
livekit_jwt_service_container_enabled: # boolean value, for toggling the lk-jwt-service on / off

# only with lk-jwt-service
matrix_server_name: # the homeserver's server_name
livekit_jwt_service_as_token: # random
livekit_jwt_service_hs_token: # random
```

## Network

| Public URL                                  | Upstream                              |
| ------------------------------------------- | ------------------------------------- |
| `https://{{ livekit_domain }}/`             | `http://127.0.0.1:7880/` (WebSockets) |
| `https://{{ livekit_domain }}/livekit/jwt/` | `http://127.0.0.1:8888/`              |

7881/tcp, 3478/udp and 50000-60000/udp have to be reachable directly.

## Synapse

lk-jwt-service needs synapse 1.167.0 or later:

```yaml
matrix_synapse_appservice_groups: [livekit]
matrix_synapse_extra_config:
  app_service_config_files:
    - /opt/livekit/lk-jwt-service-registration.yaml
  experimental_features:
    msc4143_enabled: true
    msc4502_enabled: true
    msc4512_enabled: true
  max_event_delay_duration: 24h
  matrix_rtc:
    advertise_msc4195_stable: true
    transports:
      - type: m.livekit
        url: "{{ livekit_url }}"
        livekit_service_url: "https://{{ livekit_domain }}/livekit/jwt"
      - type: livekit # older clients
        url: "{{ livekit_url }}"
        livekit_service_url: "https://{{ livekit_domain }}/livekit/jwt"
```

Restart synapse when the registration changes.

## Example Playbook

```yaml
- name: Deploy Livekit Server - an SFU for video calls
  hosts: [ livekit ]
  become: true
  tasks:
    - name: Set up livekit and lk-jwt-service containers
      ansible.builtin.import_role:
        name: entropia.matrix.livekit
```

Author Information
------------------

[blueorca363](https://github.com/blueorca363)
