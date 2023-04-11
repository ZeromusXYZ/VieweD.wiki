# VPX

This is a custom file format used by _VieweD V1.0+_ that can be used to store parsed data of a project without the need of having a compactible parser. This can be useful for sending (partial) data of a capture to somebody for further analysis.
The file format itself is a xml file. It can be either the raw xml, or if it has a VPX as the first 3 bytes (followed by a version byte) it is a BZip compressed XML file.