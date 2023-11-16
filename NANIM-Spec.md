# NANIM Spec
## Foreword
This article is meant primarily for power users that want to directly manipulate NANIM data. For information on using in-game tools to create NANIM files, take a look at [Animation Studio](https://github.com/Deweh/Native-Animation-Framework/wiki/Animation-Studio).\
\
This article covers version 2 of the NANIM spec, version 1 has been deprecated.

## Format
An NANIM file is a standard zip archive which contains an `anim_data` file, and optionally a `character_data` file. These files are standard [BSON](https://bsonspec.org/) data. A tool for converting between BSON and JSON is provided on [NAF's NexusMods page](https://www.nexusmods.com/fallout4/mods/73889?tab=files) for easy editing.\
\
The spec is mostly self-explanatory when viewing it in JSON form. However, animation timelines in version 2 may need some explaining. Animation timelines are an array of 8-element-long sub-arrays which represent keyframes. The 8 elements correspond directly to these floating point values:\
#1 - Time of the keyframe in seconds.\
#2 - X component of the bone's local position.\
#3 - Y component of the bone's local position.\
#4 - Z component of the bone's local position.\
#5 - W component of the bone's local quaternion rotation.\
#6 - X component of the bone's local quaternion rotation.\
#7 - Y component of the bone's local quaternion rotation.\
#8 - Z component of the bone's local quaternion rotation.\