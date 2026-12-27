# SSH Protocol Deep Dive

SSH (Secure Shell) provides encrypted remote login and command execution over TCP port 22. Understanding how SSH works comes down to two phases that execute in strict order on every connection: first establishing an encrypted tunnel, then authenticating the user inside that tunnel.

## 1. The Two Phases of an SSH Connection

| Phase | Purpose | Key Pair Used |
|---|---|---|
| **Phase 1: Encrypted Tunnel & Host Verification** | Negotiate cipher suites, derive a shared session key via Diffie-Hellman, and verify the server's identity against `~/.ssh/known_hosts`. | Server's **host key pair** (`/etc/ssh/ssh_host_*`) |
| **Phase 2: User Authentication** | Prove your identity to the server inside the already-encrypted channel (public key challenge-response or password). | Your **user key pair** (`~/.ssh/id_ed25519`) |

Phase 1 always completes before Phase 2 starts. Credentials and private key signatures never travel in plaintext.

### Phase 1: Building the Encrypted Tunnel

1. The client opens a TCP connection to port 22.
2. Client and server negotiate cryptographic algorithms (key exchange, cipher, MAC).
3. Both sides derive an identical ephemeral session key using **Diffie-Hellman** (such as `curve25519-sha256`) without transmitting the session key over the network.
4. The server presents its public **host key**; the client checks its fingerprint against `~/.ssh/known_hosts`.

### Phase 2: Public Key Authentication (Challenge-Response)

1. The server looks up your public key in `~/.ssh/authorized_keys`.
2. The server generates a random challenge and sends it to the client.
3. Your client signs the challenge locally using your **private key** (`~/.ssh/id_ed25519`).
4. The server verifies the signature using your stored **public key**. If valid, access is granted.

```text
CLIENT                                     SERVER
------                                     ------
ssh user@host  ------------------------->  Checks ~/.ssh/authorized_keys
               <--- random challenge ----  Sends nonce to prove key ownership
Signs locally with private key
               ------- signature ------->  Verifies with public key -> Access granted
```

> [!IMPORTANT]
> Your private key never leaves your local machine, not even inside the encrypted SSH tunnel.

---

## 2. Files Inside `~/.ssh/`

| File | Lives On | Purpose |
|---|---|---|
| `id_ed25519` | Client only | Your private key (signs authentication challenges) |
| `id_ed25519.pub` | Client + target servers | Your public key (copied to servers' `authorized_keys`) |
| `authorized_keys` | Target server | Public keys permitted to log into that Linux account |
| `known_hosts` | Client | Trusted host key fingerprints of servers you previously connected to |
| `config` | Client | Host aliases, default usernames, key paths, and `ProxyJump` rules |

Core rule:
- `id_ed25519` + `id_ed25519.pub` are used to **SSH out** to other servers.
- `authorized_keys` controls who can **SSH in** to the current server.

### `authorized_keys` Line Format

```text
ssh-ed25519 AAAAC3NzaC1lZDI1NTE5AAAA... user@workstation
```

Each line contains three space-separated fields: key type (`ssh-ed25519`), base64 public key material, and an optional comment (ignored by SSH, used only as a human label).

---

## 3. One Private Key for Many Servers

You do not need a separate private key per server. Generate **one** Ed25519 key pair on your workstation and distribute the **public** key to every server you access:

```bash
ssh-keygen -t ed25519 -C "user@workstation"
ssh-copy-id user@server-ip
ssh user@server-ip
```

### Self-Managed Keys vs. AWS EC2 `.pem` Keys

The underlying SSH protocol is identical; only who generates the key pair differs:

- **Self-managed:** You run `ssh-keygen` locally and copy `~/.ssh/id_ed25519.pub` to the server. SSH automatically checks `~/.ssh/id_ed25519`, `~/.ssh/id_ecdsa`, and `~/.ssh/id_rsa`, so `-i` is not needed.
- **AWS EC2 generated `.pem`:** AWS generates a key pair on your behalf, injects the public key into the EC2 instance's `authorized_keys`, and lets you download the private key once as a `.pem` file. Because the `.pem` sits outside default paths, you pass `-i`:
  ```bash
  chmod 400 ~/.ssh/my-key.pem
  ssh -i ~/.ssh/my-key.pem ec2-user@ec2-ip
  ```

> [!TIP]
> You can import your own existing public key into AWS instead of managing `.pem` files:
> ```bash
> aws ec2 import-key-pair \
>   --key-name "workstation-ed25519" \
>   --public-key-material fileb://~/.ssh/id_ed25519.pub
> ```

---

## 4. Strict File Permissions

OpenSSH enforces strict permissions and refuses to use private keys readable by other users (`WARNING: UNPROTECTED PRIVATE KEY FILE!`):

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
```

---

## 5. Common Errors

### `Permission denied (publickey)`
**Cause:** Your public key is missing from the server's `authorized_keys`, file permissions on the server fail `StrictModes`, or the client did not offer the right private key.
**Fix:** Run `ssh -v user@server-ip` to inspect which keys are offered and verify `~/.ssh/authorized_keys` permissions (`600`) and ownership on the server.

### `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!`
**Cause:** The server's host key changed (common after rebuilding an EC2/VM at the same IP, or a potential MITM attack).
**Fix:** Confirm the rebuild is legitimate, then remove the stale fingerprint and reconnect:
```bash
ssh-keygen -R server-ip
ssh user@server-ip
```

## Related

- [SSH and Remote Access](../linux/14-ssh-and-remote-access/README.md): Client config, `ProxyJump`, tunnels, `sshd` hardening, and troubleshooting ladder
