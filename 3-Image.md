## Introduction

The data for an image is a flat stream of bytes, but it semantically represents a 2D grid, which is evident via the index computation via `row * image.extent.x() + col`. This transformation would also be useful when wanting to modify the colours of specific pixels in an image. Let's upgrade the ad-hoc `ImageData` type to accomodate both these features.

## Code




