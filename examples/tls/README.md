# Cluster with TLS

**1. Set the licence token**

```bash
export LICENSE_TOKEN=eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE4MjU1ODE2NzIsImZyZWUiOnRydWV9.1RW9Q3JyAtc_DiwtAnZA0gfRYWfHTIRusQ57XR3TV_U
```

**2. Generate test certificates**

```bash
make certs
```

**3. Launch**

Binary:

```bash
curl -LO https://github.com/casper-vdb/casper/releases/download/v0.2.1/casper-x86_64-unknown-linux-gnu.tar.gz
```

```bash
tar -xzf casper-x86_64-unknown-linux-gnu.tar.gz
```

Linux ARM: `casper-aarch64-unknown-linux-gnu.tar.gz`, macOS ARM: `casper-aarch64-apple-darwin.tar.gz`.

Run each node in its own terminal with the token set, node1 first:

```bash
make node1
```

```bash
make node2
```

```bash
make node3
```

Or Docker:

```bash
docker compose up -d
```

**4. Check**

```bash
make status
```

**5. Clean up**

Binary: stop the nodes with Ctrl+C, then

```bash
make clean
```

Docker:

```bash
docker compose down -v
```
