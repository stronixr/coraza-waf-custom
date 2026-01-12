# Coraza WAF Fixed - Traefik Plugin

This is a patched version of [coraza-http-wasm](https://github.com/corazawaf/coraza-http-wasm) that fixes the request body handling issue.

## Bug Fixed

**Issue:** When `SecRequestBodyAccess On` is enabled, POST request bodies were consumed during WAF inspection but not restored for downstream handlers, causing:
- HTTP 500 "Internal Server Error"
- `ECONNRESET` errors
- Empty body received by backend services

**Related Issues:**
- https://github.com/jcchavezs/coraza-http-wasm-traefik/issues/8
- https://github.com/jcchavezs/coraza-http-wasm-traefik/issues/15

## The Fix

After WAF inspection, the request body is now written back using `RequestBodyReader()` so downstream handlers receive the original body content.

```go
// After ProcessRequestBody succeeds
if bodyWasRead {
    reader, err := tx.RequestBodyReader()
    if err == nil {
        bodyBytes, _ := io.ReadAll(reader)
        req.Body().Write(bodyBytes)
    }
}
```

## Usage with Traefik

### Option 1: Local Plugin (plugins-local)

1. Create directory structure in Traefik's working directory:
```bash
mkdir -p plugins-local/src/github.com/stronixr/coraza-waf-fixed
```

2. Copy files:
```bash
cp .traefik.yml plugin.wasm plugins-local/src/github.com/stronixr/coraza-waf-fixed/
```

3. Configure Traefik static config:
```yaml
experimental:
  localPlugins:
    coraza:
      moduleName: github.com/stronixr/coraza-waf-fixed
```

### Option 2: GitHub Plugin (after publishing)

1. Push this repo to GitHub with `traefik-plugin` topic

2. Configure Traefik:
```yaml
experimental:
  plugins:
    coraza:
      moduleName: github.com/stronixr/coraza-waf-fixed
      version: v1.0.0
```

## Middleware Configuration

```yaml
apiVersion: traefik.io/v1alpha1
kind: Middleware
metadata:
  name: waf
spec:
  plugin:
    coraza:
      directives:
        - "SecRuleEngine On"
        - "SecRequestBodyAccess On"
        - "SecRequestBodyLimit 10485760"
        - 'SecRule REQUEST_HEADERS:User-Agent "@rx sqlmap" "id:1001,phase:1,deny,status:403"'
```

## Build from Source

```bash
# Requirements: Go 1.22+, TinyGo 0.33+
git clone https://github.com/stronixr/coraza-waf-fixed
cd coraza-waf-fixed
go run mage.go build
```

## Credits

- Original: [corazawaf/coraza-http-wasm](https://github.com/corazawaf/coraza-http-wasm)
- Wrapper: [jcchavezs/coraza-http-wasm-traefik](https://github.com/jcchavezs/coraza-http-wasm-traefik)
- Fix by: Stronixr Team
