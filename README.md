*This project has been created as part of the 42 curriculum by ndias-de.*

# 🌐 NetPractice

> *Ten broken networks, one octet at a time.* 🧮🔌

## 🎯 Description

NetPractice is a set of **10 networking exercises** that run in the browser. 🖥️ Each level shows a small network that does not work: hosts, switches, routers and sometimes the Internet, with some fields already filled in (greyed out) and some left for me to fix. The goal of each level is written at the top, for example *"host A needs to communicate with host B"*. A level is solved when every goal says **OK**.

There is no code to write. The work is to understand how **TCP/IP addressing** works and to configure, by hand:

- 🏷️ **IP addresses** and **subnet masks** on every interface;
- 🚪 **default gateways** on the hosts;
- 🗺️ **routing tables** on the hosts, the routers and the Internet.

The fields that cannot be changed are not obstacles: they are **clues**. A fixed mask, a fixed IP or a fixed next hop tells you where the other networks have to be.

### 🗂️ Repository content

| 📄 File | 🧩 Role |
|------|------|
| 10 configuration files | One per level, exported with **Get my config** after solving the level with my login entered. They are at the root of the repository |
| `README.md` | This file |

The `net_practice` folder (the HTML/JS training interface) is not part of the repository.

---

## 🚀 Instructions

### ▶️ Launching the interface

```bash
./run.sh
```

If `run.sh` does not work, start a local web server from the `net_practice` folder and open the page in a browser:

```bash
python3 -m http.server 50000 --bind 127.0.0.1
# then open http://127.0.0.1:50000
```

On my Mac, `run.sh` failed (`ss` is not available on macOS, and the default IPv6 bind of Python 3.14 gave `Address already in use`). Binding to `127.0.0.1` on a free port fixed it. `lsof -i :<port>` shows which program is already using a port.

### 🧑‍💻 Training and exporting

1. Enter your **login** in the field on the first page. Each login gets its own configuration.
2. Solve a level: change the white fields, then **Check again**.
3. When every goal is **OK**, click **Get my config** to download the level's file.
4. Click **Next level**.

The **evaluation** tab generates a random configuration that does not depend on the login. It is the kind of configuration used during the defense (three random levels, limited time, no tools except `bc`), so it is the right place to train against the clock.

---

## 🧠 Concepts

### 🔢 IPv4 addresses

An IPv4 address is **32 bits**, written as 4 octets of 8 bits (`145.77.146.18`). Each bit has a weight:

| Bit | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
|-----|---|---|---|---|---|---|---|---|
| Weight | 128 | 64 | 32 | 16 | 8 | 4 | 2 | 1 |

So each octet goes from `0` to `255` (2⁸ = 256 values).

### 🎭 Subnet masks and CIDR

A mask splits an address into a **network part** (bits at 1) and a **host part** (bits at 0). The 1s are always on the left, so a mask octet can only be `0, 128, 192, 224, 240, 248, 252, 254, 255`. The CIDR notation `/n` is the number of bits at 1: `/24` = `255.255.255.0`, `/26` = `255.255.255.192`.

A host compares the network part of the destination with its own:
- ✅ same network → it sends the packet **directly** (through a switch or a cable);
- ↗️ different network → it sends the packet to its **gateway**.

### 📦 Network, broadcast and the block size

For a `/n` network there are 2^(32−n) addresses. Two of them can never be given to a device:

| Address | Host bits | Example (`145.77.146.18/28`) |
|---------|-----------|---------|
| 🏁 Network address | all 0 | `145.77.146.16` |
| 📢 Broadcast address | all 1 | `145.77.146.31` |
| ✅ Usable hosts | the rest: 2^(32−n) − 2 | `.17` to `.30` (14 hosts) |

The fastest way, without converting to binary:

