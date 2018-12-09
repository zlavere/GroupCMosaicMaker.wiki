# Requirements
> Allow users to create and save a digital mosaic.
# Part 1

## Open and display a source picture.
* Complete no known issues.

## Make the image scale to fit the view it is within
* Images scaled within a Grid, but the zoom feature allows the image to overflow. However, the user can zoom out to view the image as they please. 

## IO error handling
* Complete no known issues.

## Allow the specification of block size
*  Complete no known issues.

## Grid showing an outline of the blocks 
* Complete, would implement a different way knowing issues with zoom feature.

## Solid Mosaic
* Complete no known issues.

## (Basic) Image mosaic
* Complete no known issues

# Part 2
## Zoom feature implemented
* If grid overlay is displayed the program can lag (for me).

## Triangle "Blocks"
* Unimplemented

## Black and White of Mosaic
* Complete, no known issues.

# Part 3
## Display Palette as thumbnail
* Complete, no known issues.
* Takes a bit of time to load - 1 minute for 500, 50x50 images.

## Image once used once until all images are used
* Unimplemented

## Prevent image repetition
* We use OrderBy() on the palette images collection and .Take(5) to get the best 5. Then of those 5, we use a random index between 0 and 5 to select a random image that still fits in the well in the space.
* Complete, no known issues.