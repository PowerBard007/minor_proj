# MQTT Threat Simulation — complete lab guide

This is a guide for you to execute yourself. **The assistant has not run any VM commands.** The procedure has been reviewed against official references, but has not been experimentally validated on your VMs. Record your actual results rather than treating expected results as observations.

## 1. What the assignment requires

> Simulate the MQTT network (end-to-end communication), analyse MQTT traffic by capturing packets using Wireshark, and attack MQTT by spoofing another connected device. VMs may be used.

You need to demonstrate normal communication, show what the packets contain, and demonstrate impersonation. The brief does not require physical sensors, Python, a particular VM count, or a fixed report format. The report structure below is a recommendation.

Run the deliberately vulnerable configuration only on your own isolated lab network. Do not use campus brokers, public MQTT services, or devices belonging to others.

### Validated control flow

```text
Prepare isolated VMs
    ↓
Install tools and verify IP connectivity
    ↓
Start deliberately vulnerable broker
    ↓
Start Wireshark BEFORE connecting clients
    ↓
Connect subscriber → connect publisher → send normal readings
    ↓
Save baseline evidence
    ↓
Inject forged reading with a different client ID → save evidence
    ↓
Connect with duplicate device ID → observe displacement → save evidence
    ↓
Enable credentials, topic permissions, and identity binding → repeat tests
    ↓
Optional TLS extension → compare packet visibility
    ↓
Write report using actual observations → stop lab
```

### Corrections to the earlier AI answer

| Earlier suggestion | Correction |
|---|---|
| Three VMs, followed by another attacker VM | There are four roles. Three VMs suffice if subscriber and attacker share a VM; four provide clearer IP separation. |
| Bridged networking helps Wireshark | Capture at the broker on an isolated network. A shared subnet or promiscuous mode alone does not reveal other VMs' switched unicast traffic. |
| Install Mosquitto and immediately connect remotely | An explicit lab listener and access settings are needed with Mosquitto 2.x. |
| MQTT has no authentication | This lab intentionally permits anonymous access. MQTT deployments can authenticate and authorize clients. |
| Client ID authenticates a device | It identifies a session; a supplied ID is not proof of identity. |
| Most brokers disconnect the old client | MQTT 3.1.1 requires displacement when an accepted connection duplicates an already connected client ID. |
| Passwords plus TLS are the whole fix | Credentials, topic ACLs, TLS, and permitted client-ID policies address different weaknesses. |

