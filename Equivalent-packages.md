* floating figures (see [#458](../issues/458))
  - built-in in LaTeX (placement on separate page with collected floats, top of split page, floats at the end)
  - [placeins](https://www.ctan.org/pkg/placeins) for ``\\FloatBarrier``
* text flow around figure in pagagraph (drop caps as special case [#394](../issues/394))
  - [wrapfig](https://www.ctan.org/pkg/wrapfig) in LaTeX
  - [lettrine](https://www.ctan.org/pkg/lettrine) for drop caps

  _UPDATE: Since SILE 0.12.1, a **dropcaps** package is provided, with much more robust functionality
  than the previous floating frame mechanism formerly used for this._

* TikZ ([#437](../issues/437))
* tables ([#45](../issues/45))
  - [ctable](https://www.ctan.org/pkg/ctable)
  - [booktabs](https://ctan.org/pkg/booktabs)
  - [tabu](https://www.ctan.org/pkg/tabu)

  _UPDATE: 3rd-party package [ptable.sile](https://github.com/Omikhleia/ptable.sile) is a possible way for addressing
  tables, with SILE 0.14.0 or upper._

* flexible footnotes ([#372](../issues/372))
  - [footmisc](https://www.ctan.org/pkg/footmisc)
  - [endnotes](https://www.ctan.org/pkg/endnotes)
* built-in document classes ([#455](../issues/455))
  - book, article, ...