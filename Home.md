# Precision SM

Precision SM is a Work Package of the EU project [Strong-2020](http://www.strong-2020.eu/)


## Goals



*   list up-to-date low energy experimental data for performing precise SM tests
    *   main topic: muon g-2 HVP calculation
    *   reference storage site [HEPdata](https://www.hepdata.com/)
*   organize and promote uploading of relevant experimental measurements to HEPdata
*   setup a web site for documentation
*   provide example code and recipes to use the data for precision SM tests


## Presentations



*   A.Lusiani, [DataBase for STRONG-2020](https://lusiani.web.cern.ch/lusiani/priv/lusiani-precision-sm-jun20.pdf), 3 June 2020
    *   brief introduction to what we want to do
*   A.Lusiani, [STRONG-2020 PrecisionSM web site](https://lusiani.web.cern.ch/lusiani/priv/lusiani-precision-sm-03jul20.pdf), 3 July 2020
    *   presentation of collaborative web site [https://precision-sm.github.io/](https://precision-sm.github.io/)


## PrecisionSM web site status

In addition to what is mentioned in the presentation of 3 July, the responsive plots of F. Ignatov have been copied and now are accessible.


## Links



*   PrecisionSM web site [https://precision-sm.github.io/](https://precision-sm.github.io/)
    *   git repository [https://github.com/precision-sm/precision-sm.github.io](https://github.com/precision-sm/precision-sm.github.io)
*   Nikola documentation
    *   [https://getnikola.com/getting-started.html](https://getnikola.com/getting-started.html)
    *   [https://getnikola.com/creating-a-site-not-a-blog-with-nikola.html](https://getnikola.com/creating-a-site-not-a-blog-with-nikola.html)
*   Github Pages documentation
    *   [https://pages.github.com/](https://pages.github.com/)
*   F .Ignatov web site
    *   [https://cmd.inp.nsk.su/~ignatov/vpl/vpolplot.html](https://cmd.inp.nsk.su/~ignatov/vpl/vpolplot.html)


## Meeting of 3 September 2020



*   A. Lusiani
    *   improvements on present realization of responsive plots
    *   better integration of responsive plots in Nikola web generator workflow
    *   [STRONG-2020 PrecisionSM status and plans](https://lusiani.web.cern.ch/lusiani/priv/lusiani-precision-sm-03sep20.pdf)
*   F. Ignatov
    *   summary of how plots production procedure
    *   [PDF slides](https://drive.google.com/file/d/19fREljDRUSWrgeGaTFd7SMuxYnGqdpxm/view?usp=sharing)
*   G.Venanzoni, [PDF slides](https://drive.google.com/file/d/19fREljDRUSWrgeGaTFd7SMuxYnGqdpxm/view?usp=sharing)
*   all:
    *   discussion on further progress
    *   one small aesthetic improvement is avoiding the fact that the axis labels fall outside the visible area in web pages with responsive plots, like in this example [https://precision-sm.github.io/vpl/jsplot_2.html?cid=etagamma](https://precision-sm.github.io/vpl/jsplot_2.html?cid=etagamma)


## Work done after the meeting



*   PyRoot example jupyter notebook to get data for two e+e- -> pi+pi- cross-sections from HEPData and plot them
    *   [https://gist.github.com/c979808908344933d8162cfe5883628b](https://gist.github.com/c979808908344933d8162cfe5883628b)
    *   data are retrieved in YAML format
    *   Fedor web page with the two plots: [https://cmd.inp.nsk.su/~ignatov/hepdata/jexample.html](https://cmd.inp.nsk.su/~ignatov/hepdata/jexample.html)