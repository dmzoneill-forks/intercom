Intercom for Pi
===============

A set of high level APIs for controlling a intercom system.

## Dependencies

* erlang-ale: https://github.com/fhunleth/erlang_ale
* elli: https://github.com/knutin/elli
* etest: https://github.com/wooga/etest

## Security

All door lock/unlock API endpoints require authentication via API key.

### Generating an API Key

Generate a secure random API key:
```bash
openssl rand -hex 32
```

### Configuration

Set the API key in `rel/files/sys.config`:
```erlang
{intercom, [
    {api_key, <<"your_generated_key_here">>}
]}
```

### API Usage

All lock/unlock requests must include the `X-API-Key` header:
```bash
curl -X POST http://localhost:3000/intercom/1.0/door/unlock \
  -H "X-API-Key: your_generated_key_here" \
  -d "timeout=5000"
```

Requests without a valid API key will return `401 Unauthorized`
