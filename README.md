## Overview

[VRCFT](https://github.com/benaclejames/VRCFaceTracking) - Jerry's templates is a Unity package that uses [VRCFury](https://vrcfury.com/download) that simply add face tracking animations and controllers to an avatar. When applied to an avatar will link [VRCFT](https://github.com/benaclejames/VRCFaceTracking) OSC communication to drive face tracking blendshapes on the avatar. 

## Requirements
* ⚠️Avatar with [SRanipal](https://docs.vrcft.io/docs/v4.0/category/intermediate), [ARkit](https://arkit-face-blendshapes.com/), or [UnifiedExpressions](https://docs.vrcft.io/docs/tutorial-avatars/tutorial-avatars-extras/unified-blendshapes) face tracking blend shapes (Case Sensitive). ⚠️
   * See blendshapes [Face Tracking Conversion](https://docs.google.com/spreadsheets/d/118jo960co3Mgw8eREFVBsaJ7z0GtKNr52IB4Bz99VTA/edit) for each standard naming.
   * Blendshapes are __NOT__ related to the headset you are using.
* Unity 2022
* VRChat SDK 3.10.6+
* VRCFury 1.1529.0+
* [VRCFaceTracking](https://docs.vrcft.io/docs/intro/getting-started) 
* ⚠️ Face tracking animations are pointed to the ```Body``` skinned mesh render (Case Sensitive) ⚠️
   * If face tracking shapes are on a different skinned mesh render. See Additional Setup - [Non-Standard Mesh Names](https://github.com/Adjerry91/VRCFaceTracking-Templates/wiki/Face-Tracking-Template-Setup#additional-setup---non-standard-mesh-names) in the detailed guide.
   * Rewrite feature is __NOT__ available on Modular Avatar prefabs.

## Credit Requirement
Products utilizing this project must include visible credit on their store or product page.\
Please include the following text and link:\
“Face tracking blendshapes are animated by [Adjerry91’s Face Tracking Templates](https://github.com/Adjerry91/VRCFaceTracking-Templates)”

## Quick Setup Guide

1. Add/Import [VRCFury](https://vrcfury.com/download)
2. Add/Import VRCFT Jerry's Templates from [Jerry's VRCFT Templates Listing](https://adjerry91.github.io/VRCFaceTracking-Templates/)
3. Go to ```Packages/VRCFT - Jerry's Templates/Prefabs``` in Unity project window\
<img width="307" height="117" alt="Q01_Prefabs" src="https://github.com/user-attachments/assets/af574c63-c830-4999-98f7-e23351cb2d58" />\
   _Note - There are two version of Unified Expressions template. Use normal one for TongueOut blend shape and use TongueSteps for TongueOutStep1 and TongueOutStep2 blend shapes._
4. Add the corresponding face tracking prefab onto your avatar
<img width="595" height="132" alt="Q02_Prefab_on_Avatar" src="https://github.com/user-attachments/assets/35567a77-c7e1-45b8-a977-77b363f3425f" />\
   * If not sure which standard shapes are being used, use the following [Face Tracking Spreadsheet](https://docs.google.com/spreadsheets/d/118jo960co3Mgw8eREFVBsaJ7z0GtKNr52IB4Bz99VTA/edit?usp=sharing)
5. Add ```FacialExpressionsDisabled``` and set to "FALSE" to the hand gestures transitions. The Prefab will NOT do this automatically. See detailed Wiki Guide for more information.

### See [Detailed Wiki guide](https://github.com/Adjerry91/VRCFaceTracking-Templates/wiki/Face-Tracking-Template-Setup) for more detailed setup directions.

### Prefab not working? Check the [Troubleshooting Wiki](https://github.com/Adjerry91/VRCFaceTracking-Templates/wiki/Troubleshooting)

## Video Guides
- Template setup guide [https://youtu.be/Ub1c6PiVc9U](https://youtu.be/Ub1c6PiVc9U)
- Template debug guide [https://youtu.be/Q4BN0xp_Tsg](https://youtu.be/Q4BN0xp_Tsg)

_Please note video guides can get out of date_

## Demos

Avatars using face tracking templates are available at [Jerry's Mod](https://vrchat.com/home/launch?worldId=wrld_b24fbb7c-9369-4cff-9242-32a35d44a8e8)

## Notes

* All parameters are exposed on the template prefab. Do NOT use FT/v2/ parameters as these are the raw data coming from OSC and majority of them are floats that are not networked sync'd. Please use OSCm/Proxy/FT/v2 parameters when using in custom animations.

## Change Log
[VRCFT - Jerry's Template Change Log](https://github.com/Adjerry91/VRCFaceTracking-Templates/blob/main/Packages/adjerry91.vrcft.templates/CHANGELOG.md)
