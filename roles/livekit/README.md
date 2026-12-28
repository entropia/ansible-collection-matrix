# LiveKit WebRTC SFU

Deploys [LiveKit](https://docs.livekit.io/home/self-hosting/vm) and configures it, 
optionally in combination with a redis database.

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
livekit_redis_enabled: # boolean value, defining if a redis database shall be created for livekit
livekit_jwt_service_container_enabled: # boolean value, for toggling the lk-jwt-service on / off

# only with lk-jwt-service
matrix_server_name: # the homeserver's server_name
livekit_jwt_service_as_token: # random
livekit_jwt_service_hs_token: # random
```

If one decides to use Redis in combination with LiveKit by setting `livekit_redis_enabled: true` as 
a host variable, the redis role will be imported as a task in the `livekit.yml` playbook.

The following variables are defined in the group_vars for that case:

```yaml
redis_config_bind_ip: "127.0.0.1"
redis_docker_networks:
  - name: host
```

The group_vars also must contain the port variables:

```yaml
livekit_ws_port: 7880
livekit_rtc_port: 7881
livekit_rtc_udp_port_start: 50000
livekit_rtc_udp_port_end: 60000
livekit_turn_port: 3478
livekit_redis_port: 6379
livekit_metrics_port: 6789
```

The defaults are also used set the log level and manage log sampling (these can 
be overwritten using the group_vars or on a per-host basis):

```yaml
livekit_log_level: "info" # can be debug, info, warn or error
livekit_log_sample: true # 'true' avoids duplicate log entries and improves performance: https://github.com/uber-go/zap/blob/master/FAQ.md#why-sample-application-logs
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

## Dependencies

- entropia.base.redis

## Example Playbook

```yaml
- name: Deploy Livekit Server - an SFU for video calls
  hosts: [ livekit ]
  become: true
  tasks:
    - name: Set up a redis container for livekit
      ansible.builtin.import_role:
        name: entropia.base.redis
      when: livekit_redis_enabled | bool
    - name: Set up livekit and lk-jwt-service containers
      ansible.builtin.import_role:
        name: entropia.matrix.livekit
```

Author Information
------------------

[blueorca363](https://github.com/blueorca363)
