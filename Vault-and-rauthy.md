For simple testing, one can deploy an Vault Docker container either with a preconfigured root token with unlimited lifetime, that just makes it easier to keep commands for testing always the same without needing to find out the current token or with more limited/restricted tokens.

In this example I use a different port (8202) than the default (8200) because I have something already running on 8200.

<details>

<summary>Docker compose file with unlimited root token 'unsafe'</summary>

```yaml
# Example using a manually defined  root token
# export DOCKER_MACHINE_IP=$(docker-machine ip)
# or fixed ip:
# export DOCKER_MACHINE_IP=10.0.0.100
# docker compose up

version: "3"

networks:
  rauthy-test:
    driver: bridge

services:
  dev-vault-svc:
    image: hashicorp/vault:1.20.0
    container_name: dev-vault
    cap_add:
      - IPC_LOCK  # Lock memory to prevent sensitive data from swapping to disk
    environment:
      - VAULT_DEV_ROOT_TOKEN_ID=unsafe
      - VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}  # Set the Vault address
    ports:
      - "8202:8200"  # Expose Vault port 8200 on host port 8202
    command: server -dev  # Start Vault in development mode
    healthcheck:
      test: ["CMD", "vault", "status"]
      interval: 30s
      timeout: 10s
      retries: 5

  vault-setup-svc:
    image: hashicorp/vault:1.20.0
    environment:
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}:8202
    depends_on:
      - dev-vault-svc
    restart: "no"
    entrypoint: [ "sh", "-c", "sleep 5 && vault login unsafe && vault kv put /secret/rauthy_config config.toml='[auth_headers]\nenable = true\n[cluster]\nnode_id = 1\nnodes = [\"1 localhost:8100 localhost:8200\"]\n# 123SuperMegaSafe\npassword_dashboard = \"JGFyZ29uMmlkJHY9MTkkbT0zMix0PTIscD0xJE9FbFZURnAwU0V0bFJ6ZFBlSEZDT0EkTklCN0txTy8vanB4WFE5bUdCaVM2SlhraEpwaWVYOFRUNW5qdG9wcXkzQQ==\"\nsecret_raft = \"SuperSecureSecret1337\"\nsecret_api = \"SuperSecureSecret1337\"\n[database]\npg_host = \"localhost\"\npg_user = \"rauthy\"\npg_password = \"123SuperSafe\"\n[dynamic_clients]\nenable = true\n[email]\nrauthy_admin_email = \"admin@localhost\"\n[encryption]\nkeys = [\"bVCyTsGaggVy5yqQ/UzluN29DZW41M3hTSkx6Y3NtZmRuQkR2TnJxUTYzcjQ=\"]\nkey_active = \"bVCyTsGaggVy5yqQ\"\n[ephemeral_clients]\nenable = true\nenable_web_id = true\nenable_solid_aud = true\nallowed_flows = [\"authorization_code\", \"refresh_token\"]\n[http_client]\ndanger_unencrypted = true\ndanger_insecure = true\n[mfa]\nadmin_force_mfa = false\n[pow]\ndifficulty = 10\n[server]\nport_http = 8080\nport_https = 8443\nscheme = \"https\"\npub_url = \"localhost:8443\"\nhttp_workers = 1\nmetrics_enable = false\nswagger_ui_enable = true\n[tls]\ncert_path = \"tls/cert-chain.pem\"\nkey_path = \"tls/key.pem\"\n[user_registration]\nenable = true\n[webauthn]\nrp_id = \"localhost\"\nrp_origin = \"http://localhost:8080\"'"]
    healthcheck:
        test: ["CMD", "vault", "kv", "get", "rauthy_config/config.toml"]
        interval: 30s
        timeout: 10s
        retries: 5

  mailcrab-svc:
    image: marlonb/mailcrab:latest
    ports:
      - "1025:1025"
      - "1080:1080"
    networks:
      - rauthy-test

  rauthy-svc:
    container_name: rauthy-test
    image: ghcr.io/sebadob/rauthy:0.31.0-20250703
    environment:
      - DEV_MODE=true
      #- HTTP_DANGER_UNENCRYPTED=true
      #- HTTP_DANGER_INSECURE=true
      - PUB_URL=${DOCKER_MACHINE_IP}:8443
      #- TLS_CERT=tls/cert-chain.pem
      #- TLS_KEY=tls/key.pem
      - USE_VAULT_CONFIG=true
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}:8202
      - VAULT_TOKEN=unsafe
      - VAULT_MOUNT=secret
      - VAULT_PATH=rauthy_config
      - VAULT_CONFIG_KEY=config.toml
      - VAULT_KV_VERSION=2
      - SMTP_URL=${DOCKER_MACHINE_IP}
      - SMTP_PORT=1025
      - SMTP_DANGER_INSECURE=true
    ports:
      - "8443:8443"
    depends_on:
      mailcrab-svc:
        condition: service_started
      dev-vault-svc:
        condition: service_started
      vault-setup-svc:
        condition: service_completed_successfully
    networks:
      - rauthy-test
```

</details>


<details>

<summary>Docker compose file with a one-time-use token using a shared file between containers</summary>

