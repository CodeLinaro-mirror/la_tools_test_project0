# QCOM Auto Manifest – Build & Release Guide

## Overview
This document provides instructions to set up the environment and build images using different supported methods.

---

## Prerequisites

<details>
<summary>Click to expand</summary>

- Configure `.netrc` file with QPM credentials  
  (Required to download proprietary meta layers)

- Pass the netrc file during build:
```bash
NETRC_FILE=<NETRC_FILE> kas-container
```

</details>

---

## Build Options

<details>
<summary>Click to expand</summary>

There are three supported ways to build the code:

- **Kas container build**
- **Kas multiconfig**
- **Meta layer manifest**

</details>

---

## Kas Container Build

<details>
<summary>Click to expand</summary>

### Sync Source
```bash
git clone -b LY.AU.0.2.1.r2-02200-gen5meta.0 https://git.codelinaro.org/clo/le/qcom-auto-manifest
cd qcom-auto-manifest
```

### sa8797
```bash
kas-container build kas/sa8797.yml:kas/qc-buildserver.yml
```

### sa8775-flex
```bash
kas-container build kas/sa8775-flex.yml:kas/qc-buildserver.yml
```

</details>

---

## Kas Multiconfig Build

<details>
<summary>Click to expand</summary>

### sa8775 + sa8797
```bash
kas-container build kas/sa8775-flex-sa8797-multiconfig.yml:kas/qc-buildserver.yml
```

</details>

---

## Meta Layer Manifest Build

<details>
<summary>Click to expand</summary>

### Sync Source
```bash
repo init -u https://git.codelinaro.org/clo/le/qcom-auto-manifest \
    -b release \
    -m LY.AU.0.2.1.r2-02200-gen5meta.0.xml

repo sync -j10
```

### Build – sa8797
```bash
source poky/build/conf/set_bb_env.sh -t sa8797
build-sa8797-image
```

### Build – sa8775-flex
```bash
source poky/build/conf/set_bb_env.sh -t sa8775-flex
build-sa775-flex-image
```

</details>

---

## Notes

<details>
<summary>Click to expand</summary>

- Ensure Docker is properly set up when using `kas-container`
- `.netrc` file must be accessible inside the container
- Use correct branch/tag corresponding to the release version

</details>
