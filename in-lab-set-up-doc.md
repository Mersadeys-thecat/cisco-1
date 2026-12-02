# Cisco Lab Day: Switch and Router Setup, Step by Step



## Find It Fast

This doc walks you through a hands-on Cisco switch and router setup, one command at a time, in the exact order you type them. Scroll to the part you need.

- **Part 1:** Connect to the device
- **Part 2:** Which mode am I in?
- **Part 3:** SWITCH setup, every step
- **Part 4:** ROUTER setup, every step
- **Part 5:** PC setup
- **Find the default gateway**
- **Part 6:** Check that it works
- **Part 7:** Something broke

**Type commands exactly as shown. Swap anything in `<brackets>` for your lab value. SAVE when done:**

```text
copy running-config startup-config
```

---

## Part 1: Connect to the Device

1. Plug the console cable (light blue) into the **CONSOLE** port on the device.
2. Plug the other end into a **USB** port on your PC.
3. Power on. Wait 2 minutes.
4. Find your **COM port**: Device Manager, Ports (COM & LPT). Write down the number (example: COM3).
5. Open the terminal program your lab uses and pick that COM port. Press **Enter**.
6. If it asks about the initial configuration dialog, type `no`.

Ready when you see `Switch>` or `Router>`.

**Packet Tracer:** Click the device, click the **CLI** tab, press Enter.

**Blank screen?** Press Enter again. Check the cable is in CONSOLE and the right COM port is picked.

### Example Values

Use the lab sheet if it is different.

| Device | Port | IP | Mask | Gateway |
|---|---|---|---|---|
| R1 | G0/0/0 | 192.168.1.1 | 255.255.255.0 | None |
| R1 | G0/0/1 | 192.168.2.1 | 255.255.255.0 | None |
| S1 | VLAN 1 | 192.168.1.2 | 255.255.255.0 | 192.168.1.1 |
| PC1 | NIC | 192.168.1.10 | 255.255.255.0 | 192.168.1.1 |
| PC2 | NIC | 192.168.2.10 | 255.255.255.0 | 192.168.2.1 |

**Passwords used below:**

- Enable secret: `class`
- Console password: `cisco`
- VTY password: `cisco`

---

## Part 2: Which Mode Am I In?

Look at the prompt. Commands only work in the right mode.

| Prompt | Mode | Get In | Get Out |
|---|---|---|---|
| `Switch>` | User | Start here | `exit` |
| `Switch#` | Privileged | `enable` | `disable` |
| `Switch(config)#` | Global config | `configure terminal` | `exit` |
| `Switch(config-if)#` | Interface | `interface <name>` | `exit` |
| `Switch(config-line)#` | Line | `line console 0` or `line vty 0 15` | `exit` |

### Helpful Tips

- `end` jumps straight back to `#` from any config mode.
- `show` commands run from `#`. Setup commands run from `(config)`.
- `?` shows what you can type.
- `Tab` finishes a word.
- Put `no` in front of a command to undo it.
- `Invalid input` means a typo or the wrong mode.

---

## Part 3: SWITCH Setup, Every Step

### Switch Configuration Steps

| # | Type This | What It Does or What You See |
|---|---|---|
| 1 | `enable` | Prompt becomes `Switch#` |
| 2 | `configure terminal` | Prompt becomes `Switch(config)#` |
| 3 | `hostname S1` | Names the switch; prompt becomes `S1(config)#` |
| 4 | `no ip domain-lookup` | Stops slow delays when you typo |
| 5 | `enable secret class` | Sets privileged password |
| 6 | `line console 0` | Prompt becomes `S1(config-line)#` |
| 7 | `password cisco` | Sets console password |
| 8 | `login` | Turns the console password on |
| 9 | `exit` | Back to `S1(config)#` |
| 10 | `line vty 0 15` | Remote login lines |
| 11 | `password cisco` | Sets remote password |
| 12 | `login` | Turns it on |
| 13 | `exit` | Back to `S1(config)#` |
| 14 | `service password-encryption` | Scrambles saved passwords |
| 15 | `banner motd #Authorized access only!#` | Sets warning message |
| 16 | `interface vlan 1` | Prompt becomes `S1(config-if)#` |
| 17 | `ip address 192.168.1.2 255.255.255.0` | Sets the switch IP |
| 18 | `no shutdown` | Turns it on |
| 19 | `exit` | Back to `S1(config)#` |
| 20 | `ip default-gateway 192.168.1.1` | Sets the router IP |
| 21 | `end` | Prompt becomes `S1#` |
| 22 | `copy running-config startup-config` | Press Enter at the filename question; wait for `[OK]`. **THIS SAVES.** |
| 23 | `show ip interface brief` | Check the ports and VLAN 1 |

