# The Tado 868 MHz Link Protocol

Status of This Document: Informational — Protocol Description
Version: 1.0

## Abstract

This document specifies the over-the-air link protocol used by Tado smart heating
devices on the 868 MHz band. The protocol is a profile of IEEE Std 802.15.4-2015
using the Low-Energy Coordinated Sampled Listening (CSL) MAC, link-layer AES-CCM*
security, and a 6LoWPAN / IPv6 / UDP / CoAP upper-layer stack. It defines the
physical framing, the frame types and their fields, node addressing, the CSL
scheduling model, the link-layer security transform, and the adaptation to the
Internet Protocol suite.

## Table of Contents

1. [Introduction](#1-introduction)
2. [Conventions and Terminology](#2-conventions-and-terminology)
3. [Protocol Architecture](#3-protocol-architecture)
4. [Physical Layer](#4-physical-layer)
5. [Frame Format](#5-frame-format)
6. [Addressing](#6-addressing)
7. [Frame Types](#7-frame-types)
8. [Medium Access Control: Coordinated Sampled Listening](#8-medium-access-control-coordinated-sampled-listening)
9. [Link-Layer Security](#9-link-layer-security)
10. [Adaptation and Upper Layers](#10-adaptation-and-upper-layers)
11. [Security Considerations](#11-security-considerations)
12. [Constants](#12-constants)
13. [References](#13-references)

---

## 1. Introduction

Tado smart heating installations consist of an Internet Bridge together with one or
more radiator thermostats (TRVs), room thermostats, and boiler/extension controllers.
These devices communicate over a low-power wireless link in the 868 MHz band.

The link is a constrained-network profile built on IEEE Std 802.15.4-2015
[IEEE802154]. It uses the Multipurpose frame type for its Low-Energy CSL wake-up
sequence, standard Data and Enhanced Acknowledgment frames for information exchange,
and the 802.15.4 security sublayer for confidentiality. Above the MAC, devices run a
6LoWPAN [RFC4944][RFC6282] adaptation carrying IPv6/UDP datagrams, with the
Constrained Application Protocol (CoAP) [RFC7252] as the application layer.

This document describes the protocol as it operates on the air. It is intended as a
reference for implementers of interoperable endpoints and of protocol analyzers.

## 2. Conventions and Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT", "SHOULD",
"SHOULD NOT", "MAY", and "OPTIONAL" in this document are to be interpreted as
described in BCP 14 [RFC2119][RFC8174] when, and only when, they appear in all
capitals.

The following conventions apply:

- Numeric values prefixed with `0x` are hexadecimal. Byte sequences are written as
  space-separated hexadecimal octets, e.g. `31 07 c5 1b 00`.
- Multi-octet fields are transmitted **little-endian** (least-significant octet
  first) unless stated otherwise. This follows the IEEE 802.15.4 convention. The
  Frame Check Sequence (Section 5.2) is the sole big-endian field.
- Bit 0 denotes the least-significant bit of a field.

Terminology:

- **Coordinator**: the node that owns the PAN, drives the CSL schedule, and acts as
  the 6LoWPAN border router. In a Tado network this is the Internet Bridge.
- **End device**: a sleepy node (TRV or thermostat) that wakes on
  schedule to exchange frames with the coordinator.
- **PAN**: Personal Area Network, identified by a 16-bit PAN Identifier.
- **CSL**: Coordinated Sampled Listening, the IEEE 802.15.4-2015 low-energy MAC
  mechanism used by this protocol.
- **EUI-64**: the 64-bit IEEE Extended Unique Identifier used as a node's extended
  address.

## 3. Protocol Architecture

The protocol stack is layered as follows:

```
  +-------------------------------------------------+
  |  Application:  CoAP  (JSON / TLV8 payloads)      |
  +-------------------------------------------------+
  |  Transport:    UDP                              |
  +-------------------------------------------------+
  |  Network:      IPv6 (link-local)                |
  +-------------------------------------------------+
  |  Adaptation:   6LoWPAN (stateless IPHC)         |
  +-------------------------------------------------+
  |  Link security: IEEE 802.15.4 AES-CCM* (ENC)    |
  +-------------------------------------------------+
  |  MAC:          IEEE 802.15.4-2015 LE CSL        |
  +-------------------------------------------------+
  |  PHY:          868 MHz GFSK                     |
  +-------------------------------------------------+
```

The network is a single-hop star: the coordinator communicates directly with each end
device. The radio segment uses IPv6 link-local addressing exclusively (Section 10);
it carries no globally routable prefix and runs no routing protocol. The coordinator
is both the CSL coordinator and the 6LoWPAN border router, and mediates between the
radio segment and any external uplink.

## 4. Physical Layer

The physical layer operates in the 868 MHz European SRD/ISM band using GFSK
modulation. The MAC is a software implementation layered on a generic GFSK PHY; the
radio does not provide a hardware 802.15.4 MAC.

Each PHY frame is prefixed by a single **PHY Length** octet giving the number of MAC
octets that follow, excluding the Length octet itself. The Length octet is included in
the Frame Check Sequence computation (Section 5.2).

## 5. Frame Format

### 5.1 General Format

Every frame has the following structure:

```
+----------+-------------------------------+----------+
| PHY Len  |   MAC Header + MAC Payload     |   FCS    |
| 1 octet  |         variable               | 2 octets |
+----------+-------------------------------+----------+
|<---------------- FCS coverage --------------->|
```

- **PHY Length** (1 octet): count of the octets that follow it, excluding the FCS.
- **MAC Header (MHR)**: Frame Control Field, Sequence Number, addressing fields, and —
  where present — the Auxiliary Security Header and Information Elements. Its exact
  composition depends on the frame type (Section 7).
- **MAC Payload**: frame-type dependent. For Data frames it is the encrypted upper-layer
  packet (Section 9); for Enhanced Acknowledgments it is a set of Information Elements.
- **FCS** (2 octets): Frame Check Sequence (Section 5.2).

The FCS covers the PHY Length octet, the MHR, and the MAC Payload.

### 5.2 Frame Check Sequence

The FCS is a 16-bit CRC using the CRC-16/CMS parameters, replacing the standard
802.15.4 FCS:

| Parameter        | Value                                      |
|------------------|--------------------------------------------|
| Width            | 16 bits                                    |
| Polynomial       | `0x8005`                                   |
| Initial value    | `0xFFFF`                                   |
| Reflect input    | No                                         |
| Reflect output   | No                                         |
| Final XOR        | `0x0000`                                   |
| Transmission     | Big-endian (most-significant octet first)  |
| Coverage         | PHY Length octet through end of MAC Payload |

A receiver MUST discard any frame whose computed FCS does not match the transmitted
value.

Reference computation:

```
function fcs16(octets):
    crc = 0xFFFF
    for each octet b in octets:              # PHY Length .. end of MAC Payload
        crc = crc XOR (b << 8)
        repeat 8 times:
            if crc AND 0x8000:
                crc = ((crc << 1) XOR 0x8005) AND 0xFFFF
            else:
                crc = (crc << 1) AND 0xFFFF
    return crc                                # transmitted big-endian
```

### 5.3 Frame Control Field

For Data and Enhanced Acknowledgment frames the MHR begins with the 2-octet IEEE
802.15.4 Frame Control Field (FCF), transmitted little-endian:

```
 bit: 0   1   2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 |10 11|12 13|14 15
     +---------+---+---+---+---+---+---+---+-----+-----+-----+
     | Frame   | S | F | A | P | r | S | I | Dst | Ver | Src |
     | Type    | e | P | R | C | s | S | E | mode| sion| mode|
     +---------+---+---+---+---+---+---+---+-----+-----+-----+
```

| Field           | Bits  | Description                                        |
|-----------------|-------|----------------------------------------------------|
| Frame Type      | 0–2   | 1 = Data, 2 = Acknowledgment, 5 = Multipurpose     |
| Security Enabled| 3     | 1 = Auxiliary Security applies to this frame       |
| Frame Pending   | 4     | 1 = sender has more data queued                    |
| Ack Request     | 5     | 1 = an acknowledgment is required                  |
| PAN ID Compress | 6     | PAN ID presence per [IEEE802154] Table 7-2         |
| Seq Suppression | 8     | 1 = Sequence Number omitted                        |
| IE Present      | 9     | 1 = Information Elements present                    |
| Dst Addr Mode   | 10–11 | 0 = none, 2 = short (16-bit), 3 = extended (64-bit) |
| Frame Version   | 12–13 | 2 = IEEE 802.15.4-2015                              |
| Src Addr Mode   | 14–15 | 0 = none, 2 = short (16-bit), 3 = extended (64-bit) |

The Multipurpose frame (Section 7.1) uses a distinct single-octet Multipurpose Frame
Control field, also defined by [IEEE802154].

## 6. Addressing

### 6.1 Extended Addresses

Every node has a 64-bit extended address (EUI-64) structured as:

```
+------------------------+----------------------------+
|   Device Identifier    |      Network Suffix        |
|       3 octets         |         5 octets           |
+------------------------+----------------------------+
```

- **Device Identifier** (3 octets): unique per node within the network. Its two
  most-significant octets are used as the node's 16-bit short handle.
- **Network Suffix** (5 octets): the fixed value `31 07 c5 1b 00`, common to all nodes
  in the network, forming the low-order octets of every node's EUI-64.

The extended address is transmitted with the Device Identifier most-significant octet
first. Thus a node's EUI-64 has the form:

```
+------------------------+----------------------------+
|  dd dd dd               |  31 07 c5 1b 00            |
|  Device Identifier      |  Network Suffix (fixed)    |
+------------------------+----------------------------+
```

### 6.2 PAN Identifier

The network operates as a single PAN identified by the 16-bit PAN Identifier `0xABCD`,
carried in the wake-up frame (Section 7.1). All nodes share this PAN Identifier.

### 6.3 Address Forms on the Wire

A node's address appears in three forms depending on frame type and role:

| Form               | Size     | Usage                                             |
|--------------------|----------|---------------------------------------------------|
| Extended (EUI-64)  | 8 octets | All destination addresses; the source address of Enhanced Acknowledgment and broadcast frames. |
| Compressed source  | 5 octets | The source address of unicast Data frames. The trailing 3 octets of the Network Suffix are elided; the receiver reconstructs the full EUI-64. |
| Short (16-bit)     | 2 octets | The broadcast address `0xFFFF`; the destination address of a broadcast frame; the destination address in a wake-up frame. |

Addressing fields appear in IEEE 802.15.4 order: the destination address precedes the
source address. In the compressed source form the trailing `c5 1b 00` of the Network
Suffix is omitted, leaving `<Device Identifier> 31 07` (5 octets); the receiver
restores the full EUI-64 by appending the fixed suffix.

## 7. Frame Types

### 7.1 Wake-up (Multipurpose) Frame

The wake-up frame is an IEEE 802.15.4-2015 Multipurpose frame that carries the CSL
rendezvous. Its layout is:

```
+------+-----+--------+---------+-----------+-----------+-----------+------+
| MPFC | Seq | Dst    | Dst     | Rendez.   | Rendez.   | Header    | FCS  |
|      | Num | PAN ID | Address | Time IE   | Time      | Term. IE  |      |
| 1    | 1   | 2      | 2       | 2         | 2         | 2         | 2    |
+------+-----+--------+---------+-----------+-----------+-----------+------+
```

- **MPFC** (1 octet): Multipurpose Frame Control. Frame Type = 5 (Multipurpose),
  single-octet control, Destination Addressing Mode = short (16-bit), Source
  Addressing Mode = none.
- **Sequence Number** (1 octet): incremented per wake-up frame.
- **Destination PAN ID** (2 octets): the network PAN Identifier.
- **Destination Address** (2 octets): the 16-bit short address of the device being
  woken, or `0xFFFF` for a broadcast rendezvous.
- **Rendezvous Time IE** (2 octets): a Header Information Element descriptor with
  Element ID `0x1D` (Rendezvous Time IE) and content length 2.
- **Rendezvous Time** (2 octets): the content of the Rendezvous Time IE — the time
  remaining until the scheduled frame exchange, expressed in CSL time units. Successive
  wake-up frames for the same target carry a decreasing Rendezvous Time that reaches 0
  at the rendezvous instant.
- **Header Termination IE** (2 octets): a Header IE descriptor with Element ID `0x7F`
  and content length 0, terminating the header IE list.

The coordinator transmits wake-up frames continuously while the Rendezvous Time counts
down. An end device that recognizes its short address in the Destination Address field
learns exactly when the exchange will occur and MAY return to sleep until that instant.

### 7.2 Unicast Data Frame

A unicast Data frame carries an encrypted upper-layer packet from one node to another.

```
+-------+-----+---------------+-----------------+------------------+-----+
| FCF   | Seq | Dst Address   | Src Address     | Encrypted MAC    | FCS |
|       | Num | (extended, 8) | (compressed, 5) | Payload (var)    |     |
| 2     | 1   | 8             | 5               | variable         | 2   |
+-------+-----+---------------+-----------------+------------------+-----+
```

- **FCF**: Frame Type = Data, Frame Version = 2, Destination Addressing Mode =
  extended, Source Addressing Mode = extended, Security Enabled = 1, Ack Request = 1,
  PAN ID Compression = 1. Encoded as octets `0x69 0xEC`. When the sender has further
  data queued the Frame Pending bit is set, encoded as `0x79 0xEC`.
- **Destination Address**: full 8-octet EUI-64.
- **Source Address**: 5-octet compressed form (Section 6.3).
- **Encrypted MAC Payload**: the AES-CCM* (ENC) protected upper-layer packet
  (Section 9). No explicit Auxiliary Security Header is present; the security
  parameters are implicit (Section 9.3). The ciphertext begins immediately after the
  source address.

A unicast Data frame requires an acknowledgment; the addressed node replies with an
Enhanced Acknowledgment (Section 7.4) bearing the same Sequence Number.

### 7.3 Broadcast Data Frame

A broadcast Data frame is transmitted by the coordinator to all nodes.

```
+-------+-----+---------+---------------+------+---------+---------------+-----+
| FCF   | Seq | Dst     | Src Address   | Sec  | Frame   | Encrypted MAC | FCS |
|       | Num | 0xFFFF  | (extended, 8) | Ctrl | Counter | Payload (var) |     |
| 2     | 1   | 2       | 8             | 1    | 2       | variable      | 2   |
+-------+-----+---------+---------------+------+---------+---------------+-----+
```

- **FCF**: Frame Type = Data, Frame Version = 2, Destination Addressing Mode = short
  (16-bit), Source Addressing Mode = extended, Security Enabled = 1, Ack Request = 0.
  Encoded as octets `0x49 0xE8`.
- **Destination Address**: the short broadcast address `0xFFFF`.
- **Source Address**: the coordinator's full 8-octet EUI-64.
- **Security Control** and **Frame Counter**: the Auxiliary Security Header
  (Section 9.1), present explicitly on broadcast frames.
- **Encrypted MAC Payload**: as in Section 7.2.

Broadcast frames are not acknowledged.

### 7.4 Enhanced Acknowledgment

An Enhanced Acknowledgment confirms receipt of a unicast Data frame and conveys CSL
timing information back to the peer.

```
+-------+-----+---------------+---------------+-----------+-------+--------+-----------+-----+
| FCF   | Seq | Dst Address   | Src Address   | CSL IE    | CSL   | CSL    | Header    | FCS |
|       | Num | (extended, 8) | (extended, 8) | descriptor| Phase | Period | Term. IE  |     |
| 2     | 1   | 8             | 8             | 2         | 2     | 2      | 2         | 2   |
+-------+-----+---------------+---------------+-----------+-------+--------+-----------+-----+
```

- **FCF**: Frame Type = Acknowledgment, Frame Version = 2, Destination and Source
  Addressing Mode = extended, IE Present = 1, Security Enabled = 0. Encoded as octets
  `0x42 0xEE`. The acknowledgment is not encrypted.
- **Sequence Number**: equal to that of the Data frame being acknowledged.
- **Destination / Source Address**: full 8-octet EUI-64 addresses.
- **CSL IE**: a Header IE descriptor with Element ID `0x1A` (CSL IE) and content length
  4, followed by the CSL Phase (2 octets) and CSL Period (2 octets). The CSL Period is
  the fixed channel-sample period of the network, `0x0C35` (3125 CSL time units); the
  broadcast rendezvous interval equals one CSL Period.
- **Header Termination IE**: Element ID `0x7F`, content length 0.

## 8. Medium Access Control: Coordinated Sampled Listening

The coordinator drives a scheduled polling cycle that allows end devices to remain
asleep for most of the time.

1. **Wake-up.** The coordinator streams wake-up frames (Section 7.1) that name a target
   device and a Rendezvous Time counting down to the scheduled exchange. A device that
   recognizes its own short address learns when its slot occurs.

2. **Rendezvous (unicast).** When a targeted Rendezvous Time reaches 0, the coordinator
   and the named device exchange a unicast Data frame (Section 7.2) followed by an
   Enhanced Acknowledgment (Section 7.4) with the addresses reversed and the same
   Sequence Number.

3. **Rendezvous (broadcast).** When a broadcast Rendezvous Time (target `0xFFFF`)
   reaches 0, the coordinator transmits a broadcast Data frame (Section 7.3) to all
   devices. Broadcast frames are not individually acknowledged.

The Sequence Number binds a Data frame to its acknowledgment and provides ordering. The
Rendezvous Time is derived from the coordinator's clock and expresses time-to-frame,
not a frame count.

## 9. Link-Layer Security

Data frames are protected by the IEEE 802.15.4 security sublayer using AES-CCM* at
Security Level 4 (ENC: encryption only, no Message Integrity Code). At Security Level 4
CCM* reduces to AES-128 in counter (CTR) mode, so the ciphertext length equals the
plaintext length. Frame integrity is provided by the FCS (Section 5.2); there is no
cryptographic MIC. Enhanced Acknowledgments are not encrypted.

### 9.1 Auxiliary Security Header

On broadcast Data frames the Auxiliary Security Header is transmitted in the clear
immediately after the addressing fields:

```
+--------------+------------------------+
| Security     | Frame Counter          |
| Control (1)  | 2 octets, little-endian|
+--------------+------------------------+
```

The **Security Control** octet has the value `0x04`:

```
 bit: 0 1 2 | 3 4 | 5 | 6 7
     +------+-----+---+-----+
     | Sec  | Key | F | rsv |
     | Level| ID  | C |     |
     +------+-----+---+-----+
   Security Level = 4 (ENC), Key ID Mode = 0 (implicit key),
   Frame Counter present.
```

### 9.2 Frame Counter

The Frame Counter is a 2-octet little-endian value carried in broadcast frames. It is
strictly increasing within a security session. The high octet functions as a session
epoch and changes between sessions. (This is a profile of the 802.15.4 Frame Counter,
which is 4 octets in the base standard.)

### 9.3 Nonce Construction

The AES-CCM*/CTR nonce is formed as:

```
+-----------------------+---------------+----------------+
|  Source EUI-64        | Frame Counter | Security Level |
|      8 octets         |    (per 9.2)  |    1 octet     |
+-----------------------+---------------+----------------+
```

For broadcast frames all nonce inputs are carried on the wire. For unicast Data frames
the source address is reconstructed to its full EUI-64 (Section 6.3) and the frame
counter is implicit, maintained in step by both peers from the CSL schedule; no
Auxiliary Security Header is transmitted.

### 9.4 Key Management

A single AES-128 network key protects link traffic. The key is provisioned to each
device during pairing over a secured session and is not transmitted in the clear on the
868 MHz link. Pairing uses the HomeKit Accessory Protocol carried over CoAP
(Section 10); the network key is delivered to a joining device through a dedicated CoAP
resource.

## 10. Adaptation and Upper Layers

Once decrypted, the MAC payload of a Data frame is a 6LoWPAN-compressed IPv6/UDP
datagram carrying CoAP.

- **6LoWPAN.** Addressing is IPv6 link-local (`fe80::/64`) with stateless header
  compression (IPHC) [RFC6282]. The IPv6 Interface Identifier is derived directly from
  the 802.15.4 link-layer addresses; no compression-context table is required. No
  routing protocol is used and no globally routable prefix is present on the radio
  segment.
- **IPv6 / UDP.** Standard IPv6 [RFC8200] over UDP.
- **CoAP.** The application layer is CoAP [RFC7252]. Requests address a resource tree
  covering sensor, actuator, and management functions; representations are JSON or, for
  pairing, HomeKit TLV8 and JSON media types.
- **Pairing.** Device pairing and key provisioning use the HomeKit Accessory Protocol
  over CoAP.

Because the radio segment is link-local only, end devices are addressable solely within
the 868 MHz segment; the coordinator originates and terminates all CoAP exchanges on the
segment and bridges to any external network on its other interface.

## 11. Security Considerations

The link provides confidentiality for Data-frame payloads via AES-128 (CCM* Security
Level 4). The following properties follow from the design and are relevant to
implementers and operators:

- **Confidentiality without link authentication.** Security Level 4 provides encryption
  only; there is no cryptographic Message Integrity Code. Frame integrity relies on the
  FCS, which is a non-cryptographic checksum. Payloads are therefore protected against
  disclosure but not cryptographically protected against modification at the link layer.
  Deployments requiring authenticated frames should use an authenticated security level
  (ENC-MIC-32/64/128).
- **Counter-mode nonce discipline.** Because CCM* at Level 4 is counter-mode, any reuse
  of a (key, nonce) pair exposes plaintext through keystream reuse. The frame counter
  MUST be strictly increasing and MUST NOT repeat within the lifetime of a key. The
  2-octet counter (Section 9.2) bounds the number of frames per session epoch;
  implementations MUST ensure the epoch is advanced before the counter can wrap.
- **Key confidentiality.** Security depends on the network key remaining confidential.
  The key is established during a secured pairing exchange and is never sent in the
  clear on the radio link.
- **Replay.** Receivers SHOULD maintain a per-peer anti-replay window keyed on the frame
  counter.

## 12. Constants

Frame Control — Frame Types [IEEE802154]:

| Value | Frame Type       |
|-------|------------------|
| 1     | Data             |
| 2     | Acknowledgment   |
| 5     | Multipurpose     |

Addressing Modes:

| Value | Mode                |
|-------|---------------------|
| 0     | Not present         |
| 2     | Short (16-bit)      |
| 3     | Extended (64-bit)   |

Header Information Element IDs used by this protocol:

| Element ID | Information Element     |
|------------|-------------------------|
| `0x1A`     | CSL IE                  |
| `0x1D`     | Rendezvous Time IE      |
| `0x7F`     | Header Termination IE   |

Security Levels [IEEE802154]:

| Level | Meaning                       |
|-------|-------------------------------|
| 0     | None                          |
| 4     | ENC (encryption, no MIC)      |
| 5–7   | ENC-MIC-32 / 64 / 128         |

Well-known values:

| Name                | Value            |
|---------------------|------------------|
| PAN Identifier      | `0xABCD`         |
| Network Suffix      | `31 07 c5 1b 00` |
| CSL Period          | `0x0C35` (3125)  |
| Broadcast address   | `0xFFFF`         |
| Security Control    | `0x04`           |

## 13. References

### Normative References

- [IEEE802154] IEEE Std 802.15.4-2015, "IEEE Standard for Low-Rate Wireless Networks".
- [RFC2119] Bradner, S., "Key words for use in RFCs to Indicate Requirement Levels",
  BCP 14, RFC 2119.
- [RFC8174] Leiba, B., "Ambiguity of Uppercase vs Lowercase in RFC 2119 Key Words",
  BCP 14, RFC 8174.
- [RFC4944] Montenegro, G., et al., "Transmission of IPv6 Packets over IEEE 802.15.4
  Networks", RFC 4944.
- [RFC6282] Hui, J., Ed., and P. Thubert, "Compression Format for IPv6 Datagrams over
  IEEE 802.15.4-Based Networks", RFC 6282.
- [RFC7252] Shelby, Z., Hartke, K., and C. Bormann, "The Constrained Application
  Protocol (CoAP)", RFC 7252.
- [RFC8200] Deering, S. and R. Hinden, "Internet Protocol, Version 6 (IPv6)
  Specification", RFC 8200.

### Informative References

- HomeKit Accessory Protocol Specification, Apple Inc.
