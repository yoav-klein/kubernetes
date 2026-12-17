# Secrets
---

We create a simple Secret with a single key-value pair: `secret-file: dmFsdWUtMg0KDQo=`

Then we use it in several ways:
1. We mount the secret as a volume to the `/etc/secret-volume` directory. Each key-value pair is created as a file. The value is base64-decoded
2. We mount the secret's subpath `secret-file` to a file `/etc/secrets/my-secret.txt`.
3. We project it as an environment variable.

In all ways, the value is base64-decoded.