```yaml
# Example for a one-time-use token using a shared .env file to transfer the token from vault-setup to rauthy
# first create the .env file in the current dir where docker compose up is run from, next to the docker-copose file and set HOSTIP env var
# touch .env
# export DOCKER_MACHINE_IP=$(docker-machine ip)
# or fixed ip:
# export DOCKER_MACHINE_IP=10.0.0.100
# docker compose up
# now a restart of the rauthy-test container is expected to fail, as the one-time-use token is now expired/invalid

version: "3"

networks:
  rauthy-test:
    driver: bridge

services:
  dev-vault-svc:
    image: hashicorp/vault:1.20.0
    container_name: dev-vault
    cap_add:
      - IPC_LOCK  # Lock memory to prevent sensitive data from swapping to disk
    environment:
      - VAULT_DEV_ROOT_TOKEN_ID=unsafe
      - VAULT_DEV_LISTEN_ADDRESS=0.0.0.0:8200
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}  # Set the Vault address
    ports:
      - "8202:8200"  # Expose Vault port 8200 on host port 8202
    command: server -dev  # Start Vault in development mode
    healthcheck:
      test: ["CMD", "vault", "status"]
      interval: 30s
      timeout: 10s
      retries: 5

  vault-setup-svc:
    image: hashicorp/vault:1.20.0
    environment:
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}:8202
    depends_on:
      - dev-vault-svc
    restart: "no"
    volumes:
      - type: bind
        source: ./.env
        target: /vault/tokens/.env
    entrypoint: [ "sh", "-c", "sleep 5 && vault login unsafe && vault kv put /secret/rauthy_config config.toml='[auth_headers]\nenable = true\n[cluster]\nnode_id = 1\nnodes = [\"1 localhost:8100 localhost:8200\"]\n# 123SuperMegaSafe\npassword_dashboard = \"JGFyZ29uMmlkJHY9MTkkbT0zMix0PTIscD0xJE9FbFZURnAwU0V0bFJ6ZFBlSEZDT0EkTklCN0txTy8vanB4WFE5bUdCaVM2SlhraEpwaWVYOFRUNW5qdG9wcXkzQQ==\"\nsecret_raft = \"SuperSecureSecret1337\"\nsecret_api = \"SuperSecureSecret1337\"\n[database]\npg_host = \"localhost\"\npg_user = \"rauthy\"\npg_password = \"123SuperSafe\"\n[dynamic_clients]\nenable = true\n[email]\nrauthy_admin_email = \"admin@localhost\"\n[encryption]\nkeys = [\"bVCyTsGaggVy5yqQ/UzluN29DZW41M3hTSkx6Y3NtZmRuQkR2TnJxUTYzcjQ=\"]\nkey_active = \"bVCyTsGaggVy5yqQ\"\n[ephemeral_clients]\nenable = true\nenable_web_id = true\nenable_solid_aud = true\nallowed_flows = [\"authorization_code\", \"refresh_token\"]\n[http_client]\ndanger_unencrypted = true\ndanger_insecure = true\n[mfa]\nadmin_force_mfa = false\n[pow]\ndifficulty = 10\n[server]\nport_http = 8080\nport_https = 8443\nscheme = \"https\"\npub_url = \"localhost:8443\"\nhttp_workers = 1\nmetrics_enable = false\nswagger_ui_enable = true\n[tls]\ncert_path = \"tls/cert-chain.pem\"\nkey_path = \"tls/key.pem\"\n[user_registration]\nenable = true\n[webauthn]\nrp_id = \"localhost\"\nrp_origin = \"http://localhost:8080\"' && echo 'path \"secret/data/rauthy_config\" {capabilities = [\"read\"]}' | vault policy write rauthy_config_acl_policy -  && export ONETIME_TOKEN=$$(vault token create -policy=rauthy_config_acl_policy -use-limit=1 -orphan=true -renewable=false -ttl=10m | grep -m 1 token | awk '{print $$2}') && echo \"VAULT_TOKEN=$$ONETIME_TOKEN\" > /vault/tokens/.env && cat /vault/tokens/.env"]
    healthcheck:
        test: ["CMD", "vault", "kv", "get", "rauthy_config/config.toml"]
        interval: 30s
        timeout: 10s
        retries: 5

  mailcrab-svc:
    image: marlonb/mailcrab:latest
    ports:
      - "1025:1025"
      - "1080:1080"
    networks:
      - rauthy-test

  rauthy-svc:
    container_name: rauthy-test
    image: ghcr.io/sebadob/rauthy:0.31.0-20250703
    environment:
      - DEV_MODE=true
      #- HTTP_DANGER_UNENCRYPTED=true
      #- HTTP_DANGER_INSECURE=true
      - PUB_URL=${DOCKER_MACHINE_IP}:8443
      #- TLS_CERT=tls/cert-chain.pem
      #- TLS_KEY=tls/key.pem
      - USE_VAULT_CONFIG=true
      - VAULT_ADDR=http://${DOCKER_MACHINE_IP}:8202
      #- VAULT_TOKEN=unsafe
      - VAULT_MOUNT=secret
      - VAULT_PATH=rauthy_config
      - VAULT_CONFIG_KEY=config.toml
      - VAULT_KV_VERSION=2
      - SMTP_URL=${DOCKER_MACHINE_IP}
      - SMTP_PORT=1025
      - SMTP_DANGER_INSECURE=true
    ports:
      - "8443:8443"
    volumes:
      - type: bind
        source: ./.env
        target: /app/.env
    depends_on:
      mailcrab-svc:
        condition: service_started
      dev-vault-svc:
        condition: service_started
      vault-setup-svc:
        condition: service_completed_successfully
    networks:
      - rauthy-test
```

</details>
