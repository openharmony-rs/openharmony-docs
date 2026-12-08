# Print_DefaultValue

```c
typedef struct Print_DefaultValue {...} Print_DefaultValue
```

## Overview

Enumerates default attributes of a printer, including the color mode, duplex mode, media type, paper size, margin, paper source, print quality, copies, resolution, and orientation.

<!--Device-typedef struct Print_DefaultValue {...} Print_DefaultValue--><!--Device-typedef struct Print_DefaultValue {...} Print_DefaultValue-End-->

**System capability**: SystemCapability.Print.PrintFramework

**Since**: 12

**Related module**: [Print](capi-basic-services-kit-print.md)

**Header file**: [ohprint.h](capi-ohprint-h.md)

## Summary

### Member variables

| Name | Description |
| -- | -- |
| [Print_ColorMode](capi-ohprint-h.md#print_colormode) defaultColorMode | Default color mode, which indicates the color mode of the print output. The value is determined by the color modes supported by the printer.<br><!--Device-Print_ColorMode defaultColorMode--><!--Device-Print_ColorMode defaultColorMode-End--> |
| [Print_DuplexMode](capi-ohprint-h.md#print_duplexmode) defaultDuplexMode | Default duplex mode, which indicates whether printing is single-sided or double-sided. The value is determined by the duplex modes supported by the printer.<br><!--Device-Print_DuplexMode defaultDuplexMode--><!--Device-Print_DuplexMode defaultDuplexMode-End--> |
| char \*defaultMediaType | Default media type, which indicates the type of media (such as ordinary paper or glossy paper) used for printing. The value is determined by the media types supported by the printer.<br><!--Device-char *defaultMediaType--><!--Device-char *defaultMediaType-End--> |
| char \*defaultPageSizeId | Default paper size ID, which indicates the paper size ID (such as **A4** or **Letter**) used for printing. The value is determined by the paper sizes supported by the printer.<br><!--Device-char *defaultPageSizeId--><!--Device-char *defaultPageSizeId-End--> |
| [Print_Margin](capi-print-print-margin.md) defaultMargin | Default margin, which indicates the margin settings of the printed page. The value is determined by the margins supported by the printer.<br><!--Device-Print_Margin defaultMargin--><!--Device-Print_Margin defaultMargin-End--> |
| char \*defaultPaperSource | Default paper source, which indicates the paper source (such as automatic paper feeder or manual feeding) used for printing. The value is determined by the paper sources supported by the printer.<br><!--Device-char *defaultPaperSource--><!--Device-char *defaultPaperSource-End--> |
| [Print_Quality](capi-ohprint-h.md#print_quality) defaultPrintQuality | Default print quality, which indicates the quality level of the print. The value is determined by the print quality supported by the printer.<br><!--Device-Print_Quality defaultPrintQuality--><!--Device-Print_Quality defaultPrintQuality-End--> |
| uint32_t defaultCopies | Default number of copies. The value must be greater than or equal to 1.<br><!--Device-uint32_t defaultCopies--><!--Device-uint32_t defaultCopies-End--> |
| [Print_Resolution](capi-print-print-resolution.md) defaultResolution | Default resolution, which indicates the resolution of the print. The value is determined by the resolutions supported by the printer.<br><!--Device-Print_Resolution defaultResolution--><!--Device-Print_Resolution defaultResolution-End--> |
| [Print_OrientationMode](capi-ohprint-h.md#print_orientationmode) defaultOrientation | Default print orientation, which indicates the orientation (such as portrait or landscape) of the print. The value is determined by the print orientations supported by the printer.<br><!--Device-Print_OrientationMode defaultOrientation--><!--Device-Print_OrientationMode defaultOrientation-End--> |
| char \*otherDefaultValues | Other default values in JSON format, which indicate additional default print attributes that are not listed in the preceding member variables. The key-value pairs that can be set are determined by the extended capabilities supported by the printer.<br><!--Device-char *otherDefaultValues--><!--Device-char *otherDefaultValues-End--> |


