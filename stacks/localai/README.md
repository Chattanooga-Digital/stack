# LocalAI

[LocalAI](https://localai.io), an OpenAI-compatible API for models that run on
our own hardware. It starts with no models.

Other stacks reach it over `internal_network`:

```
http://<INSTANCE_NAME>-localai:8080/v1
```

with `LOCALAI_API_KEY` as the key.

## Web UI

Set `LOCALAI_PUBLIC=true` and `LOCALAI_DOMAIN`, then sign in with
`LOCALAI_API_KEY` and install models from the UI. The pages load without a key;
the API behind them does not.

## Downloads

Models and backends download from the internet when installed, through
`traefik_net`. `internal_network` may have no route out.