### Switch Commands in Order

```text
enable
configure terminal
hostname S1
no ip domain-lookup
enable secret class
line console 0
password cisco
login
exit
line vty 0 15
password cisco
login
exit
service password-encryption
banner motd #Authorized access only!#
interface vlan 1
ip address 192.168.1.2 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.1.1
end
copy running-config startup-config
show ip interface brief
```

### Optional: SSH Instead of Plain Remote Login

**Only if the lab asks for these.** Type these commands from `configure terminal`:

```text
ip domain-name lab.local
username admin secret cisco
crypto key generate rsa modulus 1024
line vty 0 15
transport input ssh
login local
exit
ip ssh version 2
```

---

## Part 4: ROUTER Setup, Every Step

Router ports are **OFF by default**. You must type `no shutdown` on each one.

Port names differ by router (`g0/0` or `g0/0/0`). Check with:

```text
show ip interface brief
```

Use the interface names that your router shows.

Press Enter on every confirm question. If it asks to save, type `no`.

### Router Configuration Steps

| # | Type This | What It Does or What You See |
|---|---|---|
| 1 | `enable` | Prompt becomes `Router#` |
| 2 | `configure terminal` | Prompt becomes `Router(config)#` |
| 3 | `hostname R1` | Prompt becomes `R1(config)#` |
| 4 | `no ip domain-lookup` | Stops slow delays when you typo |
| 5 | `enable secret class` | Sets privileged password |
| 6 | `line console 0` | Prompt becomes `R1(config-line)#` |
| 7 | `password cisco` | Sets console password |
| 8 | `login` | Turns it on |
| 9 | `exit` | Back to `R1(config)#` |
| 10 | `line vty 0 15` | Remote login lines |
| 11 | `password cisco` | Sets remote password |
| 12 | `login` | Turns it on |
| 13 | `exit` | Back to `R1(config)#` |
| 14 | `service password-encryption` | Scrambles saved passwords |
| 15 | `banner motd #Authorized access only!#` | Sets warning message |
| 16 | `interface g0/0/0` | Prompt becomes `R1(config-if)#` |
| 17 | `description Link to S1` | Labels the interface |
| 18 | `ip address 192.168.1.1 255.255.255.0` | Sets the port IP |
| 19 | `no shutdown` | Turns it on; you should see `changed state to up` |
| 20 | `exit` | Back to `R1(config)#` |
| 21 | `interface g0/0/1` | Enters the second port |
| 22 | `description Link to PC2` | Labels the interface |
| 23 | `ip address 192.168.2.1 255.255.255.0` | Sets the port IP |
| 24 | `no shutdown` | Turns it on; you should see `changed state to up` |
| 25 | `exit` | Back to `R1(config)#` |
| 26 | `end` | Prompt becomes `R1#` |
| 27 | `copy running-config startup-config` | Press Enter at the filename question; wait for `[OK]`. **THIS SAVES.** |
| 28 | `show ip interface brief` | Both ports must say `up` and `up` |

### Router Commands in Order

