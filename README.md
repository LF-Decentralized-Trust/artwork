# LF Decentralized Trust Logos

This repository holds the official artwork for LF Decentralized Trust, its projects, and its community groups, in standard formats. It replaces the shared Google Drive folder as the canonical copy.

Project logos come in PNG and SVG, in three layouts and three colour versions:

- **Layouts:** `horizontal` (icon beside the name), `stacked` (icon above the name) and `icon` (the mark alone, without the name).
- **Colours:** `color` for light backgrounds, `black` for one-colour use on light backgrounds, and `white` for dark backgrounds.

So a complete set is 18 files per project. Not every project has a complete set yet. Missing files are tracked as [issues](https://github.com/LF-Decentralized-Trust/artwork/issues).

Files follow one naming pattern:

```
projects/<project>/<layout>/<colour>/<project>-<layout>-<colour>.<ext>
lfdt/<layout>/<colour>/lfdt-<layout>-<colour>.<ext>
ecosystem/<name>/<name>-horizontal-<colour>.png
```

Use SVG wherever you can. The files are smaller, work in all modern browsers, and stay sharp in print and on high-resolution screens. Use PNG where SVG isn't supported. In most browsers you can right-click a logo to copy or save it.

A few files carry a suffix:

- `-legacy`: an older version, kept until a current equivalent exists.
- `-alt`: a second version of the same mark. Use the file without the suffix by default.
- `-CHECK-...`: needs review before use. The suffix says why.

## LF Decentralized Trust

- [LF Decentralized Trust](lfdt/)

## Projects

- [AnonCreds](projects/anoncreds/)
- [Besu](projects/besu/)
- [CREDEBL](projects/credebl/)
- [EUDIPLO](projects/eudiplo/)
- [Hiero](projects/hiero/)
- [Hyperledger Aries](projects/hyperledger-aries/)
- [Hyperledger Bevel](projects/hyperledger-bevel/)
- [Hyperledger Cacti](projects/hyperledger-cacti/)
- [Hyperledger Caliper](projects/hyperledger-caliper/)
- [Hyperledger Cello](projects/hyperledger-cello/)
- [Hyperledger Fabric](projects/hyperledger-fabric/)
- [Hyperledger FireFly](projects/hyperledger-firefly/)
- [Hyperledger Identus](projects/hyperledger-identus/)
- [Hyperledger Indy](projects/hyperledger-indy/)
- [Hyperledger Iroha](projects/hyperledger-iroha/)
- [Hyperledger Solang](projects/hyperledger-solang/)
- [IBC](projects/ibc/)
- [Iguazu](projects/iguazu/)
- [LINETH](projects/lineth/)
- [Lockness](projects/lockness/)
- [Minokawa](projects/minokawa/)
- [Paladin](projects/paladin/)
- [Panurus](projects/panurus/)
- [SMOOT](projects/smoot/)
- [ThunderID](projects/thunderid/)
- [Trust Over IP](projects/trust-over-ip/)
- [Web3j](projects/web3j/)

## Chapters, SIGs, Labs and programmes

- Chapters: [Africa](ecosystem/africa-chapter/), [Brazil](ecosystem/brazil-chapter/), [EU](ecosystem/eu-chapter/), [India](ecosystem/india-chapter/), [Japan](ecosystem/japan-chapter/), [Latinoamerica](ecosystem/latinoamerica-chapter/)
- Special interest groups: [Climate Action & Accounting](ecosystem/climate-action-accounting-sig/), [Financial Markets](ecosystem/financial-markets-sig/), [Healthcare](ecosystem/healthcare-sig/), [Media & Entertainment](ecosystem/media-entertainment-sig/), [Supply Chain & Trade Finance](ecosystem/supply-chain-trade-finance-sig/)
- Working groups: [Identity](ecosystem/identity-working-group/)
- Programmes: [Labs](ecosystem/labs/), [Mentorship Program](ecosystem/mentorship-program/), [Certified Service Provider](ecosystem/certified-service-provider/), [Training Partner](ecosystem/training-partner/)

## Trademark and logo policy

Use of LF Decentralized Trust and project logos and trademarks is governed by the [Linux Foundation trademark usage guidelines](https://www.linuxfoundation.org/legal/trademark-usage). Don't alter, recolour, stretch or crop the logos, and use the `white` version on dark backgrounds.

## Updates to this repo

To add or replace a logo, open a pull request. Name each file using the pattern above, in lowercase with hyphens, and put it in the folder that matches its name. Include an SVG where you have one, and say in the PR where the artwork came from.

Changes need two approvals: one from LF Decentralized Trust staff and one from a maintainer of the affected project. To replace a logo, overwrite the file at the same path so existing links keep working.
