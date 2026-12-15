# Google Authenticator migration decoder

![Logo](images/otpauth.png)

Convert [Google Authenticator](https://play.google.com/store/apps/details?id=com.google.android.apps.authenticator2) `otpauth-migration://offline?data=...`
[transfer links](https://github.com/google/google-authenticator-android/issues/118)
to plain [otpauth links](https://github.com/google/google-authenticator/wiki/Key-Uri-Format).

## Usage

* Navigate to ⋮ → Transfer accounts → Export accounts.
* Extract migration link from QR-code using your preferred software.
* Pass link to `otpauth` tool.

### Flags

```
  -dump
    	dump as prototext
  -eval
    	evaluate otps
  -http string
    	serve http (e.g. localhost:6060)
  -info
    	display batch info
  -link string
    	migration link (required)
  -qr
    	generate QR-codes (optauth://)
  -rev
    	reverse QR-code (otpauth-migration://)
  -workdir string
    	working directory
```

## Example

```
go install github.com/dim13/otpauth@latest
```

Or get latest binary [release](https://github.com/dim13/otpauth/releases/latest).

### Usage

```
~/go/bin/otpauth -link "otpauth-migration://offline?data=CjEKCkhlbGxvId6tvu8SGEV4YW1wbGU6YWxpY2VAZ29vZ2xlLmNvbRoHRXhhbXBsZTAC"
```

Will output:

```
otpauth://totp/Example:alice@google.com?issuer=Example&secret=JBSWY3DPEHPK3PXP
```

### QR-Codes

```
~/go/bin/otpauth -qr -link "otpauth-migration://offline?data=CjEKCkhlbGxvId6tvu8SGEV4YW1wbGU6YWxpY2VAZ29vZ2xlLmNvbRoHRXhhbXBsZTAC"
# view and scan *.png in current working directory
```

Will generate:

![Example](images/example.png)

### Serve http
```
~/go/bin/otpauth -http=localhost:6060 -link "otpauth-migration://offline?data=CjEKCkhlbGxvId6tvu8SGEV4YW1wbGU6YWxpY2VAZ29vZ2xlLmNvbRoHRXhhbXBsZTAC"
```

Navigate to http://localhost:6060/

## Run as Docker container
```
docker run --rm -p 6060:6060 -v $(pwd)/workdir:/app/workdir \
    ghcr.io/dim13/otpauth:latest \
    -workdir /app/workdir -http :6060 \
    -link "otpauth-migration://offline?data=CjEKCkhlbGxvId6tvu8SGEV4YW1wbGU6YWxpY2VAZ29vZ2xlLmNvbRoHRXhhbXBsZTAC"
```

```
-p 6060:6060
Map the host 6060 to the containr 6060

-v $(pwd)/workdir:/app/workdir
Map the host dir to the containr dir
```
Navigate to http://localhost:6060/

### Run as Docker Compose project

Prepare an empty directory. Create `.env` inside it.

```sh
# required: copy paste your "otpauth-migration" string
OTPAUTH_MIGRATION="otpauth-migration://offline?data=CjwKCt2..."

# optional: if the port 6060 is somehow already occupied
OTPAUTH_PORT=6060
```

Create `docker-compose.yaml` next to the `.env`.

```yaml
volumes:
  workdir:
services:
  app:
    container_name: otpauth
    image: ghcr.io/dim13/otpauth:latest
    volumes:
      - workdir:/workdir
    working_dir: /workdir
    entrypoint: "/app/otpauth -http :6060 -workdir /workdir -link ${OTPAUTH_MIGRATION}"
    ports:
      - ${OTPAUTH_PORT:-6060}:6060
```

Run the project inside the directory. Navigate to `http://localhost:(your OTPAUTH_PORT)`

```sh
docker compose up -d
```

## Related projects

See also https://github.com/dim13/2fa for a simple CLI 2FA evaluator.