```text
enable
configure terminal
hostname R1
no ip domain-lookup
enable secret class
line console 0
password cisco
login
exit
line vty 0 15
password cisco
login
exit
service password-encryption
banner motd #Authorized access only!#
interface g0/0/0
description Link to S1
ip address 192.168.1.1 255.255.255.0
no shutdown
exit
interface g0/0/1
description Link to PC2
ip address 192.168.2.1 255.255.255.0
no shutdown
exit
end
copy running-config startup-config
show ip interface brief
```

---

## Part 5: PC Setup

A PC needs its own IP, mask, and gateway. The gateway is the router port that the PC connects toward.

### Packet Tracer

1. Click the PC.
2. Click the **Desktop** tab.
3. Click **IP Configuration**.
4. Click **Static**.
5. Fill in the IP address, Subnet Mask, and Default Gateway.

**PC1 example:**

| Setting | Value |
|---|---|
| IP Address | `192.168.1.10` |
| Subnet Mask | `255.255.255.0` |
| Default Gateway | `192.168.1.1` |

Close the window when finished.

### Real Windows PC

1. Open **Settings**.
2. Go to **Network & Internet**.
3. Select **Ethernet** and click your connection.
4. Next to **IP assignment**, click **Edit**.
5. Choose **Manual** and turn on **IPv4**.
6. Fill in the IP address, subnet mask (`255.255.255.0`), and gateway.
7. Click **Save**.

### Test the Connection

Open **Command Prompt** (in Packet Tracer: Desktop tab, Command Prompt) and type:

```text
ping 192.168.1.1
```

---

## Find the Default Gateway

The default gateway is the IP of the **router port that is on the same network as the device**.

A PC at `192.168.1.10` uses the router port that is `192.168.1.something`, which is `192.168.1.1`.

### Where to Find It

| Where | Type This | Look For |
|---|---|---|
| Router (to find the answer) | `show ip interface brief` | The port facing that network; its IP is the gateway |
| Windows PC | `ipconfig` in Command Prompt | The **Default Gateway** line |
| Packet Tracer PC | `ipconfig` in Command Prompt | The **Default Gateway** line |
| Switch | `show running-config` | The `ip default-gateway` line |

**PC shows nothing for Default Gateway?** Set it by hand in Part 5.

**On the switch:** Set it with:

```text
ip default-gateway <router port IP>
```

---

## Part 6: Check That It Works

Run these from `#` (type `end` first if you are in config mode).

| Type This | Good Looks Like |
|---|---|
| `show ip interface brief` | Used ports say `up` and `up` |
| `show running-config` | Your settings are there (press Space for more) |
| `show startup-config` | Same settings, so the save worked |
| `show ip route` | Router: your networks listed with `C` (connected) |
| `show vlan brief` | Switch: ports are in the right VLAN |
| `ping 192.168.1.1` | `!!!!!` and `Success rate is 100 percent` |

The first ping may show `.!!!!`. That one dot is normal.

### Ping Order

1. PC to its router port.
2. PC1 to PC2.
3. Switch to router.

---

## Part 7: Something Broke

| What You See | Fix |
|---|---|
| `administratively down` | Type `no shutdown` on that port |
| `down` / `down` | Cable is loose or in the wrong port; check both ends |
| `up` / `down` | Other end is off, wrong cable, or (serial) missing `clock rate` |
| Ping shows `.....` | Check IP, mask, and gateway on the PC and the router port |
| Ping shows `U.U.U` | Router has no route; check `show ip route` |
| `Invalid input detected` | Typo or wrong mode; look at the prompt |
| `Incomplete command` | You left something off the end |
| `Ambiguous command` | Type more letters of the word |
| Garbage characters on screen | Speed is not 9600 |
| Stuck on `Translating...` | Wait, then use `no ip domain-lookup` next time |
| `--More--` | Press Space |
| Settings gone after restart | You did not save; run `copy running-config startup-config` |
| Nothing works and you are stuck | Ask the instructor. Do not erase things you did not set up. |

---

**End of Cisco Lab Day Setup Guide**