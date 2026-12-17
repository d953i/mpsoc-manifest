# AOSP 17 for AMD Zynq UltraScale+ MPSoC (ZynqMP)

Repo manifest for Android 17 (AOSP 17 QPR2, build CP4A.261205.010) on AMD ZynqMP boards.

### Supported boards
* AMD ZCU104 (XCZU7EV-2), product `zcu104`, with or without the PL design `zcu104_vcu` (VCU H.264/HEVC encoder,
  RGBA->NV12 converter, 8-plane PL display compositor; no PL pins, any stock ZCU104)
* AMD Kria KV260 Vision AI Starter Kit (K26 SOM), product `kv260`, CPU only (boot firmware in the SOM's QSPI,
  Android on the microSD card); `kv260_vcu` with the VCU coming soon

<img width="1023" height="576" alt="image" src="https://github.com/user-attachments/assets/22c7d427-0821-4916-aa8c-fa704e3da2e0" />


<img width="1021" height="576" alt="image" src="https://github.com/user-attachments/assets/bf29fb78-c863-44fb-93fc-a94037e5049a" />

### Manifest files
| File | What |
|---|---|
| `default.xml` | includes `zynqmp-android17-qpr2.xml` |
| `zynqmp-android17-qpr2.xml` | the release: AOSP + Android common kernel android17-6.18 + AMD boot firmware sources + GloDroid graphics + [aosp-zynqmp-devices](https://github.com/d953i/aosp-zynqmp-devices/tree/android17-qpr2) at `device/amd` |
| `aosp-android17-qpr2.xml` | AOSP 17 QPR2, every project pinned to the revision the release was built from |

### Get the source
```
mkdir -p ~/bin && curl -sSf https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo && chmod a+x ~/bin/repo
mkdir ~/aosp17_zynqmp && cd ~/aosp17_zynqmp
~/bin/repo init -u https://github.com/d953i/mpsoc-manifest -b zynqmp-android17-qpr2 --depth=1
~/bin/repo sync -c -j6 --no-tags --no-clone-bundle
```
Then build as described in [device/amd/README.md](https://github.com/d953i/aosp-zynqmp-devices/tree/android17-qpr2#build).

# Earlier releases (Mentor Embedded)
This is a landing page for Mentor Embedded Android releases for Xilinx Zynq UltraScale+ MPSoC

## Android 6 Marshmallow
### Supported boards
* [Xilinx Zynq UltraScale+ MPSoC ZCU102 Evaluation Kit][zcu102] - ES1 only boards are supported
* [Xilinx Zynq UltraScale+ MPSoC ZCU102 Evaluation Kit with iVeia Ozzy FMC][iveia_ozzy] - ES1 only boards are supported
* [Avnet UltraZed-EG SOM with IO Carrier Card][ultrazed_iocc] Note - ES1 only boards are supported

### Links and docs
* [Getting Started Guide][getting-started-android6]
* Latest Repo manifest file is in branch [zynqmp-android_6.0.1][manifest-android6]

## Android 7 Marshmallow
### Supported boards
* [Avnet UltraZed-EG SOM with IO Carrier Card][ultrazed_iocc] - ES1 only boards are supported
* Xilinx ZCU106. ES2/production silicon version of the board is supported
* [Xilinx ZCU102][zcu102] - ES2/production silicon version of the board is supported.

### Links and docs
* [Getting Started Guide][getting-started-android7]
* Latest Repo manifest file is in branch [zynqmp-android_7][manifest-android7]

## Android 8 Oreo
### Supported boards
* [Xilinx ZCU106][zcu106] - ES2/production silicon version of the board is supported. zcu106_vcu target also provides basic Xilinx VCU decoding functionality
* [Xilinx ZCU102][zcu102] - ES2/production silicon version of the board is supported.


### Links and docs
* [Getting Started Guide for the release based on Xilinx VCU TRD 2018.1][getting-started-android8]
* [Getting Started Guide for the release based on Xilinx VCU TRD 2018.3][getting-started-android8-20183]
* [Getting Started Guide for the release based on Xilinx VCU TRD 2019.2][getting-started-android8-20192]
* Latest Repo manifest file is in branch [zynqmp-android_8][manifest-android8]

[getting-started-android6]: https://github.com/MentorEmbedded/mpsoc-manifest/wiki/Getting-Started-with-Android-6-for-Xilinx-Zynq-UltraScale--MPSoC "Getting Started for Android 6 Marshmallow"
[manifest-android6]:https://github.com/MentorEmbedded/mpsoc-manifest/tree/zynqmp-android_6.0.1 "Repo manifest for Android 6 Marshmallow release"
[zcu102]:https://www.xilinx.com/products/boards-and-kits/ek-u1-zcu102-es2-g.html "ZCU102"
[zcu106]:https://www.xilinx.com/products/boards-and-kits/zcu106.html "ZCU106"
[ultrazed_iocc]:http://microzed.org/product/ultrazed-eg-starter-kit
[iveia_ozzy]:http://www.iveia.com/ozzy
[getting-started-android7]: https://github.com/MentorEmbedded/mpsoc-manifest/wiki/Getting-Started-with-Android-7-for-Xilinx-Zynq-UltraScale--MPSoC
[getting-started-android8]: https://github.com/MentorEmbedded/mpsoc-manifest/wiki/Getting-Started-with-Android-8-v2018.1-for-Xilinx-Zynq-UltraScale--MPSoC
[getting-started-android8-20183]: https://github.com/MentorEmbedded/mpsoc-manifest/wiki/Getting-Started-with-Android-8-v2018.3-for-Xilinx-Zynq-UltraScale--MPSoC
[getting-started-android8-20192]: https://github.com/MentorEmbedded/mpsoc-manifest/wiki/Getting-Started-with-Android-8-v2019.2-for-Xilinx-Zynq-UltraScale--MPSoC
[manifest-android7]:https://github.com/MentorEmbedded/mpsoc-manifest/tree/zynqmp-android_7 "Repo manifest for Android 7 Marshmallow release"
[manifest-android8]:https://github.com/MentorEmbedded/mpsoc-manifest/tree/zynqmp-android_8 "Repo manifest for Android 8 Oreo release"
