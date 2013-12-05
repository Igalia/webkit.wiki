Work is under `css-regions` branch.

# `css-regions-selection` subbranch

Here you can find a set of experimental patches trying to fix the selection in documents with [CSS Regions](http://dev.w3.org/csswg/css-regions/).

Following example using breaks it seems to be working as expected: http://people.igalia.com/mrego/css/gaps/simple.html

## Known issues

### Gaps filling: Regions with auto height

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-1.html

  Fixed in https://github.com/Igalia/webkit/commit/00e27c629c2b34ca59b6d31a6d5e6d153bbc6c9f

  For regions with auto height, if all the text of the region is selected, `lastLogicalTop` position will match with region's bottom.

  The idea is related with the fact that `RenderBlock::regionAtBlockOffset()` returns regions like an array: first={0,N-1}, second={N,M-1}, ... (as explained in a `RenderBlock` source comment). For that reason, when we're looking for the region in `lastLogicalTop` position, we're actually expecting the region that ends in that position, not the one that starts there, so we should subtract 1.

  Maybe it's needed to do improve it, as actually it's subtracting 1 and it should follow the same style than position for point patch and use `LayoutUnit::setRawValue()` (see [here](http://trac.webkit.org/browser/trunk/Source/WebCore/rendering/RenderRegion.cpp?rev=159057#L89)).

### Gaps filling: 1 region with 2 flow threads

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-2.html

  It works fine, but there's a small issue if you do it manually and select from _word1_ to _word2_. It can be related to position for point and where focus of selection is set in that moment.

### Gaps filling: Nested regions

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-3.html

### Gaps filling: Render flow with several blocks between breaks

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-4.html

### Gaps filling: Render flow without breaks

  Examples: http://people.igalia.com/mrego/css/gaps/simple-fail-5.html (using `BR` elements to force the positions of _words_) and http://people.igalia.com/mrego/css/gaps/simple-fail-6.html

  The problem here seems to be that `RenderBlock::selectionGaps()` method travel all siblings looking for nodes marked as `SelectionEnd` or `null`. Like the selection ends in _word4_ which is out of the `RenderFlowThread`, it selects the whole `RenderFlowThread`.