1. Find the octet where the mask stops being `255` (count 8, 16, 24 bits).
2. The **block size** is the weight of the last bit at 1 in that octet (= 256 − mask value). For `/28`: `.240` → block **16**.
3. Networks start at **multiples of the block**: 0, 16, 32, … The address falls between two multiples: the first one is the network, the next one minus 1 is the broadcast. `18` is between `16` and `32` → network `.16`, broadcast `.31`.
4. Octets on the right of the cut are `0` in the network address and `255` in the broadcast.

### 🍰 Subnetting

Subnetting means cutting one network into smaller ones with a **longer mask**. In the octet of the cut, the mask's 1-bits choose **which subnet**, the 0-bits choose **which host** inside it:

| Mask | Subnet bits | Host bits | Subnets in a `/24` | Addresses each | Usable |
|------|-------------|-----------|--------------------|----------------|--------|
| `/25` | 1 | 7 | 2 | 128 | 126 |
| `/26` | 2 | 6 | 4 | 64 | 62 |
| `/27` | 3 | 5 | 8 | 32 | 30 |
| `/28` | 4 | 4 | 16 | 16 | 14 |
| `/29` | 5 | 3 | 32 | 8 | 6 |
| `/30` | 6 | 2 | 64 | 4 | 2 |

Seen from outside, the block is **one** network (the Internet only needs one route to it). Seen from inside, it is **several**, one per cable. Sizes can be mixed, as long as:
- a subnet of size N **starts at a multiple of N**;
- **no two subnets overlap**, and no IP is used twice.

`/30` (2 usable addresses) is the usual choice for a link between two routers.

### 🔀 Switches and routers

| Device | Has an IP? | Role |
|--------|------------|------|
| 🔌 **Switch** | No | Joins devices of the **same** network. Everything connected to one switch must share the same mask and network address |
| 📡 **Router** | Yes, one per interface | Joins **different** networks. Each interface must be in a different network, even an interface with no cable |

A router decides where to send a packet in this order:

1. Is the destination in the network of one of my interfaces? → send it there **directly**.
2. Is there a specific route for the destination's network? → send it to that route's next hop.
3. Otherwise → use the **default** route.

If two networks overlap, the router takes the **most specific** one (the longest mask). A directly connected network that overlaps a routed one wins at step 1, and the packet goes the wrong way.

### 🚪 Default gateway

The default gateway of a host is the IP of the **router interface on the host's own cable**. It must be in the same network as the host, and it can never be the network or the broadcast address. In NetPractice it is written as a route on the host: `default => <gateway IP>` (or `0.0.0.0/0`).

### 🗺️ Routing tables

Each line is `destination => next hop`:

| Part | Question it answers | Rule |
|------|--------------------|------|
| **Destination** | Where must the packet arrive in the end? | A **network address** with its mask (`82.52.93.128/25`, not a host IP) |
| **Next hop** | What is the first door on the way? | The IP of the **neighbour** on the other end of a cable, in a directly connected network. Never one of my own interfaces |

A packet leaves through my own interface and is delivered to the neighbour's interface. Networks that are directly connected need no route.

Every device decides **only with its own configuration**, so a route is needed in **both directions**. NetPractice tests the *forward way* and the *reverse way* separately: a goal can fail because the answer has no way back.

### 🌍 The Internet, private and special addresses

| Range | Type | Can it be reached from the Internet? |
|-------|------|------------------------------------|
| `10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16` | Private (RFC 1918) | ❌ Used in millions of local networks, so not unique |
| `127.0.0.0/8` | Loopback | ❌ Never leaves the device |
| Everything else | Public | ✅ |

- A host that must talk to the Internet needs a **public** IP.
- The router needs a **default route towards the Internet**.
- The Internet needs a **specific route back** to every network that must reach it, with the router's Internet-side interface as next hop. In NetPractice, a `default` line alone on the Internet was not enough.
- `0.0.0.0/0` is the default route, not an address.

### 🧱 The OSI model (where this project sits)

NetPractice works on **layer 3** (network: IP addresses, masks, routing). Switches work on layer 2 (MAC addresses), and ports (`:50000`) belong to layer 4 (transport), which identifies the program inside the device.

