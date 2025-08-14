# macOS Port Redirection & Loopback Setup 

### **Introduction**

This guide helps you set up **port redirection** (also known as port forwarding) or **loopback** on your system.

---

### **Why Would We Need Port Redirection?**

Port redirection allows you to forward incoming traffic on one port to another port or address.
It’s especially useful when:

1. **Service Port Change** – You have a service running on a different port but want to make it accessible from the default one.

   * *Example:* Redirecting port `80` (HTTP) to port `8080` where your web app runs.

2. **Local Testing** – You’re developing locally but want your service to behave as if it’s running on a production port.

3. **Avoiding Firewall Restrictions** – If your network blocks certain ports, you can redirect traffic to an allowed port.

4. **Container or VM Access** – Redirect external traffic to ports of a Docker container or a virtual machine without modifying the container/VM configuration.

5. **Security & Isolation** – Hide actual service ports behind different public-facing ports.

**Benefit:**

* Gives flexibility without changing the application configuration.
* Makes services accessible without restarting them on a new port.
* Simplifies working with default or restricted ports.

## **1. Enable and configure PF(packet filter) redirection**


Edit the PF configuration file:

```bash
sudo nano /etc/pf.conf
```

Add a custom anchor for your rules:

```pf
rdr-anchor "custom-redirect"
load anchor "custom-redirect" from "/etc/pf.anchors/custom-redirect"
```

**Example (this is what i did):**

```pf
rdr-anchor "ngkore-redirect"
load anchor "ngkore-redirect" from "/etc/pf.anchors/ngkore-redirect"
```

---

## **2. Create your redirection rules**

Create a new file for your rules:

```bash
sudo nano /etc/pf.anchors/custom-redirect
```

Add rules like:

```pf
rdr pass on lo0 inet proto tcp from any to <DOMAIN_OR_IP> port 80  -> 127.0.0.1 port <LOCAL_PORT>
rdr pass on lo0 inet proto tcp from any to <DOMAIN_OR_IP> port 443 -> 127.0.0.1 port <LOCAL_PORT>
```

**Example**

```pf
rdr pass on lo0 inet proto tcp from any to 185.199.111.153 port 80  -> 127.0.0.1 port 5000
rdr pass on lo0 inet proto tcp from any to 185.199.111.153 port 443 -> 127.0.0.1 port 5000
```

---

## **3. Load and apply rules**


```bash
sudo pfctl -f /etc/pf.conf
sudo pfctl -e
```

**Example**

```bash
sudo pfctl -f /etc/pf.conf
# Output warned about ALTQ not being supported (expected)
sudo pfctl -e
# PF was enabled without syntax errors
```

---

## **4. Now Test the redirection**


Use `curl` to verify:

```bash
curl -v http://<DOMAIN>
```

**Example**

```bash
curl -v http://ngkore.com
# Connected to 127.0.0.1:80 and forwarded to local port 5000
```

---

## **5. Common issues you might face**

| Issue                                     | Cause                                                       | Solution                                                                                       |
| ----------------------------------------- | ----------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| **"Rules must be in order" syntax error** | PF rules in `/etc/pf.conf` were placed in the wrong section | Ensure anchor lines are after the default `com.apple/*` anchors but before any filtering rules |
| **ALTQ warning**                          | ALTQ not compiled in kernel                                 | Ignore — not needed for redirection                                                            |
| **Browser shows HTTP 403**                | Local service on port 80 rejected request                   | Ensure your redirect points to the correct local port and service                              |
| **Ping doesn’t redirect**                 | PF works only for TCP/UDP, not ICMP                         | Only HTTP/HTTPS/TCP connections can be redirected                                              |

---

## **6. Disabling the rules**


```bash
sudo pfctl -d
```

Or remove your custom anchor lines from `/etc/pf.conf` and reload.

**Example:**

```bash
sudo pfctl -d
# PF disabled, normal DNS resolution restored
```

---
> On Windows, you’ll need to use `netsh` or a firewall rule . 


