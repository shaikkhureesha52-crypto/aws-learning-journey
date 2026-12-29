# SSH Connections

## 1. SSH Connection to Amazon Linux

```bash
ssh -i devops-kp.pem ec2-user@PUBLIC_IP
```

---

## 2. SSH Connection to Ubuntu

```bash
ssh -i devops-kp.pem ubuntu@PUBLIC_IP
```

---

## 3. Set Private Key Permissions

For Linux:

```bash
chmod 400 devops-kp.pem
```

---

## Important Notes

- **SSH Port:** 22
- **Amazon Linux Username:** ec2-user
- **Ubuntu Username:** ubuntu
- **Private Key:** devops-kp.pem
---

# Common SSH Errors
## Permission Denied (publickey)

**Possible reasons:**

- Incorrect private key.
- Incorrect username.
- Public key not authorized on the instance.
## Connection Timed Out

**Possible reasons:**

- Security Group does not allow SSH.
- Incorrect IP address.
- Network connectivity issue.
- Firewall or routing restrictions.

## Unprotected Private Key File

This error occurs when private key file permissions are too open.
```bash
chmod 400 devops-kp.pem
```

