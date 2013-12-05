Work is under `css-regions` branch.

# `css-regions-selection` subbranch

Here you can find a set of experimental patches trying to fix the selection in documents with [CSS Regions](http://dev.w3.org/csswg/css-regions/).

Following example using breaks it seems to be working as expected: http://people.igalia.com/mrego/css/gaps/simple.html


## Selection algorithm

The idea of the algorithm is try to flatten the **render tree**, making ``RenderFlowThread`` objects transparent to navigation of the **render tree** during the selection.

We'll use the following **render tree** as example to explain the algorithm (it's the one generated in the [previous link](http://people.igalia.com/mrego/css/gaps/simple.html)).

    RenderView 0x722d60
      RenderBlock 0x720e70                  HTML    0x820f00 CLASS=html
        RenderBody 0x8ae500                 BODY    0x720e00 CLASS=body
          RenderBlock 0x8be980              DIV 0x8c0230 CLASS=region
            RenderNamedFlowFragment 0x8c11d0
          RenderBlock 0x8c1540              DIV 0x8c0420 CLASS=outside-region
            RenderText 0x8c1450             #text   0x8c13f0 "\n        outside region outside region outside region outside region "
            RenderInline 0x8c19d0           SPAN    0x8c16b0 CLASS=token
              RenderText 0x8c1840           #text   0x8c1a40 "word2"
            RenderText 0x8c1910             #text   0x8c18b0 " outside region outside region outside region outside region outside region\n    "
          RenderBlock 0x8c1e70              DIV 0x8c1b50 CLASS=region
            RenderNamedFlowFragment 0x8c2200
          RenderBlock 0x8be770              DIV 0x8c1d00 CLASS=outside-region
            RenderText 0x8c23c0             #text   0x8be8e0 "\n        outside region outside region outside region outside region "
            RenderInline 0x8c2960           SPAN    0x8c2430 CLASS=token
              RenderText 0x8c2a60           #text   0x8c2a00 "word4"
            RenderText 0x8c2bb0             #text   0x8c2b50 " outside region outside region outside region outside region outside region\n    "
          RenderBlock 0x8c2cc0              DIV 0x8c24c0 CLASS=region
            RenderNamedFlowFragment 0x8c32a0
          RenderBlock 0x8c2e50              DIV 0x8c2d90 CLASS=outside-region
            RenderText 0x8c3590             #text   0x8c3530 "\n        outside region outside region outside region outside region "
            RenderInline 0x8c3730           SPAN    0x8c3600 CLASS=token
              RenderText 0x8c3840           #text   0x8c37e0 "word6"
            RenderText 0x8c3ac0             #text   0x8c36c0 " outside region outside region outside region outside region outside region\n    "
          RenderBlock 0x8c05b0              DIV 0x8c38b0 CLASS=region
            RenderNamedFlowFragment 0x8c09e0
      RenderNamedFlowThread 0x8afbd0
        RenderBlock 0x8b04c0                DIV 0x8aecd0
          RenderBlock (anonymous) 0x8af440
            RenderInline 0x8b0b90           SPAN    0x8b1b00 CLASS=token
              RenderText 0x8b07d0           #text   0x8b0770 "word0"
            RenderText 0x8b0900             #text   0x8b08a0 " NamedFlow1 source1 region1 NamedFlow1 source1 region1 "
            RenderInline 0x8be180           SPAN    0x8b0970 CLASS=token
              RenderText 0x8be280           #text   0x8be220 "word1"
            RenderText 0x8be570             #text   0x8be510 " NamedFlow1 source1 region1 NamedFlow1 source1 region1 NamedFlow1 source1 region1\n        "
          RenderBlock 0x8be390              SPAN    0x8be2f0 CLASS=break
          RenderBlock (anonymous) 0x8bf030
            RenderText 0x8af570             #text   0x8af510 "\n        NamedFlow1 source1 region2 "
            RenderInline 0x8be6d0           SPAN    0x8be5e0 CLASS=token
              RenderText 0x8bf160           #text   0x8bf100 "word3"
            RenderText 0x8bf450             #text   0x8bf3f0 " NamedFlow1 source1 region2 NamedFlow1 source1 region2 NamedFlow1 source1 region2\n        "
          RenderBlock 0x8bf240              SPAN    0x8bf1d0 CLASS=break
          RenderBlock (anonymous) 0x8bf7f0
            RenderText 0x8bf710             #text   0x8bf6b0 " NamedFlow1 source1 region3 NamedFlow1 source1 region3 "
            RenderInline 0x8bf580           SPAN    0x8bf4c0 CLASS=token
              RenderText 0x8bf920           #text   0x8bf8c0 "word5"
            RenderText 0x8bfbb0             #text   0x8bf5f0 " NamedFlow1 source1 region3 NamedFlow1 source1 region3 NamedFlow1 source1 region3\n        "
          RenderBlock 0x8bfdb0              SPAN    0x8bf990 CLASS=break
          RenderBlock (anonymous) 0x8bff60
            RenderText 0x8bfe80             #text   0x8bfa60 " NamedFlow1 source1 region4 NamedFlow1 source1 region4 "
            RenderInline 0x8c01c0           SPAN    0x8bfc20 CLASS=token
              RenderText 0x8c0090           #text   0x8c0030 "word7"
            RenderText 0x8bfd40             #text   0x8bfce0 " NamedFlow1 source1 region4 NamedFlow1 source1 region4 NamedFlow1 source1 region4\n    "

The core of the selection's algorithm is in `RenderView::setSelection()`. Which transverses the **render tree** using `RenderObject::nextInPreOrder()` method, from the _start_ node to the _end_ node. That allows to keep the order of the selection which is needed for the gaps filling algorithm.

In the case of regions, _start_ and _end_ can be in a region (they'll be a node inside the flow thread) or not. On top of that, for example, _start_ can be out of any region and _end_ inside a region which make things more complicated. As you can see in the **render tree** it could not be direct to go from _start_ to _end_ depending on where they are.

There're different use cases that will be explained bellow:

* **Selection starts inside a region and ends in a different region (select from _word3_ to _word5_)**

  For example you start the selection in _word3_ (`0x8bf160`) which is in _region2_ (`0x8c2200`).

  Then the idea is that you get the last node of the _reiong2_ (`0x8c2200`) in the `RenderFlowThread`, in this case the `SPAN` (`0x8bf240`) and use the regular selection's algorithm to mark selected elements from _word3_ (`0x8bf160`) to `SPAN` (`0x8bf240`).

  Then it uses `RenderObject::nextInPreOrder()` method over the _region2_ (`0x8c2200`) in order to continue the selection. In this case it'll go to `DIV` (`0x8c1d00`).

  Again it uses `RenderObject::nextInPreOrder()` method which this time returns _region3_ (`0x8c32a0`). Like it's a region, the new patches will do they work and get the first and last nodes of _region3_ (`0x8c32a0`) in the `RenderFlowThread`, and move the selection to the first node. In this case it'll go to the _anonymous block_ `0x8bf7f0`.

  Finally, it'll keep using `RenderObject::nextInPreOrder()` till get _word5_ (`0x8bf8c0`) which is inside _region3_ (`0x8c32a0`).

* **Selection starts outside a region and ends outside a region (select from _word2_ to _word4_)**

  The idea is the same, you start the selection in _word2_ (`0x8c1840`) and you use `RenderObject::nextInPreOrder()` to explore the following objects.

  Until you reach a region, in this case _region2_ (`0x8c2200`), where the algorithm interfere and move the selection to the first node of the region in the `RenderFlowThread`, and move the selection to the firs node. In this case it'll go to the _anonymous block_ `0x8bf030`.

  Again once it gets the last node of the region, `SPAN` (`0x8bf240`), it moves back to the "regular" **render tree**. And it'll continue through `DIV` (`0x8c1d00`) till _word4_ (`0x8c2a00`).

* **Selection starts outside a region and ends inside a region (select from _word2_ to _word3_)**

  Again it follows the same rule, you start the selection in _word2_ (`0x8c1840`) and use `RenderObject::nextInPreOrder()` until you reach a region, _region2_ (`0x8c2200`).

  Then you continue inside the region till _word3_ (`0x8bf160`).

There are more possible cases, but the algorithm always follow the same rule and previous examples should be enough to get the idea.

It's important to understand that during the selection the selection state of the different `RenderObjects` is set to one of the following values (directly extracted from `RenderObject` code):

    enum SelectionState {
        SelectionNone, // The object is not selected.
        SelectionStart, // The object either contains the start of a selection run or is the start of a run
        SelectionInside, // The object is fully encompassed by a selection run
        SelectionEnd, // The object either contains the end of a selection run or is the end of a run
        SelectionBoth // The object contains an entire run or is the sole selected object in that run
    };

With the current patches we are also setting the selection state for the `RenderRegions`. Otherwise it could happen that `RenderBody` has only `SelectionStart` if the selection starts outside any region but ends inside a region. Marking the region as `SelectionEnd` causes that the body's state is `SelectionBoth`.

### Gaps filling algorithm

As you probably know in WebKit/Blink the selection not only highlights the selected text but it also fill some gaps on the top, left and right zones of the selected content (extending the hightailing beyond the text). Something similar to what a desktop editor usually do during selection.

The algorithm doing the gaps filling is quite complex, but we'll try to summarize it here.

Everything starts in `RenderView::setSelection()` when `RenderBlockSelectionInfo` objects are instantiated and `RenderBlock::selectionGapRectsForRepaint()` is called.

            RenderBlock* cb = o->containingBlock();
            while (cb && !cb->isRenderView()) {
                OwnPtr<RenderBlockSelectionInfo>& blockInfo = newSelectedBlocks.add(cb, nullptr).iterator->value;
                if (blockInfo)
                    break;
                blockInfo = adoptPtr(new RenderBlockSelectionInfo(cb));
                cb = cb->containingBlock();
            }

Basically the core is in `RenderBlock::selectionGaps()` which depending on the children will call `RenderBlock::inlineSelectionGaps()` and `RenderBlock::blockSelectionGaps()` accordingly.

Briefly the algorithm calculate the gaps for a `RenderBlock` and then navigate through its siblings till reach some node marked as `SelectionNone` (or there're no more sibling nodes).

So, when a `RenderBlockSelectionInfo` gaps for this object and its siblings are calculated. Then `RenderBlockSelectionInfo` for it's containing block is created too (till we reach the `RenderView`).

## Known issues

* **Gaps filling: Regions with auto height**

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-1.html

  Fixed in https://github.com/Igalia/webkit/commit/00e27c629c2b34ca59b6d31a6d5e6d153bbc6c9f

  For regions with auto height, if all the text of the region is selected, `lastLogicalTop` position will match with region's bottom.

  The idea is related with the fact that `RenderBlock::regionAtBlockOffset()` returns regions like an array: first={0,N-1}, second={N,M-1}, ... (as explained in a `RenderBlock` source comment). For that reason, when we're looking for the region in `lastLogicalTop` position, we're actually expecting the region that ends in that position, not the one that starts there, so we should subtract 1.

  Maybe it's needed to do improve it, as actually it's subtracting 1 and it should follow the same style than position for point patch and use `LayoutUnit::setRawValue()` (see [here](http://trac.webkit.org/browser/trunk/Source/WebCore/rendering/RenderRegion.cpp?rev=159057#L89)).

* **Gaps filling: 1 region with 2 flow threads**

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-2.html

  It works fine, but there's a small issue if you do it manually and select from _word1_ to _word2_. It can be related to position for point and where focus of selection is set in that moment.

* **Gaps filling: Nested regions**

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-3.html

* **Gaps filling: Render flow with several blocks between breaks**

  Example: http://people.igalia.com/mrego/css/gaps/simple-fail-4.html

* **Gaps filling: Render flow without breaks**

  Examples: http://people.igalia.com/mrego/css/gaps/simple-fail-5.html (using `BR` elements to force the positions of _words_) and http://people.igalia.com/mrego/css/gaps/simple-fail-6.html

  The problem here seems to be that `RenderBlock::selectionGaps()` method travel all siblings looking for nodes marked as `SelectionEnd` or `null`. Like the selection ends in _word4_ which is out of the `RenderFlowThread`, it selects the whole `RenderFlowThread`.