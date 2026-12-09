# MSYS2 Keyring

* Repository: <https://github.com/msys2/MSYS2-keyring>
* Also see <https://wiki.archlinux.org/index.php/Pacman/Package_signing>

### Main Keys

| Main Key                                                                                                         | Full Fingerprint                           | Owner                                 | Algorithm |
|------------------------------------------------------------------------------------------------------------------|--------------------------------------------|---------------------------------------|-----------|
| [0xF40D263ECA25678A](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0xF40D263ECA25678A) | `D55E7A6D7CE9BA1587C0ACACF40D263ECA25678A` | [alexpux](https://github.com/Alexpux) | RSA-2048  |
| [0x9F418C233E652008](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0x9F418C233E652008) | `B91BCF3303284BF90CC043CA9F418C233E652008` | [nacho](https://github.com/nacho)     | RSA-2048  |
| [0xDA7EF2ABAEEA755C](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0xDA7EF2ABAEEA755C) | `9DD0D4217D75A33B896159E6DA7EF2ABAEEA755C` | [martell](https://github.com/martell) | RSA-4096  |
| [0x790AE56A1D3CFDDC](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0x790AE56A1D3CFDDC) | `6E8FEAFF9644F54EED90EEA0790AE56A1D3CFDDC` | [elieux](https://github.com/elieux)   | RSA-4096  |
| [0x755B8182ACD22879](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0x755B8182ACD22879) | `69985C5EB351011C78DF7F6D755B8182ACD22879` | [lazka](https://github.com/lazka)     | RSA-4096  |

### Packager Keys

Each of these keys is signed by at least three main keys.

| Packager Key                                                                                                     | Full Fingerprint                           | Owner                                 | Algorithm         |
|------------------------------------------------------------------------------------------------------------------|--------------------------------------------|---------------------------------------|-------------------|
| [0x5F92EFC1A47D45A1](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0x5F92EFC1A47D45A1) | `AD351C50AE085775EB59333B5F92EFC1A47D45A1` | [alexpux](https://github.com/Alexpux) | DSA-2048          |
| [0x974C8BE49078F532](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0x974C8BE49078F532) | `87771331B3F1FF5263856A6D974C8BE49078F532` | [elieux](https://github.com/elieux)   | RSA-4096/RSA-3072 |
| [0xFA11531AA0AA7F57](https://keyserver.ubuntu.com/pks/lookup?op=vindex&fingerprint=on&search=0xFA11531AA0AA7F57) | `5F944B027F7FE2091985AA2EFA11531AA0AA7F57` | [lazka](https://github.com/lazka)     | RSA-4096          |

### Main Key Signatures

| Packager Key | Main Key Signatures                                              |
|--------------|------------------------------------------------------------------|
| alexpux      | alexpux (SHA-1), nacho (SHA-1), martell (SHA-1), lazka (SHA-256) |
| elieux       | elieux (SHA-512), alexpux (SHA-256), lazka (SHA-256)             |
| lazka        | alexpux (SHA-256), lazka (SHA-256), elieux (SHA-512)             |

#### Changelog

* 2022-06-23: Disabled Martell's packager key
  (`C65EC8966983541D52B97A16D595C9AB2C51581E`)
* 2022-05-22: Disabled Ray's main key (`123D4D51A1793859C2BE916BBBE514E53E0D0813`)
* 2021-09-04: Disabled Ray's packager key (`909F9599D1A2046B21FAEB3C4DF3B7664CA56930`)
* 2020-10-02: Added lazka's main (`69985C5EB351011C78DF7F6D755B8182ACD22879`)
  and packager key (`5F944B027F7FE2091985AA2EFA11531AA0AA7F57`)
* 2020-10-02: Added elieux's main (`6E8FEAFF9644F54EED90EEA0790AE56A1D3CFDDC`)
  and packager key (`87771331B3F1FF5263856A6D974C8BE49078F532`)
* ...
