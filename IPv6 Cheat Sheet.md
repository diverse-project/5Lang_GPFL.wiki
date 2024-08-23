# IPv6 Cheat Sheet

## Structure

### Fixed Header

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ 
|Version| Traffic Class | Flow Label                            | 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ 
| Payload Length                | Next Header   | Hop Limit     | 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ 
|                                                               | 
+                                                               + 
|                                                               | 
+                     Source Address                            + 
|                                                               | 
+                                                               + 
|                                                               | 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ 
|                                                               | 
+                                                               + 
|                                                               | 
+                     Destination Address                       + 
|                                                               | 
+                                                               + 
|                                                               | 
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

### Extension Header

#### `0` Hop by Hop Options Header, [RFC 8200](https://www.rfc-editor.org/info/rfc8200)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |  Hdr Ext Len  |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               +
|                                                               |
.                                                               .
.                            Options                            .
.                                                               .
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
Can contain options among:
- [Pad1](#0x00-pad1-rfc-8200)
- [PadN](#0x01-padn-rfc-8200)
- [Router Alert](#0x05-router-alert-rfc-2711)
- [CALIPSO](#0x07-calipso-rfc-5570)
- [SMF DPD](#0x08-smf-dpd-rfc-6621)
- [Quick Start](#0x26-quick-start-rfc-4782)
- [(Deprecated)](#0x4d-deprecated)
- [RPL Option](#0x63-rpl-option-rfc-6553)
- [MPL Option](#0x6d-mpl-option-rfc-7731)
- [Endpoint Identification Option (Deprecated)](#0x8a-endpoint-identification-deprecated-draft-nimrod-eid)
- [Jumbo Payload](#0xc2-jumbo-payload-rfc-2675)
- [IPv6 DFF Header](#0xee-ipv6-dff-header-rfc-6971)
- [RFC3692-style Experiment](#0x1e-0x3e-0x5e-0x7e-0x9e-0xbe-0xde-0xfe-rfc3692-style-experiment-rfc4727)

#### `43` Routing Header, [RFC 8200](https://www.rfc-editor.org/info/rfc8200)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |  Hdr Ext Len  |  Routing Type | Segments Left |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
.                                                               .
.                       type-specific data                      .
.                                                               .
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

Type specific data format is determined by the routing type that can be:
- `0` Source Route (Deprecated), [RFC 2460](https://www.rfc-editor.org/info/rfc2460) and [RFC 5095](https://www.rfc-editor.org/info/rfc5095) ;
- `1` Nimrod, [Draft NIMROD EID](https://datatracker.ietf.org/doc/html/draft-ietf-nimrod-eid-00) ;
- `2` Type 2 Routing Header, [RFC 6275](https://www.rfc-editor.org/info/rfc6275) ;
- `3` RPL Source Route Header, [RFC 6275](https://www.rfc-editor.org/info/rfc6275) ;
- `4` Segment Routing Header (SRH), [RFC 8754](https://www.rfc-editor.org/info/rfc8754) ;
- `5` to `252` Unassigned ;
- `253` RFC-style Experiment 1, [RFC 4727](https://www.rfc-editor.org/info/rfc4727) ;
- `254` RFC-style Experiment 2, [RFC 4727](https://www.rfc-editor.org/info/rfc4727) ;
- `255` Reserved.

#### `44` Fragment Header [RFC 8200](https://www.rfc-editor.org/info/rfc8200)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |   Reserved    |      Fragment Offset    |Res|M|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         Identification                        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `50` Encapsulating Security Payload [RFC 4303](https://www.rfc-editor.org/info/rfc4303)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ ----
|               Security Parameters Index (SPI)                 | ^Int.
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ |Cov-
|                      Sequence Number                          | |ered
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ | ----
|                    Payload Data* (variable)                   | |   ^
~                                                               ~ |   |
|                                                               | |Conf.
+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ |Cov-
|               |     Padding (0-255 bytes)                     | |ered*
+-+-+-+-+-+-+-+-+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ |   |
|                               |  Pad Length   | Next Header   | v   v
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+ ------
|         Integrity Check Value-ICV   (variable)                |
~                                                               ~
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `51` Authentication Header, [RFC 4302](https://www.rfc-editor.org/info/rfc4302)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Next Header   |  Payload Len  |          RESERVED             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Security Parameters Index (SPI)               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                    Sequence Number Field                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
+                Integrity Check Value-ICV (variable)           |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `60` Destination Options Header, [RFC 8200](https://www.rfc-editor.org/info/rfc8200)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |  Hdr Ext Len  |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               +
|                                                               |
.                                                               .
.                            Options                            .
.                                                               .
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

Can contain options among:
- [Pad1](#0x00-pad1-rfc-8200) 
- [PadN](#0x01-padn-rfc-8200)
- [Tunnel Encapsulation Limit](#0x04-tunnel-encapsulation-limit-rfc-2473)
- [IPv6 Performance and Diagnostic Metrics (PDM)](#0x0f-ipv6-perfomance-diagnostique-pdm-rfc-8250)
- [(Deprecated)](#0x4d-deprecated)
- [Home Address](#0xc9-home-address-rfc-6275)
- [Endpoint Identification Option (Deprecated)](#0x8a-endpoint-identification-deprecated-draft-nimrod-eid)
- [ILNP Nonce](#0x8b-ilnp-nonce-rfc-6744)
- [Line Identification Option](#0x8c-line-identification-option-rfc-6788)
- [RFC3692-style Experiment](#0x1e-0x3e-0x5e-0x7e-0x9e-0xbe-0xde-0xfe-rfc3692-style-experiment-rfc4727)

#### `135` Mobility Header, [RFC 6275](https://www.rfc-editor.org/info/rfc6275)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Payload Proto |  Header Len   |   MH Type     |   Reserved    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               |
|                                                               |
.                                                               .
.                       Message Data                            .
.                                                               .
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `139` Host Identity Protocol, [RFC 7401](https://www.rfc-editor.org/info/rfc7401)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Next Header   | Header Length |0| Packet Type |Version| RES.|1|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|          Checksum             |           Controls            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                Sender's Host Identity Tag (HIT)               |
|                                                               |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|               Receiver's Host Identity Tag (HIT)              |
|                                                               |
|                                                               |
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
/                        HIP Parameters                         /
/                                                               /
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `140` Shim6 Protocol, [RFC 533](https://www.rfc-editor.org/info/rfc5533)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |       0       |1|                             |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                             |
|                      Receiver Context Tag                     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `253` and `254` Use for experimentation and testing, [RFC 3692](https://www.rfc-editor.org/info/rfc3692)

???

#### Unkown IPv6 Extension Headers, [RFC 7045](https://www.rfc-editor.org/info/rfc7045)

### Options
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+- - - - - - - - -
| Option Type   | Opt Data Len  | Otion Data
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+- - - - - - - - -
```

#### `0x00` Pad1, [RFC 8200](https://www.rfc-editor.org/info/rfc8200)
```
+-+-+-+-+-+-+-+-+
|       0       |
+-+-+-+-+-+-+-+-+
```
#### `0x01` PadN, [RFC 8200](https://www.rfc-editor.org/info/rfc8200)
```
+-+-+-+-+-+-+-+-++-+-+-+-+-+-+-+-+- - - - - - - - - 
|       1       | Opt Data Len   | Option Data
+-+-+-+-+-+-+-+-++-+-+-+-+-+-+-+-+- - - - - - - - -
```
#### `0x04` Tunnel Encapsulation Limit, [RFC 2473](https://www.rfc-editor.org/info/rfc2473)

```
   Option Type     Opt Data Len   Opt Data Len
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|0 0 0 0 0 1 0 0|       1       | Tun Encap Lim |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x05` Router Alert, [RFC 2711](https://www.rfc-editor.org/rfc/rfc2711.html)
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|0 0 0|0 0 1 0 1|0 0 0 0 0 0 1 0|        Value (2 octets)       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x07` CALIPSO, [RFC 5570](https://www.rfc-editor.org/info/rfc5570)

CALIPSO option along with the required (first) two fields of the Hop-By-Hop Option Header that envelops the CALIPSO option.  The design of the CALIPSO option is arranged to avoid the need for 16 bits of padding between the HDR EXT LEN field and the start of the CALIPSO option.
```
------------------------------------------------------------
| Next Header | Hdr Ext Len   | Option Type | Option Length|
+-------------+---------------+-------------+--------------+
|             CALIPSO Domain of Interpretation             |
+-------------+---------------+-------------+--------------+
| Cmpt Length |  Sens Level   |     Checksum (CRC-16)      |
+-------------+---------------+-------------+--------------+
|      Compartment Bitmap (Optional; variable length)      |
+-------------+---------------+-------------+--------------+
```

#### `0x08` SMF DPD, [RFC 6621](https://www.rfc-editor.org/info/rfc6621)

SMF_DPD, serve the purpose of unique packet identification for IPv6 I-DPD.
Additionally, the SMF_DPD option header provides a mechanism to guarantee non-collision of hash values for different packets when H-DPD is used.

If this is the only hop-by-hop option present, the optional TaggerId field (see below) is not included, and the size of the DPD packet identifier (sequence number) or hash token is 24 bits or less, this will result in the addition of 8 bytes to the IPv6 packet header including the "Next Header", "Header Extension Length", SMF_DPD option fields, and padding.

IPv6 SMF_DPD Hop-by-Hop Option Header
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                ...             |0|0|0|  01000  | Opt. Data Len |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|H|  DPD Identifier Option Fields or Hash Assist Value  ...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

IPv6 SMF_DPD Option Header in I-DPD mode
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                ...             |0|0|0|  01000  | Opt. Data Len |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|0|TidTy| TidLen|             TaggerId (optional) ...           |
+-+-+-+-+-+-+-+-+               +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                               |            Identifier  ...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

IPv6 SMF_DPD Option Header in H-DPD Mode
```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                ...             |0|0|0| OptType | Opt. Data Len |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|1|    Hash Assist Value (HAV) ...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x23` RPL Option, [RFC 6553](https://www.rfc-editor.org/info/rfc6553)

```
                                +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                                |  Option Type  |  Opt Data Len |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|O|R|F|0|0|0|0|0| RPLInstanceID |          SenderRank           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                         (sub-TLVs)                            |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x26` Quick Start, [RFC 4782](https://www.rfc-editor.org/rfc/rfc4782)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Option Type | Opt Data Len  | Quick start   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x0F` IPv6 Perfomance Diagnostique (PDM), [RFC 8250](https://www.rfc-editor.org/info/rfc8250)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Option Type  | Option Length |    ScaleDTLR  |     ScaleDTLS |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   PSN This Packet             |  PSN Last Received            |
|-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|   Delta Time Last Received    |  Delta Time Last Sent         |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x4D` (Deprecated)


#### `0x6D` MPL Option, [RFC 7731](https://www.rfc-editor.org/info/rfc7731)

```
                                +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                                |  Option Type  |  Opt Data Len |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| S |M|V|  rsv  |   sequence    |      seed-id (optional)       |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x8A` Endpoint Identification (Deprecated), [Draft NIMROD EID](https://datatracker.ietf.org/doc/html/draft-ietf-nimrod-eid-00)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Option Type  |  Opt Data Len |    Src Len    |    Dst Len    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|0 0 1 0 0                                                      |
+-+-                       Source EID                        -+-+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|0 0 1 0 0                                                      |
+-+-                     Destination EID                     -+-+
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x8B` ILNP Nonce, [RFC 6744](https://www.rfc-editor.org/info/rfc6744)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Next Header   | Hdr Ext Len   |  Option Type  | Option Length |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
/                         Nonce Value                           /
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x8C` Line Identification Option, [RFC 6788](https://www.rfc-editor.org/info/rfc6788)

```
                                +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                                |  Option Type  | Option Length |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| LineIDLen     |     Line ID...
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0xC2` Jumbo payload, [RFC 2675](https://www.rfc-editor.org/info/rfc2675)

```
                                +-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
                                |  Option Type  |      4        |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Packet length without fixed header > 65535                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                               |
...                       Data                                ...
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0xC9` Home Address, [RFC 6275](https://www.rfc-editor.org/info/rfc6275)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Payload Proto |  Header Len   |   MH Type     |   Reserved    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|           Checksum            |                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+                               |
|                                                               |
.                                                               .
.                       Message Data                            .
.                                                               .
|                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0xEE` IPv6 DFF Header, [RFC 6971](https://www.rfc-editor.org/info/rfc6971)

```
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Next Header  |  Hdr Ext Len  |  OptTypeDFF   | OptDataLenDFF |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|VER|D|R|0|0|0|0|        Sequence Number        |      Pad1     |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

#### `0x1E` `0x3E` `0x5E` `0x7E` `0x9E` `0xBE` `0xDE` `0xFE` RFC3692-style Experiment, [RFC4727](https://www.rfc-editor.org/info/rfc4727)

???

## Basic filtering based on recommendations of [RFC 9228](https://www.rfc-editor.org/info/rfc9288)


| EH and associated Options                       | Default |               Deployments                |                 Network                  |
| ----------------------------------------------- | :-----: | :--------------------------------------: | :--------------------------------------: |
| Hop-by-Hop Options Header                       |    /    |                    /                     |                    /                     |
| - Pad1                                          |   Any   |                   Any                    |                   Any                    |
| - PadN                                          |   Any   |                   Any                    |                   Any                    |
| - Router Alert                                  |  None   |       Only RSVP, MLD, MRD and GIST       |                   None                   |
| - CALIPSO                                       |   Any   |                   Any                    |                 Only MLS                 |
| - SMF_DPD                                       |  None   |                   None                   |                   None                   |
| - RPL Option                                    |   Any   |                   Any                    |             Only RPL Router              |
| - Quick-Start                                   |   Any   |            Have to allow TCP             |                   Any                    |
| - (Deprecated)                                  |  None   |                   None                   |                   None                   |
| - RPL Option                                    |  None   |                   None                   |                   None                   |
| - MPL Option                                    |   Any   |                   Any                    |        Have to allow MPL networks        |
| - Endpoint Identification (Deprecated)          |  None   |                   None                   |                   None                   |
| - Jumbo Payload                                 |  None   |       Only if jumbograms required        |                   None                   |
| - IPv6 DFF Header                               |         |                                          |                                          |
| - RFC3692-style Experiment                      |  None   |             Allow if needed              |                   None                   |
| Routing Header                                  |    /    |                    /                     |                    /                     |
| - Source Route (DEPRECATED)                     |  None   |                   None                   |                   None                   |
| - Nimrod (DEPRECATED)                           |  None   |                   None                   |                   None                   |
| - Type 2 Routing Header                         |   Any   |                   Any                    |                   Any                    |
| - RPL Source Route Header                       |  None   |                   None                   |                   None                   |
| - Segment Routing Header (SRH)                  |   Any   |                   Any                    |                   Any                    |
| - Unassigned                                    |   Any   |                   Any                    |                   Any                    |
| - RFC3692-style Experiment 1                    |  None   |             Allow if needed              |                   None                   |
| - RFC3692-style Experiment 2                    |  None   |             Allow if needed              |                   None                   |
| - Reserved                                      |   Any   |                   Any                    |                   Any                    |
| Fragment Header                                 |   Any   |            Have to accept DNS            |                   Any                    |
| Encapsulating Security Payload                  |   Any   |           Have to accept IPsec           |                   Any                    |
| Authentication Header                           |   Any   |           Have to accept IPsec           |                   Any                    |
| Destination Options Header                      |    /    |                    /                     |                    /                     |
| - Pad1                                          |   Any   |                   Any                    |                   Any                    |
| - PadN                                          |   Any   |                   Any                    |                   Any                    |
| - Tunnel Encapsulation Limit                    |   Any   |          Have to accept tunnel           |                   Any                    |
| - IPv6 Performance and Diagnostic Metrics (PDM) |         |                                          |                                          |
| - (Deprecated)                                  |  None   |                   None                   |                   None                   |
| - Home Adress                                   |   Any   |        Have to accept Mobile IPv6        |                   Any                    |
| - Endpoint Identification (Deprecated)          |  None   |                   None                   |                   None                   |
| - ILNP Nonce                                    |   Any   |           Have to allow ILNPv6           |                   Any                    |
| - Line Identification Option                    |  None   |                   None                   |                   None                   |
| - RFC3692-style Experiment                      |  None   |             Allow if needed              |                   None                   |
| Mobility Header                                 |   Any   |        Have to accept Mobile IPv6        |                   Any                    |
| Host Identity Protocol                          |   Any   |            Have to accept HIP            |                   Any                    |
| Shim6 Protocol                                  |   Any   |           Have to accept Shim6           |                   Any                    |
| Use for experimentation and testing             |  None   |              Only if needed              |            Only lab networks             |
| Unkown IPv6 Extension Headers                   |   Any   | Discard will slow down other deployments | Discard will slow down other deployments |
