Biosphere is one [organic computing](http://www.organic-computing.de/) implementation using the concept of [tissue](https://github.com/fernandohackbart/Biosphere/wiki/tissue) that composes organs and are composed of [cells](https://github.com/fernandohackbart/Biosphere/wiki/cell) and serve [services](https://github.com/fernandohackbart/Biosphere/wiki/services).

The tissue design should follow some norms:
*  The tissue itself benefits from the those definitions, the capabilities of the tissue are found also in each cell, and the relationship between the cell and the tissue should be described in a way that any cell could affect the tissue to heal a service and the tissue could affect a cell to heal one service.
*  Cell should be able to die without affecting the tissue or service. 
*  The tissue DNA should keep the totality of the knowledge about the tissue cells, services and behaviors.

The start of the Biosphere was on [autonomic computing](http://www-03.ibm.com/autonomic/pdfs/AC%20Blueprint%20White%20Paper%20V7.pdf) studies, the blog [Autonomic Behaviour blog](http://autonomicbehavior.blogspot.se/2012/07/an-introduction.html) have some blog entries that are the beginning of the work.


![Autonomic Computing](https://github.com/fernandohackbart/Biosphere/blob/master/documentation/autonomic-computing.png)

The organic computing expands the initial conceptualization of autonomic computing initially designed by IBM.

The tissue keeps its definition and structure using [the tissue DNA](https://github.com/fernandohackbart/Biosphere/wiki/DNA) which contains all the required definitions to keep the tissue alive and performing the organ required services.