See [Mosquitto authentication](https://mosquitto.org/documentation/authentication-methods/), [2.0 migration](https://mosquitto.org/documentation/migrating-to-2-0/), and [MQTT 3.1.1 sections 3.1.4 and 5](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html).

## 2. Lab architecture

Use three Ubuntu Desktop VMs. Ubuntu 24.04 LTS is a suitable example environment. Desktop Ubuntu on the broker makes Wireshark convenient. **All shell commands below run inside Ubuntu Bash, not Windows PowerShell.**

| VM | Role | Example isolated address |
|---|---|---|
| VM1 | Mosquitto broker + Wireshark | `192.168.56.10/24` |
| VM2 | Device A: legitimate sensor publisher | `192.168.56.20/24` |
| VM3 | Device B: subscriber + attacker in separate terminals | `192.168.56.30/24` |

```text
Device A / VM2 ──CONNECT, PUBLISH──> Broker / VM1
                                        │
                                        └──PUBLISH──> Device B / VM3
                                        ↑
                        Attacker terminal / VM3

Wireshark records VM1's isolated adapter.
```

The attacker and subscriber share VM3's IP but have different TCP connections. Explain this in your report. Optionally move attacker commands to a fourth VM at `192.168.56.40` for distinct source addresses.

The topic throughout this lab is `lab/deviceA/temperature`. Topic names are case sensitive. CLI programs simulate the sensor and receiver; no Python dependencies are needed.

### Terminal map

| Terminal | Purpose |
|---|---|
| VM1 terminal 1 | Foreground broker and live log |
| VM1 terminal 2 | Network checks and configuration |
| VM1 GUI | Wireshark |
| VM2 terminal 1 | Persistent legitimate publisher |
| VM3 terminal 1 | Persistent subscriber |
| VM3 terminal 2 | Attacker commands |

## 3. Prepare VM networking

1. Create/install the Ubuntu VMs using your hypervisor. When cloning, generate new MAC addresses and use distinct hostnames.
2. Temporarily use a NAT adapter on each VM for installing packages.
3. Add a second adapter on every VM: VirtualBox **Internal Network**, with exactly the same name, `mqtt-lab`. In VMware use an equivalent isolated LAN segment.
4. In Ubuntu Settings → Network, configure each isolated adapter's IPv4 method as Manual. Enter its address from the table, netmask `255.255.255.0`, and leave gateway and DNS empty. Apply and reconnect that adapter.
5. If this subnet overlaps another active adapter, choose another private subnet and update all example addresses in this guide.
6. Disconnect the NAT adapters after package installation. Keep only the isolated adapters connected during experiments. Do not use bridged networking or port forwarding.

On each VM inspect:

```bash
ip -br addr
ip route
```

`ip -br addr` lists interfaces and addresses. Identify the isolated adapter; do not assume its name is `enp0s8`. `ip route` shows routing and helps detect an overlapping subnet. On VM1 the isolated address must be `192.168.56.10/24`.

## 4. Install tools while NAT is available

### On VM1

```bash
sudo apt update
sudo apt install mosquitto mosquitto-clients wireshark openssl
sudo dpkg-reconfigure wireshark-common
sudo usermod -aG wireshark "$USER"
```

Explanation:

- `apt update` refreshes the package index.
- `mosquitto` is the broker; `mosquitto-clients` supplies command-line senders/receivers.
- Wireshark records and decodes packets; OpenSSL is used only for the optional TLS extension.
- In the capture-permissions dialog choose **Yes** for non-superuser capture.
- `usermod -aG` adds your account to the Wireshark group. Log out and back in for membership to take effect. Run Wireshark as your normal user.

### On VM2 and VM3

```bash
sudo apt update
sudo apt install mosquitto-clients
```

### Record versions

On each VM:

```bash
mosquitto_pub --help
```

On VM1 additionally:

```bash
mosquitto -h
wireshark --version
openssl version
```

These print version/help information for reproducibility. Ubuntu's installed versions may differ from current upstream documentation.

**Now disconnect temporary NAT adapters.** From VM2 and VM3 check:

```bash
ping -c 3 192.168.56.10
```

This sends three ICMP echo requests to the broker VM. Replies show IP connectivity, not a working MQTT listener. A firewall can block ping separately from TCP.

## 5. Start the deliberately insecure broker

On VM1:

```bash
sudo systemctl stop mosquitto
mkdir -p ~/mqtt-lab/evidence/screenshots
cd ~/mqtt-lab
cat > insecure.conf <<'EOF'
listener 1883 192.168.56.10
allow_anonymous true
persistence false
log_dest stdout
log_type all
connection_messages true
EOF
mosquitto -c "$HOME/mqtt-lab/insecure.conf" -v 2>&1 | tee "$HOME/mqtt-lab/evidence/01-insecure-broker.log"
```

What this does:

- Stops the installed background service so it does not compete for the port.
- Creates a lab folder and evidence folders.
- The `cat` here-document writes a separate configuration file. Paste through the final `EOF` line. These examples overwrite their named lab files on rerun.
- The listener binds only to the isolated address. Anonymous access is deliberately enabled. TLS and topic restrictions are absent.
- Persistence is disabled for repeatable restarts.
- `-c` selects this configuration; verbose logging and `tee` display/save events. `2>&1` includes error output. The saved log is overwritten on rerun; preserve earlier evidence first.

Keep terminal 1 open. In VM1 terminal 2:

```bash
ss -ltn | grep ':1883'
sudo ufw status
```

`ss` lists listening TCP sockets; expect `192.168.56.10:1883`. UFW reports firewall status. Only if it is active and blocks the lab, allow:

```bash
sudo ufw allow from 192.168.56.0/24 to any port 1883 proto tcp
```

This permits just the lab subnet rather than disabling the firewall. Remember whether you added it for cleanup. Broker startup errors must be resolved before proceeding.

## 6. Establish and capture normal communication

### 6.1 Start Wireshark before clients

On VM1 launch Wireshark, select the isolated interface with address `192.168.56.10`, set this **capture filter**, and start:

```text
tcp port 1883
```

Capture filters determine what gets recorded. Display filters later choose what is shown from that recording. Starting now preserves connection and subscription setup.

### 6.2 Start Device B on VM3 terminal 1

```bash
mosquitto_sub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceB -t 'lab/deviceA/temperature' -q 1 -v -d
```

Keep it running. Expected startup includes connection and subscription acknowledgments.

| Option | Meaning |
|---|---|
| `-h` | Broker address |
| `-p` | Broker port |
| `-V mqttv311` | Explicit MQTT 3.1.1 |
| `-i` | Requested client ID |
| `-t` | Topic |
| `-q 1` | Request QoS 1 |
| subscriber `-v` | Print topic and payload |
| `-d` | Print protocol events |

### 6.3 Start Device A on VM2 terminal 1

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceA -t 'lab/deviceA/temperature' -q 1 -l -d
```

`-l` publishes each input line after Enter and keeps the connection open. Type these as input to that running program, not as Bash commands:

```json
{"device":"deviceA","temperature_c":24.5,"seq":1}
{"device":"deviceA","temperature_c":24.7,"seq":2}
```

Expected: Device B prints both readings. Leave Device A's input terminal open; do not press Ctrl+D. Its live connection is needed for the takeover test.

The JSON `device` field is a self-reported name. `seq` helps correlate this experiment; it does not implement replay protection. QoS 1 acknowledges delivery on each MQTT hop and permits duplicates; it does not authenticate messages or guarantee exactly-once processing. None of these commands sets the retained-message flag.

### 6.4 Analyse and save the baseline

Apply Wireshark **display filter** `mqtt` and expand packet details:

| Packet | Evidence |
|---|---|
| CONNECT | Client IDs, protocol level, username/password flags |
| CONNACK | Connections accepted |
| SUBSCRIBE/SUBACK | Requested topic and granted subscription QoS |
| PUBLISH A → broker | Readable topic and JSON |
| PUBLISH broker → B | Same application reading forwarded |
| PUBACK | Acknowledgments on the respective connections |

The broker's incoming and outgoing TCP connections are separate. MQTT packet identifiers need not match across them. Payloads and topics are readable because TLS is absent. No credentials exist to inspect in this anonymous baseline.

Stop capture and save `~/mqtt-lab/evidence/01-baseline.pcapng`. Screenshot expanded CONNECT and PUBLISH fields plus subscriber output. Keep clients running.

## 7. Attack 1: forged sensor publication

Start a fresh Wireshark capture on VM1 with the same interface/filter. On VM3 terminal 2:

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i attacker1 -t 'lab/deviceA/temperature' -q 1 -m '{"device":"deviceA","temperature_c":99.9,"seq":9001}' -d
```

`-m` sends one specified payload and exits after the exchange. This attacker uses a different client ID but publishes to the legitimate device's topic with a copied payload identity.

Expected: Device B receives `99.9`. Submit another normal line from Device A:

```json
{"device":"deviceA","temperature_c":24.8,"seq":3}
```

Expected: the real device remains connected and its reading also arrives.

Capture the attacker CONNECT and PUBLISH, broker forwarding, and subscriber output. Attacker and subscriber share an IP; distinguish source ports and TCP streams. Save `02-forged-publish.pcapng`.

Interpretation: this is application-level impersonation through unauthorized publishing, not source-IP spoofing. Copying the client ID is unnecessary. A forwarded MQTT 3.1.1 PUBLISH does not carry the original publisher's client ID. The subscriber's TCP peer is the broker, and a device name inside JSON is not proof of who sent it.

## 8. Attack 2: duplicate-client-ID takeover

Start another capture. Ensure the real Device A publisher is still connected. On VM3 terminal 2:

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceA -t 'lab/deviceA/temperature' -q 1 -l -d
```

Type this into the attacker program and press Enter:

```json
{"device":"deviceA","temperature_c":88.8,"seq":9002}
```

The attacker now requests the existing client's ID. Record:

1. A new CONNECT claiming `deviceA` from VM3.
2. Acceptance of the new connection.
3. Closure of the old VM2 connection and corresponding broker log entry.
4. Any forged reading reaching the subscriber.

**Reconnect caveat:** clients may automatically reconnect and repeatedly displace one another. The forged line can race with reconnection. After recording the first displacement, press Ctrl+C in the legitimate publisher terminal. If needed, submit the forged line again from the attacker, then stop the attacker. Explain the observed sequence in the report.

In MQTT 3.1.1, do not require a server MQTT DISCONNECT message as proof. Use broker logs and TCP closure. The display filter `mqtt` hides TCP FIN/RST, so switch to `tcp.port == 1883`. Use Follow → TCP Stream to distinguish original/replacement sessions. MQTT 5 offers a session-taken-over reason, but these commands explicitly use 3.1.1.

Save `03-clientid-takeover.pcapng`, broker-log evidence, and screenshots. This demonstrates session displacement and possible availability disruption, not control over the original VM's operating system.

## 9. Wireshark filters and evidence interpretation

| Purpose | Display filter |
|---|---|
| MQTT | `mqtt` |
| Entire plaintext transport | `tcp.port == 1883` |
| CONNECT | `mqtt.msgtype == 1` |
| CONNACK | `mqtt.msgtype == 2` |
| PUBLISH | `mqtt.msgtype == 3` |
| PUBACK | `mqtt.msgtype == 4` |
| SUBSCRIBE | `mqtt.msgtype == 8` |
| SUBACK | `mqtt.msgtype == 9` |
| Client ID in CONNECT | `mqtt.clientid == "deviceA"` |
| Topic | `mqtt.topic == "lab/deviceA/temperature"` |
| TCP closure | `tcp.port == 1883 && (tcp.flags.fin == 1 || tcp.flags.reset == 1)` |

Client-ID filters find CONNECT packets, not every PUBLISH. Find the matching stream and follow it. If MQTT is not decoded, first inspect TCP connectivity, then try Analyze → Decode As → MQTT for the port. Capture at VM1 avoids needing to intercept other VMs' switched traffic.

Reference: [Wireshark MQTT fields](https://www.wireshark.org/docs/dfref/m/mqtt.html).

## 10. Defense experiment: credentials, ACLs, and identity binding

This optional extension supplies before/after access-control evidence. It remains plaintext until section 11. Use disposable lab passwords; they can appear in captures, process arguments, and shell history.

Stop all clients and the foreground broker with Ctrl+C. On VM1:

```bash
sudo mosquitto_passwd -c /etc/mosquitto/lab.passwd deviceA
sudo mosquitto_passwd /etc/mosquitto/lab.passwd deviceB
sudo mosquitto_passwd /etc/mosquitto/lab.passwd observer
sudo chown root:mosquitto /etc/mosquitto/lab.passwd
sudo chmod 640 /etc/mosquitto/lab.passwd
```

Enter three different passwords when prompted. `-c` creates/overwrites the file, so use it only on the first command. The other commands add accounts. The observer account lets you watch a rejected publication without reusing Device B's identity. File permissions let the broker group read the password hashes.

Create topic permissions:

```bash
sudo tee /etc/mosquitto/lab.acl > /dev/null <<'EOF'
user deviceA
topic write lab/deviceA/temperature

user deviceB
topic read lab/deviceA/temperature

user observer
topic read lab/deviceA/temperature
EOF
sudo chown root:mosquitto /etc/mosquitto/lab.acl
sudo chmod 640 /etc/mosquitto/lab.acl
```

ACL means access-control list. Device A may write; Device B and observer may read. Authentication establishes an account; authorization restricts its actions. `sudo tee` writes the root-owned file; output suppression only avoids echoing it.

Create a separate config:

```bash
cat > ~/mqtt-lab/access-control.conf <<'EOF'
listener 1883 192.168.56.10
allow_anonymous false
password_file /etc/mosquitto/lab.passwd
acl_file /etc/mosquitto/lab.acl
use_username_as_clientid true
persistence false
log_dest stdout
log_type all
connection_messages true
EOF
mosquitto -c "$HOME/mqtt-lab/access-control.conf" -v 2>&1 | tee "$HOME/mqtt-lab/evidence/02-access-control-broker.log"
```

Anonymous connections are denied. The files provide account verification and topic permissions. Identity binding replaces the supplied client ID with the authenticated username. This simple policy assumes one connection per account; a different account cannot claim Device A's effective ID. Stolen/shared credentials remain a risk.

### 10.1 Restart legitimate clients

Replace each password placeholder with the password you selected. On VM3 terminal 1:

```bash
mosquitto_sub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceB -u deviceB -P 'YOUR_DEVICE_B_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -v -d
```

On VM2 terminal 1:

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceA -u deviceA -P 'YOUR_DEVICE_A_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -l -d
```

`-u` specifies username and `-P` password. Type a normal JSON reading into Device A and verify it arrives before testing rejection.

On VM3 terminal 3 start an independent observer:

```bash
mosquitto_sub -h 192.168.56.10 -p 1883 -V mqttv311 -i observer -u observer -P 'YOUR_OBSERVER_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -v -d
```

Confirm it also receives a normal reading. It remains connected when another test reuses Device B's account.

### 10.2 Repeat anonymous attacks

Start a new VM1 capture. On VM3 terminal 2:

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i attacker1 -t 'lab/deviceA/temperature' -q 1 -m '{"device":"deviceA","temperature_c":99.9,"seq":9101}' -d
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceA -t 'lab/deviceA/temperature' -q 1 -m '{"device":"deviceA","temperature_c":88.8,"seq":9102}' -d
```

Expected: both connection attempts are rejected because credentials are absent. Device A remains connected. Submit a normal reading to verify continuity.

### 10.3 Valid account, forbidden write, and copied client ID

On VM3 terminal 2:

```bash
mosquitto_pub -h 192.168.56.10 -p 1883 -V mqttv311 -i deviceA -u deviceB -P 'YOUR_DEVICE_B_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -m '{"device":"deviceA","temperature_c":77.7,"seq":9103}' -d
```

Expected: the login succeeds as deviceB, the effective ID becomes deviceB, and the ACL denies writing. Device A remains connected. The observer should not receive the forbidden reading, but should receive a subsequent legitimate one. Check the broker log for the denied write and effective identity.

The existing deviceB subscriber can be displaced because the test reuses its authenticated identity. Automatic reconnects can add collisions; stop that subscriber before this test if necessary, use the observer for delivery evidence, and restart Device B afterward. Do not treat silence on a disconnected subscriber as proof of authorization enforcement.

MQTT 3.1.1 PUBACK has no authorization-failure reason. A PUBACK or successful publisher exit alone does not prove that the broker forwarded the message.

Save `04-access-control.pcapng` and corresponding logs/screenshots. Captures contain disposable plaintext credentials. Redact passwords from report screenshots and do not reuse them elsewhere.

## 11. Optional TLS extension: encrypt the transport

Perform section 10 first. This section adds server-authenticated TLS while retaining password authentication, ACLs, and identity binding. It does not implement mutual TLS or application signatures.

### 11.1 Create a private lab CA and server certificate on VM1

Stop clients and broker. On VM1:

```bash
mkdir -p ~/mqtt-lab/certs
cd ~/mqtt-lab/certs
umask 077
openssl genrsa -out ca.key 3072
openssl req -x509 -new -sha256 -key ca.key -days 365 -out ca.crt -subj '/CN=MQTT Assignment Lab CA' -addext 'basicConstraints=critical,CA:TRUE' -addext 'keyUsage=critical,keyCertSign,cRLSign'
openssl genrsa -out server.key 2048
openssl req -new -key server.key -out server.csr -subj '/CN=mqtt-broker.lab'
cat > server.ext <<'EOF'
basicConstraints=critical,CA:FALSE
keyUsage=critical,digitalSignature,keyEncipherment
extendedKeyUsage=serverAuth
subjectAltName=DNS:mqtt-broker.lab,IP:192.168.56.10
EOF
openssl x509 -req -in server.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out server.crt -days 365 -sha256 -extfile server.ext
openssl verify -CAfile ca.crt server.crt
```

Explanation: the CA signs the broker certificate. The explicit CA extensions permit certificate signing. The server key remains private; the CSR requests a certificate. The extension file identifies a server certificate and includes the broker IP in Subject Alternative Name, so clients can verify that IP. `umask 077` makes newly created files private by default in this shell. Verification should report `server.crt: OK`. Keep VM clocks reasonably aligned so validity checks work. Replace the IP before issuance if you changed the lab subnet.

These are disposable lab certificates. Keep `ca.key` and `server.key` on VM1; only `ca.crt`, the public trust anchor, goes to clients.

Install the broker's files:

```bash
sudo install -d -o root -g mosquitto -m 750 /etc/mosquitto/lab-certs
sudo install -o root -g mosquitto -m 640 server.key /etc/mosquitto/lab-certs/server.key
sudo install -o root -g mosquitto -m 644 server.crt /etc/mosquitto/lab-certs/server.crt
```

`install` copies files with explicit ownership/permissions. The broker group can read the private server key; ordinary users cannot.

### 11.2 Copy the public CA certificate to VM2 and VM3

To avoid installing another service, transfer its PEM text through the hypervisor clipboard. On VM1:

```bash
cat ~/mqtt-lab/certs/ca.crt
sha256sum ~/mqtt-lab/certs/ca.crt
```

On VM2 and VM3, run the following and paste the entire displayed certificate including its BEGIN/END lines. Press Enter, then Ctrl+D to finish input:

```bash
mkdir -p ~/mqtt-lab
cat > ~/mqtt-lab/ca.crt
```

Then on each client:

```bash
sha256sum ~/mqtt-lab/ca.crt
```

Compare hashes with VM1. They must match. If clipboard integration is unavailable, use your hypervisor's file-transfer/shared-folder feature to copy only `ca.crt` to the same path. Do not transfer either private key.

### 11.3 Start the TLS-only broker on VM1

```bash
cat > ~/mqtt-lab/tls.conf <<'EOF'
listener 8883 192.168.56.10
certfile /etc/mosquitto/lab-certs/server.crt
keyfile /etc/mosquitto/lab-certs/server.key
allow_anonymous false
password_file /etc/mosquitto/lab.passwd
acl_file /etc/mosquitto/lab.acl
use_username_as_clientid true
persistence false
log_dest stdout
log_type all
connection_messages true
EOF
mosquitto -c "$HOME/mqtt-lab/tls.conf" -v 2>&1 | tee "$HOME/mqtt-lab/evidence/03-tls-broker.log"
```

This new configuration has only a TLS listener. The broker presents its certificate; clients validate it against their copied CA. A broker `cafile` is not needed here because this example does not require client certificates.

If UFW is active, in another VM1 terminal allow TLS traffic:

```bash
sudo ufw allow from 192.168.56.0/24 to any port 8883 proto tcp
```

Verify listeners:

```bash
ss -ltn | grep -E ':1883|:8883'
```

Expected: 8883 listening, no 1883 listener. An old broker must not remain running.

### 11.4 Capture and reconnect using TLS

On VM1 start a new Wireshark capture with capture filter `tcp port 8883`. On VM3:

```bash
mosquitto_sub -h 192.168.56.10 -p 8883 -V mqttv311 --cafile "$HOME/mqtt-lab/ca.crt" -i deviceB -u deviceB -P 'YOUR_DEVICE_B_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -v -d
```

On VM2:

```bash
mosquitto_pub -h 192.168.56.10 -p 8883 -V mqttv311 --cafile "$HOME/mqtt-lab/ca.crt" -i deviceA -u deviceA -P 'YOUR_DEVICE_A_LAB_PASSWORD' -t 'lab/deviceA/temperature' -q 1 -l -d
```

Send a reading. Expected: normal delivery, while display filter `tcp.port == 8883` shows TLS-protected transport rather than readable MQTT payloads. `--cafile` supplies the trusted CA; do not add `--insecure` or otherwise disable server identity validation. Assume Wireshark has not been given TLS session keys.

On VM3 terminal 2 attempt anonymous publication through TLS:

```bash
mosquitto_pub -h 192.168.56.10 -p 8883 -V mqttv311 --cafile "$HOME/mqtt-lab/ca.crt" -i attacker1 -t 'lab/deviceA/temperature' -q 1 -m '{"device":"deviceA","temperature_c":99.9,"seq":9201}' -d
```

Expected: TLS can connect, then MQTT authentication rejects the anonymous client. Use client/broker logs for application-level rejection because the packet capture is encrypted. This shows TLS and authentication serve different purposes. Repeat the section 10 authenticated forbidden-write test with port 8883 and `--cafile` if you want encrypted authorization evidence; preserve its observer/reconnect precautions.

Save `05-tls.pcapng`. Do not claim TLS alone prevents an authenticated client with excessive permissions from forging readings. Payload signatures and replay checks are further options when receivers need origin/freshness verification beyond trust in the broker.

## 12. Results and suggested report

Write your own observations after running the lab. The brief does not prescribe exact deliverables; this is a useful submission structure:

1. **Aim:** end-to-end MQTT, traffic analysis, impersonation demonstration.
2. **Setup:** VM roles/IPs, network diagram/isolation, OS/tool versions, broker config, MQTT version, topic, QoS.
3. **Baseline:** CONNECT/CONNACK, subscription, and the reading crossing both broker connections.
4. **Forged publication:** attacker stream, topic/payload, and subscriber output.
5. **Client-ID takeover:** original/new connections, broker log, TCP closure, reconnect behavior.
6. **Analysis:** separate plaintext exposure, unauthorized publishing, and availability disruption. Explain why client IDs and JSON labels are not credentials.
7. **Defenses:** distinguish authentication, ACLs, identity binding, and TLS; show actual before/after results for extensions performed.
8. **Limitations/conclusion:** simulated sensor; subscriber/attacker may share a VM; only tested configurations support your claims.

For every result cite packet numbers, TCP stream numbers, IP direction, and logs from your own capture. Screenshots should show expanded fields and meaningful context, not just an unexplained packet list.

| Stage | Expected evidence |
|---|---|
| Baseline | Real readings forwarded successfully |
| Forgery | Fabricated payload reaches subscriber |
| Duplicate ID | Original connection displaced |
| Access controls | Anonymous connections and unauthorized writes rejected |
| TLS | Legitimate delivery preserved; packet payloads encrypted |

Suggested evidence folder on VM1:

```text
~/mqtt-lab/evidence/
  01-baseline.pcapng
  02-forged-publish.pcapng
  03-clientid-takeover.pcapng
  04-access-control.pcapng       # if performed
  05-tls.pcapng                  # if performed
  01-insecure-broker.log
  02-access-control-broker.log
  03-tls-broker.log
  screenshots/
  report.pdf
```

Transfer your evidence to the Windows assignment folder using your hypervisor's shared-folder/file-transfer feature after stopping the insecure broker. Do not copy certificate private keys into your submission. Use only disposable credentials in any submitted capture and redact them in screenshots.

## 13. Troubleshooting

| Problem | Checks |
|---|---|
| Connection refused | Broker running? Correct IP/port? `ss -ltn` shows listener? |
| Timeout | Same internal network name, unique IPs, correct netmask, firewall? |
| Cannot bind address | Is the configured IP assigned to VM1? |
| Address in use | Inspect `sudo ss -ltnp`; stop the intended conflicting instance. |
| Not authorized during insecure phase | Running this guide's insecure foreground config, not the system service? |
| No subscriber output | Exact topic spelling/case? Subscriber started first? Enter pressed at publisher? |
| Missing CONNECT | Start capture first, then restart the relevant client. |
| No packets | Correct isolated broker interface and capture permissions? |
| Takeover alternates | Automatic reconnects; inspect source addresses, streams, and logs. |
| Secured subscriber disappears | Another connection used deviceB credentials; use observer and restart B. |
| Password/ACL file unreadable | Correct root:mosquitto ownership, mode 640, readable directories? |
| TLS certificate error | Correct CA file/hash, SAN matches broker IP, VM clocks correct, certificates valid? |
| TLS broker cannot read key | Correct /etc/mosquitto/lab-certs ownership and permissions? |
| `mqtt` filter empty under TLS | Expected without decryption keys; use `tcp.port == 8883` and endpoint logs. |

## 14. Cleanup

Stop every client and foreground broker with Ctrl+C. If you added the relevant UFW rules, remove them on VM1:

```bash
sudo ufw delete allow from 192.168.56.0/24 to any port 1883 proto tcp
sudo ufw delete allow from 192.168.56.0/24 to any port 8883 proto tcp
```

Only remove rules you added. Keep evidence. Keep the insecure broker stopped before reconnecting other adapters. The lab used separate foreground configuration files and did not replace the packaged service configuration. Restore the service only if needed and after reviewing its own settings:

```bash
sudo systemctl start mosquitto
```

That last command is optional restoration, not part of the experiment. Do not run it if you do not need a background broker.

## 15. Completion checklist

- [ ] Isolated network configured and versions recorded.
- [ ] Real readings reach the subscriber through the broker.
- [ ] Baseline includes connection/subscription setup.
- [ ] Forged reading is traced from attacker to subscriber.
- [ ] Duplicate ID visibly displaces the old connection.
- [ ] Reconnect behavior is explained honestly.
- [ ] Optional defenses tested before claiming success.
- [ ] Report distinguishes session labels, authenticated identity, permissions, and encryption.
- [ ] Captures, screenshots, packet numbers, and logs support conclusions.
- [ ] Insecure broker stopped and temporary firewall rules removed.

## Official references

- [MQTT 3.1.1 specification](https://docs.oasis-open.org/mqtt/mqtt/v3.1.1/os/mqtt-v3.1.1-os.html): session behavior and security considerations.
- [Mosquitto authentication](https://mosquitto.org/documentation/authentication-methods/) and [2.0 migration](https://mosquitto.org/documentation/migrating-to-2-0/): explicit access configuration.
- [Broker configuration](https://mosquitto.org/man/mosquitto-conf-5.html): listener, authorization, identity binding, and certificates.
- [Publisher CLI](https://mosquitto.org/man/mosquitto_pub-1.html) and [subscriber CLI](https://mosquitto.org/man/mosquitto_sub-1.html): option semantics.
- [Wireshark MQTT fields](https://www.wireshark.org/docs/dfref/m/mqtt.html): display filters.
- [Mosquitto TLS](https://mosquitto.org/man/mosquitto-tls-7.html): TLS background.
- [OpenSSL req](https://docs.openssl.org/3.0/man1/openssl-req/), [x509](https://docs.openssl.org/3.0/man1/openssl-x509/), and [certificate extensions](https://docs.openssl.org/3.0/man5/x509v3_config/): certificate commands used in the optional lab.
