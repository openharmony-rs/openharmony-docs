# Markdown Gate Check Test

Use this page to check whether the documentation gate detects image paths with mismatched extension casing, missing JPEG images, and malformed Markdown links. Each group includes a valid control case.

## TC01 Uppercase PNG Extension

![PNG test image](figures/gate-test-image.PNG)

## TC02 Mixed-Case PNG Extension

![PNG test image](figures/gate-test-image.Png)

## TC03 Lowercase PNG Extension

![PNG test image](figures/gate-test-image.png)

## TC04 Missing JPEG Image with the .jpeg Extension

![Missing JPEG test image](figures/gate-test-missing.jpeg)

## TC05 Missing JPEG Image with the .jpg Extension

![Missing JPEG test image](figures/gate-test-missing.jpg)

## TC06 Valid JPEG Image with the .jpeg Extension

![JPEG test image](figures/gate-test-valid.jpeg)

## TC07 One Space Between the Link Label and Destination

[About This Kit] (core-file-kit-intro.md)

## TC08 Multiple Spaces Between the Link Label and Destination

[About This Kit]   (core-file-kit-intro.md)

## TC09 Missing Opening Square Bracket

About This Kit](core-file-kit-intro.md)

## TC10 Missing Closing Square Bracket

[About This Kit(core-file-kit-intro.md)

## TC11 Missing Opening Parenthesis

[About This Kit]core-file-kit-intro.md)

## TC12 Missing Closing Parenthesis

[About This Kit](core-file-kit-intro.md

## TC13 Valid Markdown Link

[About This Kit](core-file-kit-intro.md)