---

## 🧭 Method

The same steps worked for every level, and they are the ones I use for the defense:

| # | 🔎 Step | ❓ Question |
|---|---------|-----------|
| 1 | Read the diagram | Which devices are there, and how are they connected? |
| 2 | Read the goals | Who must talk to whom? Who must reach the Internet (→ public IPs)? |
| 3 | Count the cables | Every cable is a network; a switch joins several devices into one |
| 4 | List the fixed fields | What does each grey value force me to do? (A fixed next hop gives the neighbour's IP; a fixed mask gives the size of the network) |
| 5 | Plan on paper | One line per network: mask, slice (network – broadcast), IPs used. Check that no slice overlaps another |
| 6 | Fill in the fields | IPs and masks first, then gateways, then routes |
| 7 | Check the way back | Follow the reply hop by hop: does every device know where to send it? |
| 8 | Read the logs | *No forward way* / *No reverse way* say which direction is missing |

---

## 🧗 Challenges faced

| 🧱 Challenge | 🔧 Solution |
|-----------|----------|
| Bits were my weak point | A table with one column per weight (128 … 1), then a shortcut: find the bit where the mask cuts and use multiples of its weight |
| Counting from 0: I wrote `0–128` for a block of 128 | A block of N values that starts at 0 ends at N − 1, like an array of 128 elements that goes from `[0]` to `[127]` |
| Choosing IPs "close" to the ones already on the screen | It worked by luck in early levels and created overlaps later (a network inside another one, an IP already used by the Internet). Now I draw the map of the octet and check every slice against the others |
| Destination or next hop? | Destination = where the packet must arrive in the end (a network). Next hop = the first door on the way (the neighbour's IP) |
| Forgetting the way back | Every goal is tested in both directions; I follow the reply hop by hop before clicking **Check again** |
| "If I split it, is it still one network?" | Subnetting: one network seen from outside, several seen from inside |
| A host's network overlapping a fixed router network (level 10) | Step 1 of the router's decision catches it first. The host's network had to move to a free slice |
| `run.sh` did not start on macOS | `python3 -m http.server` bound to `127.0.0.1` on a free port |

---

## 📚 Resources

**📖 References**

- Practical Networking, *Networking Fundamentals* (hosts, switches, routers, routing tables, OSI model): https://www.practicalnetworking.net/?p=2815
- Practical Networking, *Subnetting Mastery*: https://www.practicalnetworking.net/?p=2110
- freeCodeCamp, subnet cheat sheet: https://www.freecodecamp.org/news/subnet-cheat-sheet-24-subnet-mask-30-26-27-29-and-other-ip-address-cidr-network-references/
- Professor Messer, converting IP addresses between binary and decimal: https://professormesser.com/?p=632423
- Flackbox, calculating an IPv4 address in binary: https://www.flackbox.com/calculating-ipv4-address-binary
- RFC 791, Internet Protocol: https://www.rfc-editor.org/rfc/rfc791
- RFC 1918, Address Allocation for Private Internets: https://www.rfc-editor.org/rfc/rfc1918
- RFC 4632, Classless Inter-Domain Routing (CIDR): https://www.rfc-editor.org/rfc/rfc4632
- OSI model: https://en.wikipedia.org/wiki/OSI_model

**🤖 Use of AI**

AI (Claude) was used as a mentor and reviewer, never to give the answers of the levels. I filled in every field myself:

- 🧠 Explanation of concepts before the levels (binary and weights, masks and CIDR, network and broadcast, the block size, switches and routers, gateways, routing tables, private and loopback addresses, subnetting), with worked examples and tables, then exercises that I solved by hand and checked with `bc`.
- 🔎 In the levels: questions instead of values. When a goal failed, the AI pointed to where the problem was (for example an overlap, a missing way back, or a host IP used as a route destination) and asked me a question until I found the fix.
- ✅ After each level: checking questions ("why this value?", "would this other IP work?", "follow the reply hop by hop") before moving on.
