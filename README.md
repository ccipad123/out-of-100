# Out of 100

A bilingual, offline risk communication visualizer using two equal groups of 100. All values are examples, independent of any individual. It illustrates frequencies and does not estimate a personal outcome.

## Run and deploy

Open index.html in a current desktop or mobile browser. No build, package, API key, analytics, or server is required. For a live demo, publish the directory as a static site with index.html at its root.

## Try it

1. Switch between the 2% to 1% and 40% to 20% presets. Both halve risk. The absolute changes differ by a factor of twenty.
2. Move either slider. Try a zero baseline and swap the groups.
3. Switch language and save the graphic. The image is drawn locally.

## Method

For two rates per 100 over the same period, the absolute difference in percentage points is B minus A. Relative change is (B-A)/A, expressed as a percentage and undefined when A is zero. Display values use magnitudes and verbal direction. These fictional examples do not imply a causal effect.

Reference — [NICE NG197, section 1.4](https://www.nice.org.uk/guidance/ng197/chapter/recommendations). All graphics are drawn with HTML, CSS, SVG and Canvas. No third-party assets.
