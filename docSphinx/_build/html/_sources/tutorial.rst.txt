
.. meta::
   :description: Documentation of the Digraph3 collection of python3 modules for fair and justiable algorithmic decision theory
   :keywords: Algorithmic Decision Theory, Fair and Justifiable Algorithms, Outranking Digraphs, MIS and kernels, Multiple Criteria Decision Support, Bipolar-valued Epistemic Logic

.. raw:: latex

   \begingroup
   \sphinxsetup{%
         verbatimwithframe=false,
         VerbatimColor={named}{OldLace},
	 %VerbatimHighlightColor={named}{Azure},	 
         hintBorderColor={named}{LightCoral},
         attentionborder=3pt,
         attentionBorderColor={named}{Crimson},
         attentionBgColor={named}{FloralWhite},
         noteborder=2pt,
         noteBorderColor={named}{Olive},
         cautionborder=3pt,
         cautionBorderColor={named}{Cyan},
         cautionBgColor={named}{LightCyan}}

.. role:: raw-html(raw)
    :format: html
	   
.. _Tutorials-label:

====================
 Digraph3 Tutorials
====================

.. only:: html

   :Author: Raymond Bisdorff, Emeritus Professor of Applied Mathematics and Computer Science, University of Luxembourg
   :Url: https://rbisdorff.github.io/
   :Version: |version| (release: |release|)
   :PDF version: `6.7 MB <_static/digraph3Tutorial.pdf>`_ 
   :Copyright: `R. Bisdorff <_static/digraph3_copyright.html>`_ 2013-2026

.. _Tutorial-label:

.. only:: html
	  
   :New:
      - The tutorial on :ref:`Computing a best choice recommendation <Rubis-Tutorial-label>` has been udated
      - Two case studies on :ref:`fairly matching students and internships <InternshipsMatching-Tutorial-label>` and :ref:`fairly matching classmates into partner pairs <RoommatesMatching-Tutorial-label>`
      - A tutorial on :ref:`partially ranking from multiple incommensurable performance criteria <Partial-Ranking-Tutorial-label>`
      - The *Bachet* ranking rules are illustrated in the tutorial on :ref:`ranking with multiple incommensurable criteria <Ranking-Tutorial-label>`
          
   **Abstract**

   The tutorials in this document describe the practical usage of our *Digraph3* Python3 software resources in the field of *Algorithmic Decision Theory* and more specifically in **outranking** based *Multiple Criteria Decision Analysis* [70]_. They mainly illustrate practical tools for a Master Course |location_link4| at the University of Luxembourg. The document contains first a set of tutorials introducing the main objects available in the Digraph3 collection of Python3 modules, like **bipolar-valued digraphs**, **outranking digraphs**, and **multicriteria performance tableaux**. The second and methodological set of tutorials is decision problem oriented and shows how to edit multicriteria performance tableaux, how to compute the potential **winner(s)** of an election, how to build a **best choice recommendation**, and how to **rate** or **linearly rank** with multiple incommensurable performance criteria. We finally discuss the **fair intergroup** and **intragroup pairing** problems. A third part presents five **evaluation** and **decision case studies** illustrating selection, ranking, rating and pairing problems. A fourth and fifth part present tools for working with **big outranking digraphs**. The last part is devoted to **undirected graphs** with a tutorial on how to compute **non isomorphic maximal independent sets** (kernels) in the n-cycle graph. Special tutorials are finally introducing  **perfect** graphs, like *split*, *interval* and *permutation* graphs.
	
   **Contents**


   * :ref:`Working with digraphs and outranking digraphs <Working-With-Digraphs-label>`
   
       * :ref:`Introduction to the Digraph3 software resources <Digraphs-Tutorial-label>`
       * :ref:`Working with the digraphs module <Digraph-Tools-label>`
       * :ref:`Working with the outrankingDigraphs module <OutrankingDigraphs-Tutorial-label>`
      
   * :ref:`Evaluation and decision models and tools <Evaluation-Decision-Methods-label>`
   
       * :ref:`Computing a best choice recommendation <Rubis-Tutorial-label>`
       * :ref:`How to create a new performance tableau instance <New-PerformanceTableau-Tutorial-label>`
       * :ref:`Generating random performance tableaux <RandomPerformanceTableau-Tutorial-label>`
       * :ref:`Linearly ranking with multiple incommensurable criteria <Ranking-Tutorial-label>`
       * :ref:`Partially ranking with multiple incommensurable criteria <Partial-Ranking-Tutorial-label>`
       * :ref:`Rating into relative performance quantiles <QuantilesRating-Tutorial-label>`
       * :ref:`Rating-by-ranking with learned performance quantile limits <LearnedRating-Tutorial-label>`
       * :ref:`Computing the winner of a ranked voting election <LinearVoting-Tutorial-label>`
       * :ref:`Computing fair intergroup pairings <Fair-InterGroup-Pairings-label>`
       * :ref:`Computing fair intragroup pairings <Fair-IntraGroup-Pairings-label>`
   
   * :ref:`Evaluation and decision case studies <Case-Studies-label>`
   
       * :ref:`Alice’s best choice: A selection case study <Alice-Tutorial-label>`
       * :ref:`The best academic Computer Science Depts: A ranking case study <THERanking-Tutorial-label>`
       * :ref:`The best students, where do they study? A rating case study <RatingUniversities-Tutorial-label>`
       * :ref:`How to fairly match classmates into partner pairs? An intragroup pairing case study <RoommatesMatching-Tutorial-label>`	 
       * :ref:`How to match students and internships? An intergroup pairing case study <InternshipsMatching-Tutorial-label>`
       * :ref:`Exercises <Exercises-label>`

   * :ref:`Working with big outranking digraphs <BigDigraphs-Tutorial-label>`

       * :ref:`Sparse bipolar-valued outranking digraphs <SparseOutranking-Tutorial-label>`
       * :ref:`Using the Digraph3 multiprocessing resources <Multiprocessing-Tutorial-label>`
       * :ref:`Ranking of big performance tableaux <HPC-Tutorial-label>`

   * :ref:`HPC-Ranking of big sparse outranking digraphs <HPC-Ranking-Tutorial-label>`

       * :ref:`On a common 2023 desktop computer <HPC-CommonDesktop-Tutorial-label>`
       * :ref:`On the HPC plaform of the University of Luxembourg <HPC-UNILU-Platform-Tutorial-label>`
       * :ref:`On the EuroHPC MeluXina supercomputer <HPC-Meluxina-Tutorial-label>`	 
     
   * :ref:`Moving on to undirected graphs <Moving-To-Graphs-label>`
     
       * :ref:`Working with the graphs module <Graphs-Tutorial-label>`
       * :ref:`Computing the non isomorphic MISs of the 12-cycle graph <IsomorphicMIS-Tutorial-label>`
       * :ref:`About comparability, split, interval and permutation graphs <Permutation-Tutorial-label>`
       * :ref:`On tree graphs and graph forests <Trees-Tutorial-label>`

   * Appendices
     
       * :ref:`Bibliography <Appendices-label>`
       * :ref:`Endnotes <Endnotes-label>`
       * `General Index <genindex.html>`_ , all classes, functions and terms
       * `Module Index <py-modindex.html>`_ , quick access to all the Digraph3 modules

-------------------------------------

.. highlight:: python
   :linenothreshold: 2

.. only:: latex

   .. raw:: latex

      \textbf{\Large{A. Tutorials of the \textsc{Digraph3} Resources}}

      \href{https://digraph3.readthedocs.io/en/latest/index.html}{HTML Version}
      \vspace{5mm}

   The tutorials in this document describe the practical usage of our *Digraph3* Python3 software resources in the field of *Algorithmic Decision Theory* and more specifically in **outranking** based *Multiple Criteria Decision Aid* (MCDA). They mainly illustrate practical tools for a Master Course |location_link4| at the University of Luxembourg. The document contains first a set of tutorials introducing the main objects available in the Digraph3 collection of Python3 modules, like **bipolar-valued digraphs**, **outranking digraphs**, and **multicriteria performance tableaux**. The second and methodological set of tutorials is decision problem oriented and shows how to edit multicriteria performance tableaux, how to compute the potential **winner(s)** of an election, how to build a **best choice recommendation**, and how to **rate** or **linearly rank** with multiple incommensurable performance criteria. We finally discuss the **fair intergroup** and **intragroup pairing** problems. A third part presents five **evaluation** and **decision case studies**. A fourth and fifth part present tools for working with big performance tableaux and digraphs. The last part is devoted to **undirected graphs** with a tutorial on how to compute **non isomorphic maximal independent sets** (kernels) in the n-cycle graph. Special tutorials are finally introducing  **perfect** graphs, like *split*, *interval* and *permutation* graphs. 

   .. raw:: latex

      \sphinxtableofcontents

.. _Working-With-Digraphs-label:

Working with digraphs and outranking digraphs
=============================================

This first part of the tutorials introduces the Digraph3 software collection of Python programming resources.

.. contents:: 
	:depth: 1
	:local:

-------------------

.. _Digraphs-Tutorial-label:

Working with the *Digraph3* software resources
----------------------------------------------

.. contents:: 
	:depth: 2
	:local:

Purpose
```````
The basic idea of the Digraph3 Python resources is to make easy python interactive sessions or write short Python3 scripts for computing all kind of results from a bipolar-valued digraph or graph. These include such features as best-choice recommendations, linear rankings, performance ratings, fair pairings, etc. Most of the available computing resources are meant to illustrate a Master Course |location_linkHTML1| |location_linkLatex1| given at the University of Luxembourg in the context of its *Master in Information and Computer Science* (MICS). 

The Python development of these computing resources offers the advantage of an easy to write and maintain OOP source code as expected from a performing scripting language without loosing on efficiency in execution times compared to compiled languages such as C++ or Java.

.. |location_linkHTML1| raw:: html

   <a href="http://hdl.handle.net/10993/37933" target="_blank"> on Algorithmic Decision Theory</i></a>

.. |location_linkLatex1| raw:: latex

   on \emph{Algorithmic Decision Theory}


Downloading of the Digraph3 resources
`````````````````````````````````````

Using the Digraph3 modules is easy. You only need to have installed on your system the `Python <https://www.python.org/doc/>`_ programming language of version 3.+ (readily available under Linux and Mac OS).

Several download options (easiest under Linux or Mac OS-X) are given.

1. (*Recommended*) With a browser access, download and extract the latest distribution zip archive from

   https://github.com/rbisdorff/Digraph3  or, from

   https://sourceforge.net/projects/digraph3

2. By using a git client either, cloning from github

.. code-block:: bash
   
    ...$ git clone https://github.com/rbisdorff/Digraph3 

3. Or, from sourceforge.net

.. code-block:: bash    

    ...$ git clone https://git.code.sf.net/p/digraph3/code Digraph3 


.. only:: html

	  See the `Installation section <techDoc.html#installation>`_ in the Technical Reference.

	  
Starting a Python3 terminal session
```````````````````````````````````

You may start an interactive Python3 terminal session in the *Digraph3* directory.

.. code-block:: bash 
   :linenos:

   $HOME/.../Digraph3$ python3
   Python 3.12.3 (main, Aug 14 2025, 17:47:21) [GCC 13.3.0] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>

For exploring the classes and methods provided by the *Digraph3* modules (see the `Reference manual <techDoc.html>`_) enter the *Python3* commands following the session prompts marked with ``>>>`` or ``...`` . The lines without the prompt are console output from the Python3 interpreter.

.. code-block:: pycon
   :name: digraphs
   :caption: Generating a random digraph instance
   :linenos:
   :emphasize-lines: 3,11-12

   >>> from randomDigraphs import RandomDigraph
   >>> dg = RandomDigraph(order=5,arcProbability=0.5,seed=101)
   >>> dg
    *------- Digraph instance description ------*
    Instance class   : RandomDigraph
    Instance name    : randomDigraph
    Digraph Order      : 5
    Digraph Size       : 12
    Valuation domain : [-1.00; 1.00]
    Determinateness  : 100.000
    Attributes       : ['actions', 'valuationdomain', 'relation',
			'order', 'name', 'gamma', 'notGamma',
			'seed', 'arcProbability', ]

In :numref:`digraphs` we import, for instance, from the :py:mod:`randomDigraphs` module the :py:class:`~randomDigraphs.RandomDigraph` class in order to generate a random *digraph* object *dg* of order 5 - number of nodes called (decision) *actions* - and arc probability of 50%. We may directly inspect the content of python object *dg* (Line 3).

.. note:: For convenience of redoing the computations, all python code-blocks show in the upper right corner a specific **copy button** which allows to both copy *only* code lines, i.e. lines starting with '>>>' or '...', and stripping the console prompts. The copied code lines may hence be right away *pasted* into a Python console session.


*Digraph* object structure
``````````````````````````

All :py:class:`~digraphs.Digraph` objects contain at least the following attributes (see :numref:`digraphs` Lines 11-12):

0. A **name** attribute, holding usually the actual name of the stored instance that was used to create the instance; 
1. A ordered dictionary of digraph nodes called **actions** (decision alternatives) with at least a 'name' attribute;
2. An **order** attribute containing the number of graph nodes (length of the actions dictionary) automatically added by the object constructor;
3. A logical characteristic **valuationdomain** dictionary with three decimal entries: the minimum ( Decimal('-1.0'), means certainly false), the median ( Decimal('0.0'), means missing information) and the maximum characteristic value ( Decimal('+1.0'), means certainly true);
4. A double dictionary called **relation** and indexed by an oriented pair of actions (nodes) and carrying a decimal characteristic value in the range of the previous valuation domain;
5. Its associated **gamma** attribute, a dictionary containing the direct successors, respectively predecessors of each action, automatically added by the object constructor;
6. Its associated **notGamma** attribute, a dictionary containing the actions that are not direct successors respectively predecessors of each action, automatically added by the object constructor.

.. only:: html

    See the technical documentation of the root :py:class:`digraphs.Digraph` class.

Permanent storage
`````````````````

The :py:func:`~digraphs.Digraph.save` method stores the digraph object *dg* in a file named 'tutorialDigraph.py',

   >>> dg.save('tutorialDigraph')
    *--- Saving digraph in file: <tutorialDigraph.py> ---*

with the following content

.. code-block:: python
   :linenos:

   from decimal import Decimal
   from collections import OrderedDict
   actions = OrderedDict([
    ('a1', {'shortName': 'a1', 'name': 'random decision action'}),
    ('a2', {'shortName': 'a2', 'name': 'random decision action'}),
    ('a3', {'shortName': 'a3', 'name': 'random decision action'}),
    ('a4', {'shortName': 'a4', 'name': 'random decision action'}),
    ('a5', {'shortName': 'a5', 'name': 'random decision action'}),
    ])
   valuationdomain = {'min': Decimal('-1.0'),
                      'med': Decimal('0.0'),
		      'max': Decimal('1.0'),
		      'hasIntegerValuation': True, # repr. format
		      }
   relation = {
    'a1': {'a1':Decimal('-1.0'), 'a2':Decimal('-1.0'),
	   'a3':Decimal('1.0'), 'a4':Decimal('-1.0'),
	   'a5':Decimal('-1.0'),},
    'a2': {'a1':Decimal('1.0'), 'a2':Decimal('-1.0'),
	   'a3':Decimal('-1.0'), 'a4':Decimal('1.0'),
	   'a5':Decimal('1.0'),},
    'a3': {'a1':Decimal('1.0'), 'a2':Decimal('-1.0'),
	   'a3':Decimal('-1.0'), 'a4':Decimal('1.0'),
	   'a5':Decimal('-1.0'),},
    'a4': {'a1':Decimal('1.0'), 'a2':Decimal('1.0'),
	   'a3':Decimal('1.0'), 'a4':Decimal('-1.0'),
	   'a5':Decimal('-1.0'),},
    'a5': {'a1':Decimal('1.0'), 'a2':Decimal('1.0'),
           'a3':Decimal('1.0'), 'a4':Decimal('-1.0'),
	   'a5':Decimal('-1.0'),},
    }

Inspecting a *Digraph* object
`````````````````````````````

We may reload (see :numref:`tutorialDigraph`) the previously saved digraph object from the file named 'tutorialDigraph.py' with the :py:class:`~digraphs.Digraph` class constructor and different *show* methods (see :numref:`tutorialDigraph` below) reveal us that *dg* is a *crisp*, *irreflexive*  and *connected* digraph of *order* five.

.. code-block:: pycon
   :name: tutorialDigraph
   :caption: Random crisp digraph example
   :linenos:
   :emphasize-lines: 3,18,28,31

   >>> from digraphs import Digraph		     
   >>> dg = Digraph('tutorialDigraph')
   >>> dg.showShort()
    *----- show short -------------*
    Digraph          : tutorialDigraph
    Actions          : OrderedDict([
     ('a1', {'shortName': 'a1', 'name': 'random decision action'}),
     ('a2', {'shortName': 'a2', 'name': 'random decision action'}),
     ('a3', {'shortName': 'a3', 'name': 'random decision action'}),
     ('a4', {'shortName': 'a4', 'name': 'random decision action'}),
     ('a5', {'shortName': 'a5', 'name': 'random decision action'})
     ])
    Valuation domain : {
     'min': Decimal('-1.0'),
     'max': Decimal('1.0'),
     'med': Decimal('0.0'), 'hasIntegerValuation': True
     }
   >>> dg.showRelationTable()
    * ---- Relation Table -----
      S   |  'a1'  'a2'  'a3'  'a4'  'a5'	  
    ------|-------------------------------
     'a1' |   -1    -1     1    -1    -1	 
     'a2' |    1    -1    -1     1     1	 
     'a3' |    1    -1    -1     1    -1	 
     'a4' |    1     1     1    -1    -1	 
     'a5' |    1     1     1    -1    -1	 
    Valuation domain: [-1;+1]
   >>> dg.showComponents() 
    *--- Connected Components ---*
    1: ['a1', 'a2', 'a3', 'a4', 'a5']
   >>> dg.showNeighborhoods()
    Neighborhoods:
      Gamma     :
    'a1': in => {'a2', 'a4', 'a3', 'a5'}, out => {'a3'}
    'a2': in => {'a5', 'a4'}, out => {'a1', 'a4', 'a5'}
    'a3': in => {'a1', 'a4', 'a5'}, out => {'a1', 'a4'}
    'a4': in => {'a2', 'a3'}, out => {'a1', 'a3', 'a2'}
    'a5': in => {'a2'}, out => {'a1', 'a3', 'a2'}
      Not Gamma :
    'a1': in => set(), out => {'a2', 'a4', 'a5'}
    'a2': in => {'a1', 'a3'}, out => {'a3'}
    'a3': in => {'a2'}, out => {'a2', 'a5'}
    'a4': in => {'a1', 'a5'}, out => {'a5'}
    'a5': in => {'a1', 'a4', 'a3'}, out => {'a4'}

The :py:func:`~digraphs.Digraph.exportGraphViz()` method generates in
the current working directory a 'tutorialDigraph.dot' file and a
'tutorialdigraph.png' picture of the tutorial digraph *dg* (see :numref:`tutorialDigraphFig`), if the `graphviz <https://graphviz.org/>`_ tools are installed on your system [1]_.

.. code-block:: pycon
   :linenos:

   >>> dg.exportGraphViz('tutorialDigraph')
    *---- exporting a dot file do GraphViz tools ---------*
    Exporting to tutorialDigraph.dot
    dot -Grankdir=BT -Tpng tutorialDigraph.dot -o tutorialDigraph.png

.. figure:: tutorialDigraph.png
   :name: tutorialDigraphFig 	    
   :width: 300 px
   :align: center

   The tutorial crisp digraph
   
Further methods are provided for inspecting this :py:class:`~digraphs.Digraph` object *dg* , like the following :py:func:`~digraphs.Digraph.showStatistics()` method.

.. code-block:: pycon
   :name: showStatistics
   :caption: Inspecting a Digraph object
   :linenos:
   :emphasize-lines: 5,7,16

   >>> dg.showStatistics()
    *----- general statistics -------------*
    for digraph              : <tutorialDigraph.py>
    order                    : 5 nodes
    size                     : 12 arcs
    # indeterminate          : 0 arcs
    determinateness (%)      : 100.0
    arc density              : 0.60
    double arc density       : 0.40
    single arc density       : 0.40
    absence density          : 0.20
    strict single arc density: 0.40
    strict absence density   : 0.20
    # components             : 1
    # strong components      : 1
    transitivity degree (%)  : 60.0
			     : [0, 1, 2, 3, 4, 5]
    outdegrees distribution  : [0, 1, 1, 3, 0, 0]
    indegrees distribution   : [0, 1, 2, 1, 1, 0]
    mean outdegree           : 2.40
    mean indegree            : 2.40
			     : [0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10]
    symmetric degrees dist.  : [0, 0, 0, 0, 1, 4, 0, 0, 0, 0, 0]
    mean symmetric degree    : 4.80
    outdegrees concentration index   : 0.1667
    indegrees concentration index    : 0.2333
    symdegrees concentration index   : 0.0333
				     : [0, 1, 2, 3, 4, 'inf']
    neighbourhood depths distribution: [0, 1, 4, 0, 0, 0]
    mean neighbourhood depth         : 1.80 
    digraph diameter                 : 2
    agglomeration distribution       : 
    a1 : 58.33
    a2 : 33.33
    a3 : 33.33
    a4 : 50.00
    a5 : 50.00
    agglomeration coefficient        : 45.00

These *show* methods usually rely upon corresponding *compute* methods, like the :py:meth:`~digraphs.Digraph.computeSize`, the :py:meth:`~digraphs.Digraph.computeDeterminateness` or the :py:meth:`~digraphs.Digraph.computeTransitivityDegree` method (see :numref:`showStatistics` Line 5,7,16).

.. code-block:: pycon
   :linenos:

   >>> dg.computeSize()
    12
   >>> dg.computeDeterminateness(InPercents=True)
    Decimal('100.00')
   >>> dg.computeTransitivityDegree(InPercents=True)
    Decimal('60.00')

Mind that *show* methods output their results in the Python console. We provide also some *showHTML* methods which output their results in a system browser's window.

   >>> dg.showHTMLRelationMap(relationName='r(x,y)',rankingRule=None)

.. figure:: relationMap1.png
   :name: relationMap1    
   :width: 350 px
   :align: center

   Browsing the relation map of the tutorial digraph
   
In :numref:`relationMap1` we find confirmed again that our random digraph instance *dg*, is indeed a crisp, i.e. 100% determined digraph instance.

Special *Digraph* instances
```````````````````````````

Some constructors for universal digraph instances, like the :py:class:`~digraphs.CompleteDigraph`, the :py:class:`~digraphs.EmptyDigraph` or the *circular oriented* :py:class:`~digraphs.GridDigraph` constructor, are readily available (see :numref:`tutorialGrid`).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2

   >>> from digraphs import GridDigraph
   >>> grid = GridDigraph(n=5,m=5,hasMedianSplitOrientation=True)
   >>> grid.exportGraphViz('tutorialGrid')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutorialGrid.dot
    dot -Grankdir=BT -Tpng TutorialGrid.dot -o tutorialGrid.png

.. figure:: tutorialGrid.png
   :name: tutorialGrid	    
   :width: 200 px
   :align: center

   The 5x5 grid graph median split oriented

.. only:: html

   For more information about its resources, see the :ref:`technical documentation of the digraphs module <Modules-organisation-label>`. 

Back to :ref:`Content Table <Tutorial-label>`

----------------

.. _Digraph-Tools-label:

Working with the :py:mod:`digraphs` module
------------------------------------------

.. contents:: 
	:depth: 2
	:local:

**Abstract**: The tutorial introduces bipolar-valued digraphs, the fundamental root type of all the specialised digraphs implemented in the *Digraph3* modules. With the help of a randomly valued digraph, we illustrate some basic digraph manipulation methods, like drawing the digraph, dividing the digraph into its asymmetric and symmetric parts, separating the border from the inner part, computing associated dual, converse and codual digraphs, and operating symmetric and transitive closures

-----------------------

Random digraphs
```````````````

We are starting this tutorial with generating a uniformly random [-1.0; +1.0]-valued digraph of order 7, denoted *rdg* and modelling, for instance, a binary relation (*x S y*) defined on the set of nodes of *rdg*. For this purpose, the *Digraph3* collection contains a :py:mod:`randomDigraphs` module providing a specific :py:class:`~randomDigraphs.RandomValuationDigraph` constructor.

.. code-block:: pycon
   :linenos:
   :name: tutRandValDigraph
   :caption: Random bipolar-valued digraph instance
   :emphasize-lines: 2-3,13

   >>> from randomDigraphs import RandomValuationDigraph
   >>> rdg = RandomValuationDigraph(order=7)
   >>> rdg.save('tutRandValDigraph')
   >>> from digraphs import Digraph
   >>> rdg = Digraph('tutRandValDigraph')
   >>> rdg
    *------- Digraph instance description ------*
    Instance class      : Digraph
    Instance name       : tutRandValDigraph
    Digraph Order       : 7
    Digraph Size        : 22
    Valuation domain    : [-1.00;1.00]
    Determinateness (%) : 75.24
    Attributes          : ['name', 'actions', 'order',
                           'valuationdomain', 'relation',
                           'gamma', 'notGamma']
   
With the :py:func:`~digraphs.Digraph.save` method (see :numref:`tutRandValDigraph` Line 3) we may keep a backup version for future use of *rdg* which will be stored in a file called *tutRandValDigraph.py* in the current working directory. The generic :py:class:`~digraphs.Digraph` class constructor may restore the *rdg* object from the stored file (Line 4). We may easily inspect the content of *rdg* (Lines 5). The digraph size 22 indicates the number of positively valued arcs. The valuation domain is uniformly distributed in the interval :math:`[-1.0; 1.0]` and the mean absolute arc valuation is :math:`(0.7524 \times 2)\, -\, 1.0 \;=\; 0.5048` (Line 12) .

All :py:class:`~digraphs.Digraph` objects contain at least the list of attributes shown here: a **name** (string), a dictionary of **actions** (digraph nodes), an **order** (integer) attribute containing the number of actions, a **valuationdomain** dictionary, a double dictionary **relation** representing the adjency table of the digraph relation, a **gamma** and a **notGamma** dictionary containing the direct neighbourhood of each action.

As mentioned previously, the :py:class:`~digraphs.Digraph` class provides some generic *show...* methods for exploring a given *Digraph* object, like the :py:meth:`~digraphs.Digraph.showShort()`, :py:meth:`~digraphs.Digraph.showAll()`, :py:meth:`~digraphs.Digraph.showRelationTable()` and the :py:meth:`~digraphs.Digraph.showNeighborhoods()` methods.

.. code-block:: pycon
   :name: tutRandValDigraphShowAll
   :caption: Example of random valuation digraph
   :linenos:
   :emphasize-lines: 12-18

   >>> rdg.showAll()
    *----- show detail -------------*
     Digraph          : tutRandValDigraph
    *---- Actions ----*
     ['1', '2', '3', '4', '5', '6', '7']
    *---- Characteristic valuation domain ----*
     {'med': Decimal('0.0'), 'hasIntegerValuation': False, 
      'min': Decimal('-1.0'), 'max': Decimal('1.0')}
    * ---- Relation Table -----
    r(xSy) |  '1'    '2'   '3'  '4'   '5'    '6'  '7'	  
    -------|-------------------------------------------
    '1'    |  0.00 -0.48  0.70  0.86  0.30  0.38  0.44	 
    '2'    | -0.22  0.00 -0.38  0.50  0.80 -0.54  0.02	 
    '3'    | -0.42  0.08  0.00  0.70 -0.56  0.84 -1.00	 
    '4'    |  0.44 -0.40 -0.62  0.00  0.04  0.66  0.76	 
    '5'    |  0.32 -0.48 -0.46  0.64  0.00 -0.22 -0.52	 
    '6'    | -0.84  0.00 -0.40 -0.96 -0.18  0.00 -0.22	 
    '7'    |  0.88  0.72  0.82  0.52 -0.84  0.04  0.00
    *--- Connected Components ---*
     1: ['1', '2', '3', '4', '5', '6', '7']
    Neighborhoods:
     Gamma:
     '1': in => {'5', '7', '4'}, out => {'5', '7', '6', '3', '4'}
     '2': in => {'7', '3'}, out => {'5', '7', '4'}
     '3': in => {'7', '1'}, out => {'6', '2', '4'}
     '4': in => {'5', '7', '1', '2', '3'}, out => {'5', '7', '1', '6'}
     '5': in => {'1', '2', '4'}, out => {'1', '4'}
     '6': in => {'7', '1', '3', '4'}, out => set()
     '7': in => {'1', '2', '4'}, out => {'1', '2', '3', '4', '6'}
     Not Gamma:
     '1': in => {'6', '2', '3'}, out => {'2'}
     '2': in => {'5', '1', '4'}, out => {'1', '6', '3'}
     '3': in => {'5', '6', '2', '4'}, out => {'5', '7', '1'}
     '4': in => {'6'}, out => {'2', '3'}
     '5': in => {'7', '6', '3'}, out => {'7', '6', '2', '3'}
     '6': in => {'5', '2'}, out => {'5', '7', '1', '3', '4'}
     '7': in => {'5', '6', '3'}, out => {'5'}
    
.. warning::
    
    Mind that most Digraph class methods will ignore the **reflexive** links by considering that they are **indeterminate**, i.e. the characteristic value :math:`r(x\,S\,x)` for all action *x* is set to the *median*, i.e. *indeterminate* value 0.0 in this case (see :numref:`tutRandValDigraphShowAll` Lines 12-18 and [BIS-2004a]_).

Graphviz drawings
`````````````````

We may even get a better insight into the :py:class:`~digraphs.Digraph` object *rdg* by looking at a `graphviz <https://graphviz.org/>`_  drawing [1]_ .

.. code-block:: pycon
   :linenos:

   >>> rdg.exportGraphViz('tutRandValDigraph')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutRandValDigraph.dot
    dot -Grankdir=BT -Tpng tutRandValDigraph.dot -o tutRandValDigraph.png

.. figure:: tutRandValDigraph.png
   :name: tutorialValDigraph
   :width: 300 px
   :align: center

   The tutorial random valuation digraph

Double links are drawn in bold black with an arrowhead at each end, whereas single asymmetrical links are drawn in black with an arrowhead showing the direction of the link. Notice the indeterminate relational situation (:math:`r(6\,S\,2) = 0.00`) observed between nodes '6' and '2'. The corresponding link is marked in gray with an open arrowhead in the drawing (see :numref:`tutorialValDigraph`). 

Asymmetrical and symmetrical parts
``````````````````````````````````

We may now extract both the *symmetrical* as well as the *asymmetrical* part of digraph *dg* with the help of two corresponding constructors (see :numref:`asymSymParts`).

.. code-block:: pycon
   :linenos:

   >>> from digraphs import AsymmetricPartialDigraph,SymmetricPartialDigraph 
   >>> asymDg = AsymmetricPartialDigraph(rdg)
   >>> asymDg.exportGraphViz()
   >>> symDg = SymmetricPartialDigraph(rdg)
   >>> symDg.exportGraphViz()

.. figure:: asymSymParts.png
   :name: asymSymParts
   :width: 600 px
   :align: center

   Asymmetrical and symmetrical parts of the tutorial random valuation digraph
   
.. note::

    The constructor of the partial objects *asymDg* and *symDg* puts to the indeterminate characteristic value all *not-asymmetrical*, respectively *not-symmetrical* links between nodes (see :numref:`asymSymParts`). 

Here below, for illustration the source code of the *relation* constructor of the :py:class:`~digraphs.AsymmetricPartialDigraph` class.

.. code-block:: python
   :linenos:

    def _constructRelation(self):
	actions = self.actions
	Min = self.valuationdomain['min']
	Max = self.valuationdomain['max']
	Med = self.valuationdomain['med']
	relationIn = self.relation
	relationOut = {}
	for a in actions:
	    relationOut[a] = {}
	    for b in actions:
		if a != b:
		    if relationIn[a][b] >= Med and relationIn[b][a] <= Med:
			relationOut[a][b] = relationIn[a][b]
		    elif relationIn[a][b] <= Med and relationIn[b][a] >= Med:
			relationOut[a][b] = relationIn[a][b]
		    else:
			relationOut[a][b] = Med
		else:
		    relationOut[a][b] = Med
	return relationOut


Border and inner parts
``````````````````````

We may also extract the border -the part of a digraph induced by the union of its initial and terminal prekernels (see tutorial :ref:`Kernel-Tutorial-label`)-  as well as, the inner part -the *complement* of the border- with the help of two corresponding class constructors: :py:class:`~digraphs.GraphBorder` and :py:class:`~digraphs.GraphInner` (see :numref:`BorderInnerPart`).

Let us illustrate these parts on a linear ordering obtained from the tutorial random valuation digraph *rdg*  with the :ref:`NetFlows ranking rule <NetFlows-Ranking-label>` (see :numref:`BorderInnerPart` Line 2-3).  

.. code-block:: pycon
   :name: BorderInnerPart
   :caption: Border and inner part of a linear order
   :linenos:
   :emphasize-lines: 2-3

   >>> from digraphs import GraphBorder, GraphInner
   >>> from linearOrders import NetFlowsOrder
   >>> nf = NetFlowsOrder(rdg)
   >>> nf.netFlowsOrder
    ['6', '4', '5', '3', '2', '1', '7']
   >>> bnf = GraphBorder(nf)
   >>> bnf.exportGraphViz(worstChoice=['6'],bestChoice=['7'])
   >>> inf = GraphInner(nf)
   >>> inf.exportGraphViz(worstChoice=['6'],bestChoice=['7'])

.. figure:: graphBorderAndInner1.png
   :name: graphBorderAndInner1
   :width: 600 px
   :align: center

   *Border* and *inner* part of a linear order oriented by *terminal* and *initial* kernels

We may orient the graphviz drawings in :numref:`graphBorderAndInner1` with the terminal node 6 (*worstChoice* parameter) and initial node 7 (*bestChoice* parameter), see :numref:`BorderInnerPart` Lines 7 and 9).

.. note::

   The constructor of the partial digraphs *bnf* and *inf*  (see :numref:`BorderInnerPart` Lines 3 and 6) puts to the *indeterminate* characteristic value all links *not* in the *border*, respectively *not* in the *inner* part (see :numref:`graphBorderAndInner`).

Being much *denser* than a linear order, the actual inner part of our tutorial random valuation digraph *dg* is reduced to a single arc between nodes 3 and 4 (see :numref:`graphBorderAndInner`).

.. figure:: graphBorderAndInner.png
   :name: graphBorderAndInner
   :width: 600 px
   :align: center

   Border and inner part of the tutorial random valuation digraph *rdg*

Indeed, a *complete* digraph on the limit has no inner part --privacy!-- at all as all its arcs appear in the border. Notice that *empty* and *indeterminate* digraphs admit both, an empty border and an empty inner part. When in general a given digraph --like an oriented chordless cycle-- does not admit any initial or terminal prekernels, its border part will be empty and its inner part will contain all its arcs. The digraph's relation is *closed* on itself and shows indeed no laterality [65]_. 

.. _Epistemic-Fusion-label:

Fusion by epistemic disjunction
```````````````````````````````

We may recover object *rdg* from both partial objects *asymDg* and *symDg*, or as well from the border *bg* and the inner part *ig*, with a **bipolar fusion** constructor, also called **disjunction epistemic fusion**, available via the :py:class:`~digraphs.FusionDigraph` class (see :numref:`tutRandValDigraph` Lines 12- 21). 

.. code-block:: pycon
   :name: epistemicFusion
   :caption: Disjunctive epistemic fusion of two partial digraphs
   :linenos:
   :emphasize-lines: 2

   >>> from digraphs import FusionDigraph
   >>> fusDg = FusionDigraph(asymDg,symDg,operator='o-max')
   >>> fusDg.showRelationTable()
    * ---- Relation Table -----
    r(xSy) |  '1'    '2'   '3'  '4'   '5'    '6'  '7'	  
    -------|------------------------------------------
    '1'    |  0.00 -0.48  0.70  0.86  0.30  0.38  0.44	 
    '2'    | -0.22  0.00 -0.38  0.50  0.80 -0.54  0.02	 
    '3'    | -0.42  0.08  0.00  0.70 -0.56  0.84 -1.00	 
    '4'    |  0.44 -0.40 -0.62  0.00  0.04  0.66  0.76	 
    '5'    |  0.32 -0.48 -0.46  0.64  0.00 -0.22 -0.52	 
    '6'    | -0.84  0.00 -0.40 -0.96 -0.18  0.00 -0.22	 
    '7'    |  0.88  0.72  0.82  0.52 -0.84  0.04  0.00

The :ref:`epistemic fusion <Epistemic-Fusion-label>` operator **o-max** (see :numref:`epistemicFusion` Line 2) works as follows.

Let *r* and *r'* characterise two bipolar-valued epistemic situations.

   * o-max(*r*, *r'* ) = max(*r*, *r'* ) when both *r* and *r'* are more or less valid or indeterminate;
   * o-max(*r*, *r'* ) = min(*r*, *r'* ) when both *r* and *r'* are more or less invalid or indeterminate;
   * o-max(*r*, *r'* ) = *indeterminate* otherwise.

.. _Codual-Transform-label:    

Dual, converse and codual digraphs
``````````````````````````````````

We may as readily compute the **dual** (negated relation [14]_), the **converse** (transposed relation) and the **codual** (transposed and negated relation) of the digraph instance *rdg*. 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2,13,25

   >>> from digraphs import DualDigraph, ConverseDigraph, CoDualDigraph
   >>> ddg = DualDigraph(rdg)
   >>> ddg.showRelationTable()
    -r(xSy) |  '1'    '2'   '3'  '4'   '5'    '6'  '7'	  
    --------|------------------------------------------
    '1 '    |  0.00  0.48 -0.70 -0.86 -0.30 -0.38 -0.44	 
    '2'     |  0.22  0.00  0.38 -0.50  0.80  0.54 -0.02	 
    '3'     |  0.42  0.08  0.00 -0.70  0.56 -0.84  1.00	 
    '4'     | -0.44  0.40  0.62  0.00 -0.04 -0.66 -0.76	 
    '5'     | -0.32  0.48  0.46 -0.64  0.00  0.22  0.52	 
    '6'     |  0.84  0.00  0.40  0.96  0.18  0.00  0.22	 
    '7'     |  0.88 -0.72 -0.82 -0.52  0.84 -0.04  0.00
   >>> cdg = ConverseDigraph(rdg)
   >>> cdg.showRelationTable()
    * ---- Relation Table -----
     r(ySx) |  '1'    '2'   '3'   '4'   '5'   '6'   '7'	  
    --------|------------------------------------------
    '1'     |  0.00 -0.22 -0.42  0.44  0.32 -0.84  0.88	 
    '2'     | -0.48  0.00  0.08 -0.40 -0.48  0.00  0.72	 
    '3'     |  0.70 -0.38  0.00 -0.62 -0.46 -0.40  0.82	 
    '4'     |  0.86  0.50  0.70  0.00  0.64 -0.96  0.52	 
    '5'     |  0.30  0.80 -0.56  0.04  0.00 -0.18 -0.84	 
    '6'     |  0.38 -0.54  0.84  0.66 -0.22  0.00  0.04	 
    '7'     |  0.44  0.02 -1.00  0.76 -0.52 -0.22  0.00	 
   >>> cddg = CoDualDigraph(rdg)
   >>> cddg.showRelationTable()
    * ---- Relation Table -----
    -r(ySx) |  '1'    '2'   '3'   '4'   '5'   '6'   '7'	    
    --------|------------------------------------------
    '1'     |  0.00  0.22  0.42 -0.44 -0.32  0.84 -0.88	 
    '2'     |  0.48  0.00 -0.08  0.40  0.48  0.00 -0.72	 
    '3'     | -0.70  0.38  0.00  0.62  0.46  0.40 -0.82	 
    '4'     | -0.86 -0.50 -0.70  0.00 -0.64  0.96 -0.52	 
    '5'     | -0.30 -0.80  0.56 -0.04  0.00  0.18  0.84	 
    '6'     | -0.38  0.54 -0.84 -0.66  0.22  0.00 -0.04	 
    '7'     | -0.44 -0.02  1.00 -0.76  0.52  0.22  0.00	 

Computing the *dual*, respectively the *converse*, may also be done with prefixing the *__neg__* (-) or the *__invert__* (~) operator. The *codual* of a Digraph object may, hence, as well be computed with a **composition** (in either order) of both operations.

.. code-block:: pycon
   :name: infixOperators
   :caption: Computing the *dual*, the *converse* and the *codual* of a digraph
   :linenos:

   >>> ddg = -rdg   # dual of rdg
   >>> cdg = ~rdg   # converse of rdg
   >>> cddg = ~(-rdg) # = -(~rdg) codual of rdg
   >>> (-(~rdg)).showRelationTable()
    * ---- Relation Table -----
    -r(ySx) |  '1'    '2'   '3'   '4'   '5'   '6'   '7'	    
    --------|------------------------------------------
    '1'     |  0.00  0.22  0.42 -0.44 -0.32  0.84 -0.88	 
    '2'     |  0.48  0.00 -0.08  0.40  0.48  0.00 -0.72	 
    '3'     | -0.70  0.38  0.00  0.62  0.46  0.40 -0.82	 
    '4'     | -0.86 -0.50 -0.70  0.00 -0.64  0.96 -0.52	 
    '5'     | -0.30 -0.80  0.56 -0.04  0.00  0.18  0.84	 
    '6'     | -0.38  0.54 -0.84 -0.66  0.22  0.00 -0.04	 
    '7'     | -0.44 -0.02  1.00 -0.76  0.52  0.22  0.00	 

Symmetric and transitive closures
`````````````````````````````````

Symmetric and transitive closures, by default in-location constructors, are also available (see :numref:`strongComponents`). Note that it is a good idea, before going ahead with these in-site operations, who irreversibly modify the original *rdg* object, to previously make a backup version of *rdg*. The simplest storage method, always provided by the generic :py:func:`~digraphs.Digraph.save()`, writes out in a named file the python content of the Digraph object in string representation.

.. code-block:: pycon
   :linenos:
   :name: transitiveClosure
   :caption: Symmetric and transitive in-site closures

   >>> rdg.save('tutRandValDigraph')
   >>> rdg.closeSymmetric(InSite=True)
   >>> rdg.closeTransitive(InSite=True)
   >>> rdg.exportGraphViz('strongComponents')

.. figure:: strongComponents.png
   :name: strongComponents	    
   :width: 300 px
   :align: center

   Symmetric and transitive in-site closures

The :py:meth:`~digraphs.Digraph.closeSymmetric` method (see :numref:`transitiveClosure` Line 2), of complexity :math:`\mathcal{O}(n^2)` where *n* denotes the digraph's order, changes, on the one hand, all single pairwise links it may detect into double links by operating a disjunction of the pairwise relations. On the other hand, the :py:meth:`~digraphs.Digraph.closeTransitive` method (see :numref:`transitiveClosure` Line 3), implements the *Roy-Warshall* transitive closure algorithm of complexity :math:`\mathcal{O}(n^3)`. ([17]_)

.. note::

   The same :py:meth:`~digraphs.Digraph.closeTransitive` method with a *Reverse = True* flag may be readily used for eliminating all transitive arcs from a transitive digraph instance. We make usage of this feature when drawing *Hasse diagrams* of :py:class:`~transitiveDigraphs.TransitiveDigraph` objects.

Strong components
`````````````````

As the original digraph *rdg* was connected (see above the result of the :py:meth:`~digraphs.Digraph.showShort` command), both the symmetric and the transitive closures operated together, will necessarily produce a single strong component, i.e. a **complete** digraph. We may sometimes wish to collapse all strong components in a given digraph and construct the so *collapsed* digraph. Using the :py:class:`~digraphs.StrongComponentsCollapsedDigraph` constructor here will render a single hyper-node gathering all the original nodes (see Line 7 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 7

   >>> from digraphs import StrongComponentsCollapsedDigraph
   >>> sc = StrongComponentsCollapsedDigraph(dg)
   >>> sc.showAll()
    *----- show detail -----*
    Digraph          : tutRandValDigraph_Scc
    *---- Actions ----*
    ['_7_1_2_6_5_3_4_']
    * ---- Relation Table -----
      S     |  'Scc_1'	  
     -------|---------
    'Scc_1' |  0.00	 
    short 	 content
    Scc_1 	 _7_1_2_6_5_3_4_
    Neighborhoods:
      Gamma     :
    'frozenset({'7', '1', '2', '6', '5', '3', '4'})': in => set(), out => set()
      Not Gamma :
    'frozenset({'7', '1', '2', '6', '5', '3', '4'})': in => set(), out => set()

CSV storage
```````````

Sometimes it is required to exchange the graph valuation data in CSV format with a statistical package like `R <https://www.r-project.org/>`_. For this purpose it is possible to export the digraph data into a CSV file. The valuation domain is hereby normalized by default to the range [-1,1] and the diagonal put by default to the minimal value -1.

.. code-block:: pycon
   :linenos:

   >>> rdg = Digraph('tutRandValDigraph')
   >>> rdg.saveCSV('tutRandValDigraph')
    # content of file tutRandValDigraph.csv
    "d","1","2","3","4","5","6","7"
    "1",-1.0,0.48,-0.7,-0.86,-0.3,-0.38,-0.44
    "2",0.22,-1.0,0.38,-0.5,-0.8,0.54,-0.02
    "3",0.42,-0.08,-1.0,-0.7,0.56,-0.84,1.0
    "4",-0.44,0.4,0.62,-1.0,-0.04,-0.66,-0.76
    "5",-0.32,0.48,0.46,-0.64,-1.0,0.22,0.52
    "6",0.84,0.0,0.4,0.96,0.18,-1.0,0.22
    "7",-0.88,-0.72,-0.82,-0.52,0.84,-0.04,-1.0

It is possible to reload a Digraph instance from its previously saved CSV file content.

.. code-block:: pycon
   :linenos:

   >>> from digraphs import CSVDigraph   
   >>> rdgcsv = CSVDigraph('tutRandValDigraph')
   >>> rdgcsv.showRelationTable(ReflexiveTerms=False)
    * ---- Relation Table -----
    r(xSy) |   '1'   '2'   '3'   '4'   '5'   '6'   '7'	  
    -------|------------------------------------------------------------
    '1'    |   -   -0.48  0.70  0.86  0.30  0.38  0.44	 
    '2'    | -0.22   -   -0.38  0.50  0.80 -0.54  0.02	 
    '3'    | -0.42  0.08   -    0.70 -0.56  0.84 -1.00	 
    '4'    |  0.44 -0.40 -0.62   -    0.04  0.66  0.76	 
    '5'    |  0.32 -0.48 -0.46  0.64   -   -0.22 -0.52	 
    '6'    | -0.84  0.00 -0.40 -0.96 -0.18   -   -0.22	 
    '7'    |  0.88  0.72  0.82  0.52 -0.84  0.04   -

It is as well possible to show a colored version of the valued relation table in a system browser window tab (see :numref:`htmlTutorialDigraph`).

.. code-block:: pycon
   :linenos:

   >>> rdgcsv.showHTMLRelationTable(tableTitle="Tutorial random digraph")

.. figure:: htmlTutorialDigraph.png
   :name: htmlTutorialDigraph
   :width: 400 px
   :align: center

   The valued relation table shown in a browser window 

Positive arcs are shown in *green* and negative arcs in *red*. Indeterminate -zero-valued- links, like the reflexive diagonal ones or the link between node *6* and node *2*, are shown in *gray*.

Complete, empty and indeterminate digraphs
``````````````````````````````````````````

Let us finally mention some special universal classes of digraphs that are readily available in the :py:mod:`digraphs` module, like the :py:class:`~digraphs.CompleteDigraph`, the :py:class:`~digraphs.EmptyDigraph` and the :py:class:`~digraphs.IndeterminateDigraph` classes, which put all characteristic values respectively to the *maximum*, the *minimum* or the median *indeterminate* characteristic value.

.. code-block:: pycon
   :linenos:
   :name: completeEmpty
   :caption: Complete, empty and indeterminate digraphs
   :emphasize-lines: 20-25,43-48

   >>> from digraphs import CompleteDigraph,EmptyDigraph,IndeterminateDigraph  
   >>> e = EmptyDigraph(order=5)
   >>> e.showRelationTable()
    * ---- Relation Table -----
      S   |    '1'    '2'    '3'    '4'	   '5'	  
    ---- -|-----------------------------------
    '1'   |  -1.00  -1.00  -1.00  -1.00	 -1.00	 
    '2'   |  -1.00  -1.00  -1.00  -1.00	 -1.00	 
    '3'   |  -1.00  -1.00  -1.00  -1.00	 -1.00	 
    '4'   |  -1.00  -1.00  -1.00  -1.00	 -1.00	 
    '5'   |  -1.00  -1.00  -1.00  -1.00	 -1.00
    >>> e.showNeighborhoods() 
    Neighborhoods:
      Gamma     :
    '1': in => set(), out => set()
    '2': in => set(), out => set()
    '5': in => set(), out => set()
    '3': in => set(), out => set()
    '4': in => set(), out => set()
      Not Gamma :
    '1': in => {'2', '4', '5', '3'}, out => {'2', '4', '5', '3'}
    '2': in => {'1', '4', '5', '3'}, out => {'1', '4', '5', '3'}
    '5': in => {'1', '2', '4', '3'}, out => {'1', '2', '4', '3'}
    '3': in => {'1', '2', '4', '5'}, out => {'1', '2', '4', '5'}
    '4': in => {'1', '2', '5', '3'}, out => {'1', '2', '5', '3'}
   >>> i = IndeterminateDigraph()
    * ---- Relation Table -----
      S   |   '1'   '2'	  '3'	'4'   '5'	  
    ------|------------------------------
    '1'   |  0.00  0.00	 0.00  0.00  0.00	 
    '2'   |  0.00  0.00	 0.00  0.00  0.00	 
    '3'   |  0.00  0.00	 0.00  0.00  0.00	 
    '4'   |  0.00  0.00	 0.00  0.00  0.00	 
    '5'   |  0.00  0.00	 0.00  0.00  0.00	 
   >>> i.showNeighborhoods()
    Neighborhoods:
      Gamma     :
    '1': in => set(), out => set()
    '2': in => set(), out => set()
    '5': in => set(), out => set()
    '3': in => set(), out => set()
    '4': in => set(), out => set()
      Not Gamma :
    '1': in => set(), out => set()
    '2': in => set(), out => set()
    '5': in => set(), out => set()
    '3': in => set(), out => set()
    '4': in => set(), out => set()

.. note::

   Mind the subtle difference between the neighborhoods of an **empty** and the neighborhoods of an **indeterminate** digraph instance. In the first kind, the neighborhoods are known to be completely *empty*  (see :numref:`completeEmpty` Lines 20-25) whereas, in the latter, *nothing is known* about the actual neighborhoods of the nodes  (see :numref:`completeEmpty` Lines 43-48). These two cases illustrate why in the case of **bipolar-valued** digraphs, we may need both a *gamma* **and** a *notGamma* attribute.

Historical notes
````````````````

It was *Denis Bouyssou* who first suggested us end of the nineties, when we started to work in Prolog on the computation of fuzzy digraph kernels with finite domain constraint solvers, that the 50% criteria significance majority is a very special value that has to be carefully taken into account. The converging solution vectors of the fixpoint kernel equations furthermore confirmed this special status of the 50% majority (see :ref:`Computing bipolar-valued kernel membership characteristic vectors <Bipolar-Valued-Kernels-Tutorial-label>`). These early insights led to the seminal articles on bipolar-valued epistemic logic where we introduced split truth/falseness semantics for a multi-valued logical processing of fuzzy preference modelling ([BIS-2000]_ and [BIS-2004a]_). The characteristic valuation domain remained however the classical fuzzy [0.0;1.0] valuation domain.

It is only in 2004, when we succeeded in assessing the stability of the outranking digraph when solely ordinal criteria significance weights are given, that it became clear and evident for us that the characteristic valuation domain had to be shifted to a [-1.0;+1.0]-valued domain (see :ref:`On stable outrankings with ordinal criteria significance weights <Stable-Outranking-Tutorial-label>` and [BIS-2004b]_). In this bipolar valuation, the 50% majority threshold corresponds now to the median 0.0 value, characterising with the correct zero value an epistemic indeterminateness -no knowledge- situation. Furthermore, identifying truth and falseness directly by the sign of the characteristic value revealed itself to be very efficient not only from a computational point of view, but also from scientific and semiotic perspectives. A positive (resp. negative) characteristic value now attests a logically valid (resp. invalid) statement and a negative affirmation now means a positive refutation and vice versa. Furthermore, the median zero value gives way to efficiently handling partial objects -like the border or the assymetric part of a digraph- and, even more important from a practical decision making point of view, any missing data.

The bipolar [-1.0;+1.0]-valued characteristic domain opened so the way to important new operations and concepts, like the disjunctive epistemic fusion operation seen before which confers the outranking digraph a logically sound and epistemically correct definition ([BIS-2013]_). *Kendall*'s ordinal correlation index could be extended to a bipolar-valued relational equivalence index between digraphs (see :ref:`Ordinal correlation equals bipolar-valued relational equivalence <OrdinalCorrelation-Tutorial-label>` and [BIS-2012]_). Making usage of the bipolar-valued *Gaussian* error function (*erf*) naturally led to defining a bipolar-valued likelihood function, where a positive, resp. negative, value gives the likelihood of an affirmation, resp. a refutation.      


Back to :ref:`Content Table <Tutorial-label>`

---------------

.. _OutrankingDigraphs-Tutorial-label:

Working with the :py:mod:`outrankingDigraphs` module
----------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

**Abstract**: In this chapter, we introduce the main formal object of the Digraph3 resources, namely the bipolar-valued outranking digraph. With a randomly generated multiple-criteria performance tableau, we construct the corresponding bipolar-valued outranking relation from pairwise comparisons. The resulting bipolar-valued outranking characteristics may be recoded. Finally, the codual outranking digraph gives us the associated strict outranking relation.

.. only:: html

   .. seealso:: The technical documentation of the :ref:`outrankingDigraphs module <outrankingDigraphs-label>`.

-------------------------

Outranking digraph model
````````````````````````
.. epigraph::
   "*The rule for the combination of independent concurrent arguments takes a very simple form when expressed in terms of the intensity of belief ... It is this: Take the sum of all the feelings of belief which would be produced separately by all the arguments pro, subtract from that the similar sum for arguments con, and the remainder is the feeling of belief which ought to have the whole. This is a proceeding which men often resort to, under the name of balancing reasons.*" -- C.S. Peirce, The probability of induction (1878)

In this *Digraph3* module, the :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` class from the :py:mod:`outrankingDigraphs` module provides our standard **outranking digraph** constructor. Such an instance represents a **hybrid** object of both, the :py:class:`~perfTabs.PerformanceTableau` type and the :py:class:`~outrankingDigraphs.OutrankingDigraph` type. A given object consists hence in:

    1. an ordered dictionary of decision **actions** describing the potential decision actions or alternatives with 'name' and 'comment' attributes,
    2. a possibly empty ordered dictionary of decision **objectives** with 'name' and 'comment attributes, describing the multiple preference dimensions involved in the decision problem, 
    3. a dictionary of performance **criteria** describing *preferentially independent* and *non-redundant* decimal-valued functions used for measuring the performance of each potential decision action with respect to a decision objective,
    4. a double dictionary **evaluation** gathering performance grades for each decision action or alternative on each criterion function. 
    5. the digraph **valuationdomain**, a dictionary with three entries: the *minimum* (-1.0, certainly outranked), the *median* (0.0, indeterminate) and the *maximum* characteristic value (+1.0, certainly outranking),
    6. the outranking **relation** : a double dictionary defined on the Cartesian product of the set of decision alternatives capturing the credibility of the pairwise *outranking situation* computed on the basis of the performance differences observed between couples of decision alternatives on the given family of criteria functions.   

Let us construct, for instance, a random bipolar-valued outranking digraph with seven decision actions denotes *a1*, *a2*, ..., *a7*. We need therefore to first generate a corresponding random performance tableaux (see below).

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import *
   >>> pt = RandomPerformanceTableau(numberOfActions=7,
   ...                               seed=100)
   
   >>> pt
   *------- PerformanceTableau instance description ------*
    Instance class     : RandomPerformanceTableau
    Seed               : 100
    Instance name      : randomperftab
    # Actions          : 7
    # Criteria         : 7
    NaN proportion (%) : 6.1
    Attributes         : ['randomSeed', 'name', 'BigData', 'sumWeights',
                          'digits', 'commonScale', 'commonMode', 'NA',
	                  'missingDataProbability', 'actions', 'criteria',
			  'evaluation', 'weightPreorder']
   >>> pt.showActions()
       *----- show digraphs actions --------------*
       key:  a1
       name:       action #1
       comment:    RandomPerformanceTableau() generated.
       key:  a2
       name:       action #2
       comment:    RandomPerformanceTableau() generated.
       ...
       ...
       key:  a7
       name:       action #7
       comment:    RandomPerformanceTableau() generated.

In this example we consider for instance a family of seven **equisignificant cardinal criteria functions** *g1*, *g2*, ..., *g7*, measuring the performance of each alternative on a rational scale from 0.0 (worst) to 100.00 (best). In order to capture the grading procedure's potential uncertainty and imprecision, each criterion function *g1* to *g7* admits three performance **discrimination thresholds** of 2.50, 5.00 and 80.00 pts for warranting respectively any indifference, preference or considerable performance difference situation.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6-8

   >>> pt.showCriteria()
    *----  criteria -----*
    g1 'RandomPerformanceTableau() instance'
      Scale = [0.0, 100.0]
      Weight = 1.0
      Threshold ind : 2.50 + 0.00x ; percentile: 4.76
      Threshold pref : 5.00 + 0.00x ; percentile: 9.52
      Threshold veto : 80.00 + 0.00x ; percentile: 95.24
    g2 'RandomPerformanceTableau() instance'
      Scale = [0.0, 100.0]
      Weight = 1.0
      Threshold ind : 2.50 + 0.00x ; percentile: 6.67
      Threshold pref : 5.00 + 0.00x ; percentile: 6.67
      Threshold veto : 80.00 + 0.00x ; percentile: 100.00
    ...
    ...
    g7 'RandomPerformanceTableau() instance'
      Scale = [0.0, 100.0]
      Weight = 1.0
      Threshold ind : 2.50 + 0.00x ; percentile: 0.00
      Threshold pref : 5.00 + 0.00x ; percentile: 4.76
      Threshold veto : 80.00 + 0.00x ; percentile: 100.00

On criteria function *g1* (see Lines 6-8 above) we observe for instance 4.76% of **indifference** situations, 100.00 - 9.52 = 90.48% of **preference** situations and 100.00 - 95.24 = 4.76% of **considerable** performance difference situations. The individual performance evaluation of all decision alternative on each criterion are gathered in a **performance tableau**.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6

   >>> pt.showPerformanceTableau(Transposed=True,ndigits=1)
    *----  performance tableau -----*
     criteria |  weights | 'a1'  'a2'  'a3'  'a4'  'a5'  'a6'  'a7'   
     ---------|----------|-----------------------------------------
      'g1'    |    1     | 15.2  44.5  57.9  58.0  24.2  29.1  96.6  
      'g2'    |    1     | 82.3  43.9   NA   35.8  29.1  34.8  62.2  
      'g3'    |    1     | 44.2  19.1  27.7  41.5  22.4  21.5  56.9  
      'g4'    |    1     | 46.4  16.2  21.5  51.2  77.0  39.4  32.1  
      'g5'    |    1     | 47.7  14.8  79.7  67.5   NA   90.7  80.2  
      'g6'    |    1     | 69.6  45.5  22.0  33.8  31.8   NA   48.8  
      'g7'    |    1     | 82.9  41.7  12.8  21.9  75.7  15.4   6.0  

It is noteworthy to mention the three **missing data** (*NA*) cases: action *a3* is missing, for instance, a grade on criterion *g2* (see Line 6 above).
    
The bipolar-valued outranking digraph
`````````````````````````````````````

Given the previous random performance tableau *pt*, the :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` constructor computes the corresponding **bipolar-valued outranking digraph**. 

.. code-block:: pycon
   :caption: Example of random bipolar-valued outranking digraph
   :name: tutOutrankingDigraph
   :linenos:
   :emphasize-lines: 8-9

   >>> odg = BipolarOutrankingDigraph(pt)
   >>> odg
    *------- Object instance description ------*
     Instance class       : BipolarOutrankingDigraph
     Instance name        : rel_randomperftab
     # Actions            : 7
     # Criteria           : 7
     Size                 : 20
     Determinateness (%)  : 63.27
     Valuation domain     : [-1.00;1.00]
     Attributes           : [
        'name', 'actions', 
	'criteria', 'evaluation', 'NA',
	'valuationdomain', 'relation', 
	'order', 'gamma', 'notGamma', ...
	]

The resulting digraph contains 20 positive (valid) outranking relations. And, the mean majority criteria significance support of all the pairwise outranking situations is 63.27% (see :numref:`tutOutrankingDigraph` Lines 8-9). We may inspect the complete [-1.0,+1.0]-valued adjacency table as follows.
 
.. code-block:: pycon
   :linenos:

   >>> odg.showRelationTable()
    * ---- Relation Table -----
     r(x,y)|  'a1'   'a2'   'a3'   'a4'   'a5'   'a6'   'a7'   
     ------|-------------------------------------------------
      'a1' | +1.00  +0.71  +0.29  +0.29  +0.29  +0.29  +0.00  
      'a2' | -0.71  +1.00  -0.29  -0.14  +0.14  +0.29  -0.57  
      'a3' | -0.29  +0.29  +1.00  -0.29  -0.14  +0.00  -0.29  
      'a4' | +0.00  +0.14  +0.57  +1.00  +0.29  +0.57  -0.43  
      'a5' | -0.29  +0.00  +0.14  +0.00  +1.00  +0.29  -0.29  
      'a6' | -0.29  +0.00  +0.14  -0.29  +0.14  +1.00  +0.00  
      'a7' | +0.00  +0.71  +0.57  +0.43  +0.29  +0.00  +1.00  
       Valuation domain: [-1.0; 1.0]

Considering the given performance tableau *pt*, the :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` class constructor computes the characteristic value :math:`r(x \, \succsim \, y)` of a **pairwise outranking** relation ":math:`x\, \succsim \,y`" (see [BIS-2013]_, [ADT-L7]_) in a default *normalised* **valuation domain** [-1.0,+1.0] with the *median value* 0.0 acting as **indeterminate** characteristic value. The semantics of :math:`r(x\, \succsim \, y)` are the following.

    1. When :math:`r(x \, \succsim \, y) > 0.0`, it is more *True* than *False* that *x* **outranks** *y*, i.e. alternative *x* is *at least as well performing* than alternative *y* on a weighted majority of criteria significance **and** there is *no* considerable *negative performance difference* observed in disfavour of *x*,
    2. When :math:`r(x \, \succsim \,y) < 0.0`, it is more *False* than *True* that *x* **outranks** *y*, i.e. alternative *x* is **not** *at least as well performing* on a weighted majority of criteria significance than alternative *y* **and** there is *no* considerable *positive performance difference* observed in favour of *x*,
    3. When :math:`r(x \, \succsim \,y) = 0.0`, it is **indeterminate** whether *x* outranks *y* or not.

Pairwise comparisons
````````````````````

From above given semantics, we may consider (see Line 5 above) that *a1* outranks *a2* :math:`\big( r( a_{1} \, \succsim \, a_{2}) > 0.0 \big)`, but not *a7* :math:`\big(r(a_{1} \, \succsim \, a_{7}) = 0.0 \big)`. In order to comprehend the bipolar characteristic values shown in the relation table above, we may furthermore inspect the details of the pairwise multiple criteria comparison between alternatives *a1* and *a2*.

.. code-block:: pycon
   :linenos:

   >>> odg.showPairwiseComparison('a1','a2')
    *------------  pairwise comparison ----*
     Comparing actions : (a1, a2)
     crit. wght.  g(x)  g(y)    diff  	| ind   pref    r() 
     -------------------------------  	 --------------------
      g1   1.00  15.17  44.51  -29.34 	| 2.50  5.00   -1.00 
      g2   1.00  82.29  43.90  +38.39 	| 2.50  5.00   +1.00 
      g3   1.00  44.23  19.10  +25.13 	| 2.50  5.00   +1.00 
      g4   1.00  46.37  16.22  +30.15 	| 2.50  5.00   +1.00 
      g5   1.00  47.67  14.81  +32.86 	| 2.50  5.00   +1.00 
      g6   1.00  69.62  45.49  +24.13 	| 2.50  5.00   +1.00 
      g7   1.00  82.88  41.66  +41.22 	| 2.50  5.00   +1.00 
     ----------------------------------------
     Valuation in range: -7.00 to +7.00; r(x,y): +5/7 = +0.71

The outranking characteristic value :math:`r(a_1 \succsim a_2)` represents the **majority margin** resulting from the difference between the weights of the criteria in favor and the weights of the criteria in disfavor of the statement that alternative *a1* is *at least as well performing as* alternative *a2*. No considerable performance difference being observed above, no outranking polarisation is triggered in this pairwise comparison. Such a situation is, however, observed for instance when we pairwise compare the performances of alternatives *a1* and *a7*.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6

   >>> odg.showPairwiseComparison('a1','a7')
    *------------  pairwise comparison ----*
     Comparing actions : (a1, a7)
     crit. wght.  g(x)  g(y)    diff  | ind   pref    r()  |  v     veto
      -------------------------------   ------------------   -----------
      g1   1.00  15.17  96.58  -81.41 | 2.50  5.00   -1.00 | 80.00 -1.00
      g2   1.00  82.29  62.22  +20.07 | 2.50  5.00   +1.00 | 
      g3   1.00  44.23  56.90  -12.67 | 2.50  5.00   -1.00 | 
      g4   1.00  46.37  32.06  +14.31 | 2.50  5.00   +1.00 | 
      g5   1.00  47.67  80.16  -32.49 | 2.50  5.00   -1.00 | 
      g6   1.00  69.62  48.80  +20.82 | 2.50  5.00   +1.00 | 
      g7   1.00  82.88   6.05  +76.83 | 2.50  5.00   +1.00 | 
             ----------------------------------------
     Valuation in range: -7.00 to +7.00; r(x,y)= +1/7 => 0.0

This time, we observe a 57.1% majority of criteria significance [(1/7 + 1)/2 = 0.571] warranting an *as well as performing* situation. Yet, we also observe a considerable negative performance difference on criterion *g1* (see first row in the relation table above). Both contradictory facts trigger eventually an **indeterminate** outranking situation [BIS-2013]_. 

Recoding the digraph valuation
``````````````````````````````

All outranking digraphs, being of root type :py:class:`~digraphs.Digraph`, inherit the methods available under this latter class. The characteristic valuation domain of a digraph may, for instance,  be recoded with the :py:func:`~digraphs.Digraph.recodeValutaion()` method below to the *integer* range [-7,+7], i.e. plus or minus the global significance of the family of criteria considered in this example instance.

.. code-block:: pycon
   :linenos:

   >>> odg.recodeValuation(-7,+7)
   >>> odg.valuationdomain['hasIntegerValuation'] = True
   >>> Digraph.showRelationTable(odg)
    * ---- Relation Table -----
     r(x,y)  |  'a1'  'a2'  'a3'  'a4'  'a5'  'a6'  'a7'	  
    ---------|------------------------------------------
      'a1'   |    0    +5    +2    +2	 +2    +2     0	 
      'a2'   |   -5     0    -1	   -1    +1    +2    -4	 
      'a3'   |   -1    +2     0	   -1    -1     0    -1	 
      'a4'   |    0    +1    +4	    0    +2    +4    -3	 
      'a5'   |   -1     0    +1	    0     0    +2    -1	 
      'a6'   |   -1     0    +1	   -1    +1     0     0	 
      'a7'   |    0    +5    +4	   +3    +2     0     0	 
    Valuation domain: [-7;+7]

.. warning::

 Notice that the reflexive self comparison characteristic :math:`r(x \, \succsim \, x)` is set above by default to the median indeterminate valuation value 0; the reflexive terms of binary relation being generally ignored in most of the *Digraph3* resources. 

.. _CoDual-Digraph-label:
 
The strict outranking digraph
`````````````````````````````

Bipolar-valued outranking digraphs are **strongly complete**, i.e. *complete* from a *relational* as well as from an *epistemic* perspective:

    :math:`r(x \succsim y) + r(y \succsim x) \geq 0.0`.

They furthermore verify the **coduality** principle: the **converse** (the *inverse* ~) of the **dual** [14]_ (the *negation* - ) correspond to their asymmetrical **strict outranking** part:

    :math:`\sim\big(-r(y \succsim x)\big) \;=\; \sim\big(r(y \not \succsim x)\big) \;=\; r(x \succnsim y)`.

From both properties follows straightaway that codual, i.e. *strict*, outranking digraphs are **strongly asymmetrical**:

    :math:`r(x \succnsim y) + r(y \succnsim x) \leq 0.0` 

See the advanced topic on :ref:`characterizing bipolar-valued outranking digraphs <Sufficiency-Tutorial-label>`, [BIS-2013]_, [ADT-L7]_ .

We may visualize the **codual** outranking digraph *cdodg* with a graphviz drawing [1]_.

.. code-block:: pycon
   :linenos:

   >>> cdodg = ~(-odg) # == -(~odg) codual transform
   >>> cdodg.exportGraphViz('codualOdg')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to codualOdg.dot
    dot -Grankdir=BT -Tpng codualOdg.dot -o codualOdg.png

.. figure:: codualOdg.png
   :width: 300 px
   :align: center

   The strict (codual) outranking digraph

It becomes readily clear now from the picture above that both alternatives *a1*  and *a7* are *not strictly outranked* by any other alternatives. Hence, *a7*  and *a1* appear as :ref:`weak Condorcet winners <LinearVoting-Tutorial-label>` and may be recommended as potential *first choice alternatives* in a selection decision problem. Similarly, alternatives *a2* and *a6* are not strictly outranking any other alternative and may give suitable last choice recommendations (see below).

.. code-block:: pycon
   :linenos:

   >>> cdodg.showChoiceRecommendation('CondorcetWinners',version='weak',
   ...                                cwFusionTpye='average')
    First choice (average weak Condorcet winners)
     'a7': +0.33 (66.66%)
     'a1': +0.31 (65.47%)
    Last choice (average weak Condorcet losers)
     'a2': +0.31 (65.47%)
     'a6': +0.24 (61.91%)
    Criteria significance majority in brakets
    Execution time: 0.011 sec.

Many more tools for analysing bipolar-valued outranking digraphs are available in the *Digraph3* resources (see the technical documentation of the :ref:`outrankingDigraphs module <outrankingDiGraphs-label>` and the :ref:`perfTabs module <perfTabs-label>`).

Historical Notes
````````````````
The seminal work on outranking digraphs goes back to the seventies and eighties when *Bernard Roy* joined the just starting *University Paris-Dauphine* and founded there the *Laboratoire d’Analyse et de Modélisation de Systèmes pour l’Aide à la Décision* (LAMSADE). The LAMSADE became the major site in the development of the outranking approach to multiple-criteria decision aiding ([ROY-1991]_).

The ongoing success of the original *outranking* concept stems indeed from the fact that it is rooted in a sound pragmatism. The multiple-criteria performance tableau object, necessarily associated with a given outranking digraph, is indeed convincingly objective and meaningful ([ROY-1993]_). And, ideas from social choice theory gave initially the insight that a pairwise voting mechanism à la *Condorcet* could provide an order-statistical tool for aggregating a set of preference points of view into what *Marc Barbut* called the *central Condorcet* point of view ([CON-1785]_ and [BAR-1980]_); in fact the median of the multiple preference points of view, at minimal absolute *Kendall*'s ordinal correlation distance from all individual points of view (see :ref:`Ordinal correlation equals bipolar-valued relational equivalence <OrdinalCorrelation-Tutorial-label>`).

Considering thus each performance criterion as a subset of unanimous voters and balancing the votes in favour against considerable counter-performances in disfavour gave eventually rise to the concept of *outranking situation*, a distinctive feature of *Roy's* Multiple-Criteria Decision Support approach ([ROY-1991]_).  A modern definition would be: an alternative *x* is said to *outrank* alternative *y* when – a *significant majority* of criteria confirm that alternative *x* has to be considered as *at least as well evaluated as* an alternative *y* (the *concordance* argument); and – no discordant criterion opens to significant doubt the validity of the previous confirmation by revealing a considerable counter-performance of alternative *x* compared to *y* (the *discordance* argument).

If the concordance argument was always well received, the discordance argument however, very confused in the beginning ([ROY-1966]_, [BIS-2009]_), could only be handled in an epistemically correct and logically sound way by using a bipolar-valued epistemic logic ([BIS-2013]_). The outranking situation had consequently to receive an explicit *negative* definition: An alternative *x* is said to *do not outrank* an alternative *y* when – a *significant majority* of criteria confirm that alternative *x* has to be considered as *not at least as well evaluated as* alternative *y*; and – no discordant criterion opens to significant doubt the validity of the previous confirmation by revealing a considerable *better* performance of alternative *x* compared to *y*.

Furthermore, the initial simple conjunctive aggregation of the concordance and discordance arguments had to be replaced by a disjunctive epistemic fusion operation, aggregating in a logically sound and epistemically correct way the concordance and the discordance argument. This way, bipolar-valued outranking  digraphs gained two very useful properties from a measure theoretical perspective. They are *strongly complete*; incomparability situations are no longer attested by the absence of positive outranking relations, but instead by epistemic indeterminateness. And, they verify the *coduality principle*: the negation of the epistemic '*at least as well evaluated as*' situation corresponds formally to the strict converse epistemic '*less well evaluated than*' situation.

Back to :ref:`Content Table <Tutorial-label>`

-------------------

.. _Evaluation-Decision-Methods-label:

Evaluation and decision methods and tools
=========================================

This is the methodological part of the tutorials.

.. contents:: 
	:depth: 1
	:local:

----------------

.. _Rubis-Tutorial-label:

Computing a best choice recommendation
---------------------------------------

.. epigraph::
   "*... L’objectif des recherches était de mettre au point une méthode de résolution ... qui soit facile à utiliser, qui nécessite des hypotèses simples, aussi peu nombreuses et peu contestables que possible et qui puisse répondre aux besoins...*" [63]_ -- B. Roy et al. (1966)
   
This tutorial presents the *RUBIS* best choice recommender system [BIS-2008]_. Our approach is illustrated with a best office location selection problem. We show how to explore the given performance tableau and compute the corresponding bipolar-valued outranking digraph. After introducing the pragmatic principles that gouvern the *RUBIS* recommeder algorithm, we present some tools for computing a first choice recommendation.

.. contents:: 
	:depth: 1
	:local:


.. seealso:: Lecture 7 notes from the MICS Algorithmic Decision Theory course: [ADT-L7]_.

What office location to choose ?
````````````````````````````````

A SME, specialized in printing and copy services, has to move into new offices, and its CEO has gathered seven **potential office locations** (see :numref:`newOffSites`).

.. table:: The potential new office locations
   :name: newOffSites
	  
   ==== ====== ====================== ==================================================
    ID   Name    Address               Comment
   ==== ====== ====================== ==================================================
    A    Ave    Avenue de la liberté   High standing city center
    B    Bon    Bonnevoie              Industrial environment
    C    Ces    Cessange               Residential suburb location
    D    Dom    Dommeldange            Industrial suburb environment
    E    Bel    Esch-Belval            New and ambitious urbanization far from the city
    F    Fen    Fentange               Out in the countryside
    G    Gar    Avenue de la Gare      Main city shopping street
   ==== ====== ====================== ==================================================

Three **decision objectives** are guiding the CEO's choice:

      1. *minimize* the yearly costs induced by the moving,
      2. *maximize* the future turnover of the SME,
      3. *maximize* the new working conditions.

The decision consequences to take into account for evaluating the potential new office locations with respect to each one of the three objectives are modelled by the following **coherent family of criteria**. In order to model such a coherent performance tableau, each performance criterion must be *independent* of all the others and concern only a single specific decision objective.

.. table:: The coherent family of performance criteria
   :name: offCrit
	 
   ==================== ==== ============ =========================================
    Objective            ID   Name         Comment
   ==================== ==== ============ =========================================
    Yearly costs         C    Costs        Annual rent, charges, and cleaning
    \                    \    \            \
    Future turnover      St   Standing     Image and presentation
    Future turnover      V    Visibility   Circulation of potential customers 
    Future turnover      Pr   Proximity    Distance from town center
    \                    \    \            \
    Working conditions   W    Space        Working space
    Working conditions   Cf   Comfort      Quality of office equipment
    Working conditions   P    Parking      Available parking facilities
   ==================== ==== ============ =========================================

The evaluation of the seven potential locations on each criterion are gathered in the following **performance tableau**.

.. table:: Performance evaluations of the potential office locations
   :name: offPerfTab

   ============= ======== ======== ======== ======== ======== ======== ======== ======== 
    Criterion     weight   A        B        C        D        E         F         G
   ============= ======== ======== ======== ======== ======== ======== ======== ========
    Costs         45.0     35.0K€   17.8K€   6.7K€    14.1K€   34.8K€   18.6K€   12.0K€
    \              \       \        \        \        \        \        \        \
    Proximity     32.0     100      20       80       70       40       0        60
    Visibility    26.0     60       80       70       50       60       0        100 
    Standing      23.0     100      10       0        30       90       70       20
    \              \       \        \        \        \        \        \        \
    Work. space   10.0     75       30       0        55       100      0        50
    Work. comf.    6.0     0        100      10       30       60       80       50
    Parking        3.0     90       30       100      90       70       0        80
   ============= ======== ======== ======== ======== ======== ======== ======== ========

Except the *Costs* criterion, all other criteria admit for grading a qualitative satisfaction scale from 0% (worst) to 100% (best). We may thus notice in :numref:`offPerfTab` that location *A* (*Ave*) is the most expensive, but also 100% satisfying the *Proximity* as well as the  *Standing* criterion. Whereas the locations *C* (*Ces*) is the cheapest one; providing however no satisfaction at all on both the *Standing* and the *Working Space* criteria.

In :numref:`offPerfTab` we may also see that the *Costs* criterion admits the highest significance (45.0), followed by the *Future turnover* criteria (32.0 + 26.0 + 23.0 = 81.0), The *Working conditions* criteria are the less significant (10.0 + 6.0, + 3.0 = 19.0). It follows that the CEO considers *maximizing the future turnover* the most important objective (81.0), followed by the *minizing yearly Costs* objective (45.0), and less important, the *maximizing working conditions* objective (19.0). 

Concerning yearly costs, we suppose that the CEO is indifferent up to a performance difference of 1000€, and actually prefers a location if there is at least a positive difference of 2500€. The grades observed on the six qualitative criteria (measured in percentages of satisfaction) are very subjective and rather imprecise. The CEO is hence indifferent up to a satisfaction difference of 10%, and claims a significant preference when the satisfaction difference is at least of 20%.  Furthermore, a satisfaction difference of 80% represents for the CEO a *considerably large* performance difference, triggering an outranking *polarisation* the case given (see [BIS-2013]_). 

The performance tableau
```````````````````````

A Python encoded  performance tableau is available for downloading here `officeChoice.py`_.

   .. _officeChoice.py: _static/officeChoice.py

We may inspect the performance tableau data with the computing resources provided by the :ref:`perfTabs module <perfTabs-label>`.

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import *
   >>> t = PerformanceTableau('officeChoice')
   >>> t
    *------- PerformanceTableau instance description ------*
     Instance class     : PerformanceTableau
     Instance name      : officeChoice
     Actions            : 7
     Objectives         : 3
     Criteria           : 7
     NaN proportion (%) : 0.0
     Attributes         : ['name', 'actions', 'objectives',
                           'criteria', 'weightPreorder',
			   'NA', 'evaluation']
   >>> t.showPerformanceTableau()
    *----  performance tableau -----*
      Criteria |  'C'        'Cf'    'P'   'Pr'     'St'     'V'     'W'   
      Weights  |  45.00      6.00    3.00  32.00    23.00   26.00   10.00    
      ---------|---------------------------------------------------------
       'Ave'   | -35000.00   0.00   90.00  100.00  100.00   60.00   75.00  
       'Bon'   | -17800.00 100.00   30.00   20.00   10.00   80.00   30.00  
       'Ces'   |  -6700.00  10.00  100.00   80.00    0.00   70.00    0.00  
       'Dom'   | -14100.00  30.00   90.00   70.00   30.00   50.00   55.00  
       'Bel'   | -34800.00  60.00   70.00   40.00   90.00   60.00  100.00  
       'Fen'   | -18600.00  80.00    0.00    0.00   70.00    0.00    0.00  
       'Gar'   | -12000.00  50.00   80.00   60.00   20.00  100.00   50.00  

We thus recover all the input data. To measure the actual preference discrimination we observe on each criterion, we may use the :py:func:`~perfTabs.PerformanceTableau.showCriteria` method.

.. code-block:: pycon
   :linenos:

   >>> t.showCriteria(IntegerWeights=True)
    *----  criteria -----*
    C 'Costs'
    Scale = (Decimal('0.00'), Decimal('50000.00'))
    Weight = 45
    Threshold ind : 1000.00 + 0.00x ;  percentile:  9.5
    Threshold pref : 2500.00 + 0.00x ; percentile: 14.3
    Cf 'Comfort'
    Scale = (Decimal('0.00'), Decimal('100.00'))
    Weight = 6
    Threshold ind : 10.00 + 0.00x ;  percentile:   9.5
    Threshold pref : 20.00 + 0.00x ; percentile:  28.6
    Threshold veto : 80.00 + 0.00x ; percentile:  90.5
    ...

On the *Costs* criterion, 9.5% of the performance differences are considered insignificant and 14.3% below the preference discrimination threshold (lines 6-7). On the qualitative *Working Comfort* criterion, we observe again 9.5% of insignificant performance differences (line 11). Due to the imprecision in the subjective grading, we notice here 28.6% of performance differences below the preference discrimination threshold (Line 12). Furthermore, 100.0 - 90.5 = 9.5% of the performance differences are judged *considerably large* (Line 13); 80% and more of satisfaction differences triggering in fact an outranking polarisation. Same information is available for all the other criteria. 
 
A colorful comparison of all the performances is shown on :numref:`officeChoiceHeatmap` by the **heatmap** statistics, illustrating the respective quantile class of each performance. As the set of potential alternatives is tiny, we choose here a classification into performance quintiles.

   >>> t.showHTMLPerformanceHeatmap(colorLevels=5,
   ...                              rankingRule=None)

.. figure:: officeChoiceHeatmap.png
   :name: officeChoiceHeatmap
   :width: 500 px
   :align: center

   Unranked heatmap of the location choice performance tableau
	   
Location *A* (*Ave*) shows extreme and contradictory performances: highest *Costs* and no *Working Comfort* on one hand, and total satisfaction with respect to *Standing*, *Proximity* and *Parking facilities* on the other hand. Similar, but opposite, situation is given for location *C* (*Ces*): unsatisfactory *Working Space*, no *Standing* and no *Working Comfort* on the one hand, and lowest *Costs*, best *Proximity* and *Parking facilities* on the other hand. Contrary to these contradictory alternatives, we observe two appealing compromise decision alternatives: locations *D* (*Dom*) and *G* (*Gar*). Finally, location *F* (*Fen*) is clearly the less satisfactory alternative of all.

In view of :numref:`officeChoiceHeatmap`, what is now the office location we may recommend to the CEO as **best choice** ?


The outranking digraph
``````````````````````

To help the CEO choosing the best office location, we are going to compute pairwise outrankings (see [BIS-2013]_) on the set of potential locations. For two locations *x* and *y*, the situation "*x* outranks *y*", denoted :math:`(x \succsim y)`, is given when there is:

     1. a **majority** of criteria significance concordantly supporting that location *x* is *at least as well evaluated as* location *y*, and
     2. **no considerable** counter-performance observed on any discordant criterion.

The credibility of each pairwise outranking situation (see [BIS-2013]_), denoted :math:`r(x \succsim y)`, is by default measured in a bipolar significance valuation [-1.00, 1.00], where **positive** terms :math:`r(x \succsim y) > 0.0` indicate a **validated**, and **negative** terms :math:`r(x \succsim y) < 0.0` indicate a **non-validated** outranking situation; whereas the **median** value :math:`r(x \succsim  y) = 0.0` represents an **indeterminate** situation (see [BIS-2004a]_).   

For computing such a bipolar-valued outranking digraph from the given performance tableau *t*, we use the :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` class constructor from the :ref:`outrankingDigraphs module <outrankingDigraphs-label>`. The :py:class:`~digraphs.Digraph.showHTMLRelationTable` method shows below the resulting bipolar-valued adjacency matrix in a system browser window (see :numref:`officeChoiceOutranking`).

.. code-block:: pycon
   :linenos:

   >>> g = BipolarOutrankingDigraph(t)
   >>> g.showHTMLRelationTable()

.. figure:: officeChoiceOutranking.png
   :name: officeChoiceOutranking
   :width: 400 px
   :align: center

   The office choice outranking digraph  

In the relation table shown in :numref:`officeChoiceOutranking` we may notice rowwise that alternative *D* is **positively outranking** all other potential office locations. *D* is hence a *Condorcet winner*. Yet, alternatives *A* (the most expensive) and *C* (the cheapest) are also outranking or incomparable with all other locations; they are in fact **weak** *Condorcet winners*. Similarly, columnwise, we may notice that alternatives *A* and *F* are also positively outranked or incomparable to all the other locations. They are hence **weak** *Condorcet losers*. It is worthwhile noticing furthermore that alternative *A* is in fact conjointly a *weak Condorcet winner* **and** a *weak Condorcet loser*. 

.. code-block:: pycon
   :linenos:

   >>> g.computeCondorcetWinners()
    ['D']
   >>> g.computeWeakCondorcetWinners()
    ['A', 'C', 'D']
   >>> g.computeWeakCondorcetLosers()
    ['A', 'F']

For two locations *x* and *y*, the situation "*x* strictly outranks *y*", denoted :math:`(x \succnsim y)`, is given when *x* outranks *y* and *y* does not outrank *x*. From theory, we know that outranking digraphs are *strongly complete*, i.e. for all *x* and *y* in *X*, :math:`r(x \succsim y) + r(y \succsim x) \geq 0.0`. And they verify the *coduality principle*: :math:`r(x \not\succsim y) = r(y \succnsim x)` (see :ref:`On characterizing bipolar-valued outranking digraphs <Sufficiency-Tutorial-label>` and [BIS-2013]_).

We may hence compute a strict outranking digraph *gcd* with the *codual transform*, i.e. the *converse of the negation* (see Line 1 below) of digraph *g* (see tutorial on :ref:`Working with the outrankingDigraphs module <OutrankingDigraphs-Tutorial-label>`).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 1,8
   
   >>> gcd = ~(-g) # codual transform
   >>> gcd
   *------- Object instance description ------*
   Instance class       : BipolarOutrankingDigraph
   Instance name        : converse-dual-rel_officeChoice
   Actions              : 7
   Criteria             : 7
   Size                 : 10
   Determinateness (%)  : 71.43
   Valuation domain     : [-1.00;1.00]
   Attributes           : ['actions', 'ndigits', 'valuationdomain',
                           'objectives', 'criteria', 'evaluation',
			   'NA', 'order', 'gamma', 'notGamma',
			   'name', 'relation']

We observe in the resulting strict outranking digraph *gcd* 10 valid strict outranking situations (see Line 8) on which we are going to focus our search for a best choice recommendation. 

.. _Pragmatic-Principles--label:

Designing a best choice recommender system
``````````````````````````````````````````

Solving a best-choice problem consists traditionally in finding *the* unique best or optimal decision alternative. We adopt here instead a modern **recommender system** approach which shows a non empty subset of decision alternatives which contains by construction the potential best alternative(s).

The five *pragmatic principles* for computing such a *best choice recommendation* (BCR) are the following

    - **P1**: *Elimination for well motivated reasons* (**external stability**); each eliminated alternative has to be strictly outranked by at least one alternative in the BCR.
      
    - **P2**: *Minimal size*; the BCR must be as limited in cardinality as possible.
      
    - **P3**: *Efficient and informative* (**internal stability**); The BCR must not contain a self-contained sub-recommendation.
      
    - **P4**: *Effectively better*; the BCR must not be ambiguous in the sense that it may not be both a first choice as well as a last choice recommendation.

    - **P5**: *Maximally determined*; the BCR is, of all potential best-choice recommendations, the most determined one in the sense of the epistemic characteristics of the bipolar-valued outranking relation.

Let *X* be the set of potential decision alternatives. Let *Y* be a non empty subset of *X*, called a *choice* in the strict outranking digraph :math:`G(X,r(\succnsim))`. We can now qualify a BCR *Y* in following terms:

    - *Y* is called strictly *outranking* (resp. *outranked*) when for all not selected alternative *x* there exists an alternative *y* in *X* retained such that :math:`r(y \succnsim x) > 0.0` (resp. :math:`r(x \succnsim y) > 0.0`). Such a choice verifies the external stability (principle **P1**).
      
    - *Y* is called *weakly independent* when for all *x* not equal *y* in *Y* we observe :math:`r(x \succnsim y) \leq 0.0`. Such a choice verifies the internal stability (principle **P3**).
      
    - *Y* is conjointly a strictly *outranking* (resp. *outranked*) **and** *weakly independent* choice. Such a choice is called an *initial* (resp. *terminal*) *prekernel* (see the tutorial on :ref:`computing digraph kernels <Kernel-Tutorial-label>`). The initial prekernel is minimal in cardinality and verifies now principles **P1**, **P2** and **P3**.

    - In order to satisfy principle **P4**, we eliminate from a potential initial prekernel all those actions that are also member of a terminal prekernel. They give in fact **ambiguous** *first* as well as *last* choice recommendations. 
      
    - To finally verify principle **P5**, we recommend among all potential initial prekernels, a **most determined** one, i.e. a strictly *outranking* and *weakly independent* choice supported by the highest criteria significance. And in this most determined initial prekernel we eventually retain the alternative(s) that are included with highest criteria significance support (see the tutorial on :ref:`Computing bipolar-valued kernel membership characteristic vectors <Bipolar-Valued-Kernels-Tutorial-label>`).

Mind that a given strict outranking digraph may not always admit prekernels. This is the case when the digraph contains chordless circuits of odd length. Luckily, our strict outranking digraph *gcd* here does not show any chordless outranking circuits; a fact we can check with the :py:meth:`~digraphs.Digraph.showChordlessCircuits` method.

.. code-block:: pycon
   :linenos:

   >>> gcd.showChordlessCircuits()
    No circuits observed in this digraph.

When observing chordless odd outranking circuits, we need to break them open with the :py:class:`digraphs.BrokenCocsDigraph` class at their weakest link, before enumerating the prekernels.

We are ready now for building a first choice recommendation.

Computing the Rubis choice recommendation
`````````````````````````````````````````

Following the previously stated pragmatic principles, potential first choice recommendations may be determined by the **initial** and **terminal prekernels** --*weakly independent* and *strictly outranking* resp. *strictly outranked* choices-- of the strict outranking digraph (see the tutorial on :ref:`computing digraph kernels <Kernel-Tutorial-label>`). Any detected chordless odd outranking circuits are by default broken up (see [BIS-2008]_).

.. code-block:: pycon
   :name: strictBestChoice
   :caption: Computing the Rubis first choice recommendation
   :linenos:
   :emphasize-lines: 1,6,12-14,16

   >>> g.showChoiceRecommendation('Rubis',ChoiceVector=True)
    * --- First and last choice recommendation(s) ---*
     (in decreasing order of determinateness)   
    Credibility domain: [-1.00,1.00]
    === >> potential first choice(s)
    * choice              : ['A', 'C', 'D']
      independence        : 0.00
      dominance           : 0.10
      absorbency          : 0.00
      covering (%)        : 41.67
      determinateness (%) : 50.59
      - characteristic vector = { 'D': 0.02,
	           'A': 0.00, 'C': 0.00, 'G': 0.00,
		   'B': -0.02, 'E': -0.02, 'F': -0.02}
    === >> potential last choice(s) 
    * choice              : ['A', 'F']
      independence        : 0.00
      dominance           : -0.52
      absorbency          : 1.00
      covered (%)         : 50.00
      determinateness (%) : 50.00
      - most credible action(s) = { }
				  
It is interesting to notice in :numref:`strictBestChoice` (Line 6) that the **Rubis first and last choice recommendation** consists actually in the set of weak Condorcet winners: 'A', 'C' and 'D' and the set of weak Condorcet losers: 'A' and 'F'. In the corresponding characteristic vector (see Lines 6 and 12-14) are listed the bipolar credibility degrees with which each alternative may indeed be considered a first choice candidate (see [BIS-2006a]_, [BIS-2006b]_). Location 'D' is the most credible first choice. 

It is worthwhile noticing that location 'G', even if not among the weak Condorcet winners is nevertheless neither included nor excluded from the potential first choice candidates. Location *G* (*Gare*) is actually a most determined **quasi Condorcet Winner**, i.e. positively outranking all not weak Condorcet winners, namely locations *B* (*Bon*), *E* (*Bel*) and *F* (*Fen*) (see :numref:`quasiBestChoice` Line 3 and :ref:`a new efficient first choice recommender algorithm <Bipolar-Valued-Condorcet-Winners>`). 

.. code-block:: pycon
   :name: quasiBestChoice
   :caption: Computing the non ambiguous quasi Condorcet winners and losers
   :linenos:
   :emphasize-lines: 1,3,7

   >>> qcw = g.computeBpvQuasiCondorcetWinners(fusionType='conjunctive')
   >>> qcw.showMembershipCharacteristics()
    Gar:  +0.5448
    Ces:  +0.1034
    Dom:  +0.0207
    Ave:  +0.0000
    Bon:  +0.0000
    Bel:  +0.0000
    Fen:  -1.0000
    Valuation domain: [-1.00;+1.00]

Locations *Ces* (*C*) and *Dom* (*D*) are as well positive quasi Condorcet Winners. Location *Fen* (*F*) is the only quasi Condorcet loser. Being an ambiguous first as well as last choice recommendation, location *Ave* (*A*) does not appear in the list of non ambiguous quasi Condorcet winners. The first-ranked and last-ranked positions of alternative *A* in :numref:`strictBestChoice` Lines 6 and  16 indicate in fact its global incomparability status as shown in :numref:`bestOfficeChoice`.

.. code-block:: pycon
   :linenos:

   >>> gcd.exportGraphViz(fileName='bestChoiceChoice',
   ...                    firstChoice=['C','D'],
   ...                    lastChoice=['F'])
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to bestOfficeChoice.dot
     dot -Grankdir=BT -Tpng bestOfficeChoice.dot -o bestOfficeChoice.png

.. figure:: bestOfficeChoice.png
   :name: bestOfficeChoice
   :width: 250 px
   :align: center

   Best office choice recommendation from strict outranking digraph

Let us now compare in a pairwise perspective the performances of the apparently best compromise alternatives *D* and *G*  (see below). With the given preference discrimination thresholds, we notice that alternative *G* is actually **utterly** *at least as good as* alternative *D*:  :math:`r(G \succsim D) = +145/145 = +1.0` and alternative *D* is also positively, but less credibly, *at least as good as* alternative *G*:  :math:`r(D \succsim G) = +36/145 = +0.25` (see Line 14 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 14

   >>> g.showPairwiseComparison('G','D')
    *------------  pairwise comparison ----*
    Comparing actions : (G, D)
    crit. wght.  g(x)      g(y)    diff.  |   ind     pref    (G,D)/(D,G)   |
    =========================================================================
    C   45.00 -12000.00 -14100.00 +2100.00 | 1000.00 2500.00  +45.00/+0.00  | 
    Cf   6.00     50.00     30.00   +20.00 |   10.00   20.00   +6.00/-6.00  | 
    P    3.00     80.00     90.00   -10.00 |   10.00   20.00   +3.00/+3.00  | 
    Pr  32.00     60.00     70.00   -10.00 |   10.00   20.00  +32.00/+32.00 | 
    St  23.00     20.00     30.00   -10.00 |   10.00   20.00  +23.00/+23.00 | 
    V   26.00    100.00     50.00   +50.00 |   10.00   20.00  +26.00/-26.00 | 
    W   10.00     50.00     55.00    -5.00 |   10.00   20.00  +10.00/+10.00 |
    =========================================================================
    Valuation in range: [-145.00;+145.00]; global concordance: +145.00/+36.00

Yet, we must as well notice that the cheapest alternative *Ces* (*C*) is in fact **strictly outranking** alternative *G*:  :math:`r(C \succsim G) = +15/145 > 0.0`, and :math:`r(G \succsim C) = -15/145 < 0.0` (see Line 14 below). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 14

   >>> g.showPairwiseComparison('C','G')
    *------------  pairwise comparison ----*
    Comparing actions : (C, G)/(G, C)
    crit. wght.   g(x)     g(y)      diff.  |   ind.   pref.   	(C,G)/(G,C)  |
    ==========================================================================
    C    45.00 -6700.00 -12000.00  +5300.00 | 1000.00 2500.00  +45.00/-45.00 | 
    Cf    6.00    10.00     50.00    -40.00 |   10.00   20.00   -6.00/ +6.00 | 
    P     3.00   100.00     80.00    +20.00 |   10.00   20.00   +3.00/ -3.00 | 
    Pr   32.00    80.00     60.00    +20.00 |   10.00   20.00  +32.00/-32.00 | 
    St   23.00     0.00     20.00    -20.00 |   10.00   20.00  -23.00/+23.00 | 
    V    26.00    70.00    100.00    -30.00 |   10.00   20.00  -26.00/+26.00 | 
    W    10.00     0.00     50.00    -50.00 |   10.00   20.00  -10.00/+10.00 |
    =========================================================================
    Valuation in range: -145.00 to +145.00; global concordance: +15.00/-15.00

Following pragmatic principle **P3** --the required internal stability stating that a BCR should not contain a sub-recommendation-- alternative *G* is hence dropped from our first-ranked list of alternatives despite its quasi Condorcet winner's status. Yet, the credibility level :math:`r(C \succsim G)` of this  outranking situation is actually not very high: +15/145 = +0.104 (55.2% significance majority).

Robustness of the outranking digraph
````````````````````````````````````

Considering a potential imprecise knowledge of the different criteria significance weights, it appears opportune to compute in :numref:`confidentOfficeChoice` below a 90% confident outranking digraph (see the advanced topic on :ref:`computing confident outrankings with uncertain criteria significance weights <Bipolar-Valued-Likelihood-Tutorial-label>`).

.. code-block:: pycon
   :linenos:
   :name: confidentOfficeChoice
   :emphasize-lines: 1,9,12
   :caption: Computing a 90% confident outranking digraph

   >>> cg = ConfidentBipolarOutrankingDigraph(t,confidence=90.0)
   >>> cg
    *------- Object instance description ------*
     Instance class       : ConfidentBipolarOutrankingDigraph
     Instance name        : rel_officeChoice_CLT
     Actions              : 7
     Criteria             : 7
     Size                 : 16
     Uncertainty model    : triangular(a=0,b=2w)
     Likelihood domain    : [-1.0;+1.0]
     Confidence level     : 0.80 (90.0%)
     Confident credibility: > abs(0.104) (55.2%)
     Determinateness (%)  : 70.67
     Valuation domain     : [-1.00;1.00]

The :py:class:`~outrankingDigraphs.ConfidentBipolarOutrankingDigraph` class constructor assumes here that the criteria significance weights are in fact *triangular random variates* in the range 0 to 2 times the given significance weights (Line 9). With this working hypothesis, we obtain a 90% confident outranking digraph *cg* where three outranking situations with a credibility in the range [-15/145; +15/145] are put to *indeterminate* (Line 12). The pairwise outranking situations between location *C* and location *G* are for instance not 90% confident and the first choice recommendation now includes consequently this latter location as a further potential best choice candidate as shown in :numref:`confidentOfficeChoice3` Line 7. Notice furthermore that location 'D' is now only a *weak Condorcet winner* as the alternative is not 90% confidently outranking location *C*. 

.. code-block:: pycon
   :linenos:
   :name: confidentOfficeChoice3
   :emphasize-lines: 1,7,13-14,16,22
   :caption: Computing a 90% confident first choice recommendation

   >>> cg.showChoiceRecommendation('Rubis',RubisFusionType='epistemicFusion')
    Rubis choice recommendation
    ***************************
    First choice recommendation(s) (BCR)   
     Credibility domain: [-1.00,1.00]
    === >> potential first choice(s)
    * choice              : ['A', 'C', 'D', 'G']
     independence        : 0.00
     dominance           : 0.42
     absorbency          : 0.00
     covering (%)        : 50.00
     determinateness (%) : 75.52
     - most credible action(s) = { 'G': 0.54, 'C': 0.46,
                                   'A': 0.30, 'D': 0.25, }
    === >> potential last choice(s) 
    * choice              : ['A', 'B', 'F']
     independence        : 0.00
     dominance           : 0.00
     absorbency          : 1.00
     covered (%)         : 50.00
     determinateness (%) : 93.40
    - most credible action(s) = { 'F': 1.00, 'B': 0.56, 'A': 0.52, }
   Execution time: 0.008 seconds
   ***************************** 

Remarquable in :numref:`confidentOfficeChoice3` is the fact that, in the 90% confident outranking digraph, when replacing in the 'Rubis' method, the classical *max* and *min* operators by the corresponding disjunctive and conjunctive epistemic fusion operators, location *G* becomes the most credible first choice candidate and that location 'C', the cheapest one, is now a more credible confident choice than compromise location 'D' (Lines 13-14). Location *F* stays the most credible last choice candidate (Lines 16 and 22). Location 'A' remains hence an ambiguous 90% confident first and last choice candidate, even if it is a confident last choice recommendation for sure.

Computing the bipolar-valued set of non ambiguous weak Condorcet winners
````````````````````````````````````````````````````````````````````````

It may be opportune now to confirm this result by iterating, with the same epistemic fusion operators, the extraction of bipolar-valued sets of non ambiguous weak Condorcet winners and losers on the 90% confident outranking digraph (see :ref:`a new efficient first choice recommender algorithm <Bipolar-Valued-Condorcet-Winners>`). The :py:meth:`~digraphs.Digraph.showChoiceRecommendation` method provides therefore the '*IteratedCondorcetWinners*' argument and the *cwFusionType* parameter as shown in :numref:`confidentOfficeChoice2` Lines 1-2.

.. code-block:: pycon
   :linenos:
   :name: confidentOfficeChoice2
   :emphasize-lines: 1,6,9,12
   :caption: Computing iterated weak Condorcet winners and losers

   >>> cg.showChoiceRecommendation('IteratedCondorcetWinners',version='weak',
   ...                             cwFusionType='conjunctive')
    ******************************************
    Iterated weak conjunctive Condorcet winners or losers
    -----------------------------------------
      1rst-choice: 'G' (+0.54)
      1rst-choice: 'C' (+0.46)
      1rst-choice: 'D' (+0.25)
        indeterminate: 'A' (+0.00)
        indeterminate: 'E' (+0.00)
      1rst-reject: 'B' (+0.56)
      1rst-reject: 'F' (+1.00)
    -----------------------------------------
     Criteria significance majority in brakets
     Execution time: 0.012 sec.
    *****************************************

Notice that we obtain exactly the same result as with the 'Rubis' method [73]_, except that location *A* is now correctly flagged as being an indeterminate choice candidate (see Line 9). Location 'F' remains eventually the evident last choice recommendation (see Line 9).

To get a further interesting insight in the overall outranking situation, we finally make usage of the new :py:class:`~transitiveDigraphs.PartialBachetRanking` class imported from the :py:mod:`transitiveDigraphs` module, for computing a **partial ranking** of all the potential office locations (see the advanced topic on :ref:`partially ranking strategies <Partial-Ranking-Tutorial-label>`).

Partially ranking the outranking digraph
````````````````````````````````````````
In :numref:`BachetRanking0` Line 2, we operate the :ref:`epistemic disjunctive fusion <Epistemic-Fusion-label>` of the five best correlated linear rankings obtained from 200 random :ref:`Bachet rankings <Bachet-Tutorial-label>` (see Lines 4-8). In the resulting transitive partial outranking relation, alternatives *A*, *C*, *D* as well as *G* appear all ranked before *B* and *E*, whereas alternative *F* appears always last-ranked (see Lines 11 and 14).

.. code-block:: pycon
   :name: BachetRanking0
   :caption: Partially ranking the location alternatives
   :linenos:
   :emphasize-lines: 2,4-8,11,14

   >>> from transitiveDigraphs import PartialBachetRanking
   >>> pbr = PartialBachetRanking(g,randomized=200,maxNbrOfRankings=5,seed=4)
   >>> pbr.bachetRankings
    [(0.816, ['G', 'D', 'A', 'C', 'B', 'E', 'F']),
     (0.788, ['G', 'D', 'E', 'B', 'A', 'C', 'F']),
     (0.778, ['A', 'D', 'C', 'G', 'E', 'B', 'F']),
     (0.758, ['D', 'A', 'C', 'G', 'E', 'B', 'F']),
     (0.756, ['G', 'C', 'D', 'A', 'E', 'B', 'F'])]
   >>> pbr.showTransitiveDigraph()
    Ranking by Choosing and Rejecting
    1st ranked ['A', 'C', 'D', 'G']
       2nd ranked ['B', 'E']
       2nd last ranked ['B', 'E']
    1st last ranked ['F']
   >>> pbr.exportGraphViz('officeChoiceRanking',ArrowHeads=True)
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to officeChoiceRanking.dot
    dot -Grankdir=TB -Tpng officeChoiceRanking.dot -o officeChoiceRanking.png

.. figure:: officeChoiceRanking.png
   :name: officeChoiceRanking
   :width: 300 px
   :align: center

   Partially ranking the outranking digraph
	   
:numref:`officeChoiceRanking` makes hence again clearly apparent the important fact that the most expensive location *A* and the cheapest location *C*, both,  appear incomparable with all the other alternatives except the last-ranked location *F*. With the :py:meth:`~transitiveDigraphs.PartialBachetRanking.computePartialOutrankingConsensusQuality` method, we may check in :numref:`PartialBachetRanking1` the consensus quality of this partial ranking with respect to the marginal criterion rankings. 

.. code-block:: pycon
   :name: PartialBachetRanking1
   :caption: Consensus quality of the partial Bachet ranking
   :linenos:
   :emphasize-lines: 1,5-7,10-11,13
	
   >>> pbr.computePartialOutrankingConsensusQuality(Comments=True)
    Consensus quality of partial ranking:
    Criterion (weight)    : ordinal correlation
    ---------------------------------------
     Proximity (0.221)    : +1.000
     Parking (0.021)      : +0.900
     Visibility (0.179)   : +0.700
     Costs (0.310)        : +0.500
     Working Space (0.069): +0.500
     Standing (0.159)     : -0.300
     Comfort (0.041)      : -0.700
    Summary:
     Weighted mean marginal correlation (a) : +0.478
     Standard deviation (b)                 : +0.476
     Partial ranking fairness (a)-(b)       : +0.002

The partial *Bachet* ranking is 100% consistent with the *Proximity*, 95% consistent with the *Parking*  and 85% consistent with the *Visibility* criterion. These three criteria are the most significant ones (see Lines 5 and 7). The least considered criteria are the *Standing* and even more the *Comfort* criterion. The partial *Bachet* ranking is indeed  only 35% consistent with the *Standing* and only 15% consistent with the latter one (see Lines 10-11). The mean weighted marginal ordinal correlation index (+0.478, Line 13) over all the criteria shows eventually a partial ranking consensus supported by a nearly 75% criteria significance majority.   

We may finally use the best, with the outranking digraph *g* correlated (+0.816), *Bachet* ranking ['G', 'D', 'A', 'C', 'B', 'E', 'F']  for showing in :numref:`rankedOfficeChoiceHeatmap` a from best to worst ranked performance heatmap of all the potential office locations.

>>> t.showHTMLPerformanceHeatmap(actionsList=pbr.bachetRankings[0][1],
   ...                              Correlations=True)

.. figure:: rankedOfficeChoiceHeatmap.png
   :name: rankedOfficeChoiceHeatmap
   :width: 400 px
   :align: center

   The ranked performance heatmap of the potential office locations

In view of :numref:`rankedOfficeChoiceHeatmap`, office locations *G* or *D* make up convincing best choice recommendations with an apparent slight advantage for location *G*. Notice that both alternatives *A* and *C*, with their highly contrasted performance profiles, appear ranked in the midfield. Indeed, as they don't compare well, they may neither be first nor last ranked. Notice finally in the *tau* row above similar marginal ordinal correlation indexes as observed before in :numref:`PartialBachetRanking1` Lines 5-11.  

The :py:meth:`~digraphs.Digraph.showChoiceRecommendation` method now readily accepts the **'Bachet'** option for showing the first and last choices obtained from the previous  partial *Bachet* ranking result accessible in the *g.pbr* attribute (see :numref:`PartialBachetRanking10` Line 1).

.. code-block:: pycon
   :name: PartialBachetRanking10
   :caption: Bachet choice recommendation
   :linenos:
   :emphasize-lines: 1,9,13

   >>> g.showChoiceRecommendation('Bachet',randomized=200,seed=4)
    *---- Bachet Choice Recommendations ----*
    Ranking by recursively first and last choosing
     1st ranked ['A', 'C', 'D', 'G']
       2nd ranked ['B', 'E']
       2nd last ranked ['B', 'E']
     1st last ranked ['F']
    Quality of partial Bachet ranking
     Crisp ordinal correlation  : +1.000
     Epistemic determination    : +0.337
     Bipolar-valued equivalence : +0.337
    Execution time: 0.207 seconds
   >>> g.pbr
    *------- Digraph instance description ------*
     Instance class      : PartialBachetRanking
     Instance name       : converse-dual-rel_officeChoice_wk
     Digraph Order       : 7
     Digraph Size        : 10
     Valuation domain    : [-1.00;1.00]
     Determinateness (%) : 73.81
     Attributes          : ['actions', 'ndigits', 'valuationdomain',
                            'objectives', 'criteria', 'evaluation', 'NA',
			    'order', 'runTimes', 'nbrThreads', 'startMethod',
			    'gamma', 'notGamma', 'name', 'relation',
			    'rankings', 'bachetRankings', 'randomized',
			    'seed', 'maxNbrOfRankings', 'Polarised',
			    'partialBachetCorrelation', 'rankingByChoosing']

Due to the **Condorcet consistency** of the polarised *Bachet* ranking rule, the partial ranking digraph *g.pbr* represents here faithfully an actual transitive and asymmetrical part of the given outranking digraph *g* (see Lines 9, 13 and :ref:`Bachet-Tutorial-label`).  

Our first choice recommendations eventually appear essentially depending on the very importance the CEO is attaching to each one of his three decision objectives. In the setting here, where the CEO considers that *maximizing the future turnover* is the most important objective (81/145 = 0.56) followed by *minimizing the Costs* (45/145 = 0.31) and, less important, *maximizing the working conditions* (19/145 = 0.13), compromise locations *G* as well as *D* become the potential first choices candidates. However, if minimizing the *Costs* does not play much a role, it would perhaps be better to recommend the most advantageous location *A*; or if, on the contrary, the *Costs* objective does matter a lot, recommending the cheapest alternative *C* could perhaps become the more convincing first choice recommendation. 

It might be worth, as an **exercise**, to modify the criteria significance weights in the 'officeChoice.py' data file [64]_ in such a way that

    - all three decision objectives are considered *equally important*, and
    - all criteria under an objective are considered *equi-significant*.

What will become the best choice recommendation under this working hypothesis?

The next tutorial shows how to create or edit a performance tableau.

.. seealso::
   - :ref:`Alice’s best choice: A selection case study <Alice-Tutorial-label>`
   - :ref:`A new efficient choice recommender algorithm <Bipolar-Valued-Condorcet-Winners>`

Historical Notes
````````````````
The seminal article by *Bernard Roy* et al. about the outranking based best choice selection procedure called *ELECTRE* dates from 1966 and was actively promoted thereafter by the LAMSADE [61]_, *Roy*'s research laboratory at the newly founded University Paris 9 Dauphine ([ROY-1966]_). Our critical perspective on this seminal text may be consulted in [BIS-2009]_. Revolutionary for that time was the idea to solve this classical decision problem not by looking for **the best** decision alternative, but **recommending**, with the help of the **kernel** of the outranking digraph, a *subset* of potential best choice candidates.

The originally proposed meticulous illustrative performance tableau may be modelled at present by the following performance tableau data stored under the name *roy66.py* in the *examples* directory of the Digraph3 resources. 

======= ======== ==== ==== ==== ==== ==== ==== ========= ===========
 Criteria         Actions' performance grades   Grading   Veto
---------------- ----------------------------- --------- -----------
 Ident.  weight   a1   a2   a3   a4   a5   a6   Scale     Threshold
======= ======== ==== ==== ==== ==== ==== ==== ========= =========== 
  g1     3        2    0    0    4    4    4    0-4       2.5
  g2     3        4    1    2    1    2    2    0-4       2.5
  g3     3        1    1    0    2    3    4    0-4       2.5
  g4     1        2    4    4    2    2    3    0-4       2.5
  g5     1        4    2    1    2    3    3    0-4       2.5
======= ======== ==== ==== ==== ==== ==== ==== ========= ===========

Underlining the fact that the *ELECTRE* method takes into account solely ordinal performance grades, the originally proposed actions' grades were of ordinal linguistic nature: *bad*, *weak*, *average*, *good* and *excellent*. They have here arbitrarily been recoded as 0, 1, 2, 3 and 4. To show the usefulness of taking conjointly into account *concordance* **and** *discordance* arguments, an effective **veto discrimination threshold** of 2.5 is proposed, implying the polarisation of the outranking statements when the difference between two grades on a performance criterion is greater than two linguistic levels.      

In :numref:`roy66V1A` below we compute the corresponding outranking digraph *g*  (Lines 2-3).

.. code-block:: pycon
   :name: roy66V1A
   :caption: The original ELECTRE best choice problem
   :linenos:
   :emphasize-lines: 2-3,6-8

   >>> from outrankingDigraphs import *
   >>> pt = PerformanceTableau('roy66')
   >>> g = BipolarOutrankingDigraph(pt)
   >>> ranking = g.computeNetFlowsRanking()
   >>> ranking
    ['a6', 'a5', 'a1', 'a4', 'a2', 'a3']
   >>> g.showHTMLRelationTable(actionsList=ranking)
   >>> g.showHTMLPerformanceHeatmap(colorLevels=5,actionsList=ranking)

Using the *NetFlows* ranking: *a6* > *a5* > *a1* > *a4* > *a2* > *a3* (Lines 6 and 7) we show in :numref:`roy66V1Figures` below the corresponding **valued adjacency matrix**. The bipolar-valued outranking relation makes apparent that only the pair (*a1*, *a4*) shows in fact mutual **vetoed outrankings** statements. All other polarisations are certainly confirming either a *valid* (**+1.0**) or an invalid (**-1.0**) pairwise outranking situation. One may furthermore notice that alternatives *a5* and *a6* are indifferent *Condorcet* winners, i.e. they outrank both all other alternatives. And, alternatives *a2* and *a3* are indifferent *Condorcet* losers, i.e. they are outranked by all the other alternatives. 

Using again the same *NetFlows* ranking: *a6* > *a5* > *a1* > *a4* > *a2* > *a3* (Line 9), we show in :numref:`roy66V1Figures` below also the corresponding very convincing **performance heatmap**.

.. figure:: roy66V1Figures.png
   :name: roy66V1Figures
   :width: 550 px
   :align: center

   Solving the seminal best choice recommendation problem

Finally, in :numref:`roy66V1B`, our *Rubis* best choice recommendation confirms, with the help of the initial and terminal kernels of the corresponding strict outranking digraph (Lines 1,7,13,15,21), that alternatives *a6* and *a5* are potential first choice candidates and alternatives  *a3* and *a2* are potential last choice candidates. The *graphviz* drawing of the strict outranking digraph, oriented by the initial and terminal kernels, shows its transitive structure (see :numref:`roy66V1Figures`). 

.. code-block:: pycon
   :name: roy66V1B
   :caption: The Rubis choice recommendation
   :linenos:
   :emphasize-lines: 1,7,13,15,21-23

   >>> g.showChoiceRecommendation('Rubis')
    Rubis choice recommendation
    ***********************
    Rubis first choice recommendation(s) (BCR) 
     Credibility domain: [-1.00,1.00]
    === >> potential first choice(s)
     * choice              : ['a5', 'a6']
     independence        : 0.27
     dominance           : 0.45
     absorbency          : -1.00
     covering (%)        : 100.00
     determinateness (%) : 89.39
     - most credible action(s) = { 'a6': 1.00, 'a5': 0.27, }
    === >> potential last choice(s) 
     * choice              : ['a2', 'a3']
     independence        : 0.27
     dominance           : -1.00
     absorbency          : 1.00
     covered (%)         : 100.00
     determinateness (%) : 71.21
     - most credible action(s) = { 'a3': 0.45, 'a2': 0.27, }
   >>> (~(-g)).isTransitive()
    True
   >>> (~(-g)).exportGraphViz('roy66',firstChoice=['a6','a5'],
   ...                        lastChoice=['a2','a3'])
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to roy66V1.dot
     dot -Grankdir=BT -Tpng roy66.dot -o roy66.png

Following now a seminar presentation in 2005 at the LAMSADE, where the author promoted this usage of the strict outranking kernels as suitable candidates for delivering choice recommendations [BIS-2005]_, a critical discussion started about the methodological requirement for a convincing best choice recommendation to be *internally stable* (pragmatic principle **P3**). *Denis Bouyssou* illustrated his doubts with the potential outranking digraph shown in :numref:`bouyssou2005`.

.. figure:: bouyssou2005.png
   :name: bouyssou2005
   :width: 250 px
   :align: center

   The internal stability of a best choice recommendation in question

His commentary was the following: The only initial kernel of this digraph is the choice {*a*, *d*}. Yet, it is an ambiguous recommendation, as this choice is conjointly an *initial* --**outranking**-- and *terminal* --**outranked**-- *kernel*. If the instability of the best choice recommendation is, however, not considered a problem then the choice {*a*, *b*} shows the most convincing strict outranking quality and could be recommended in priority as best choice candidates. Adding alternative *d* to the set of potential best choice candidates is not convincing as there exists in the given digraph the node *b*, which is better evaluated than *d*. The argument that the incomparability between *a* and *d* should favour *d* as potential best choice is interesting but another hypothesis could be that *b* perhaps outranks *a*. In this latter case, it seams clear that the actual best choice recommendation should be reduced to node *b*, unless one disposes of other information, like a performance tableau and/or the actual computation method of the outranking situations. In any case, one has to be very clear about the available information when judging a best choice procedure.

It became thereafter obvious for us all that both the lack of a specific performance tableau as well as the lack of a precisely defined algorithm for computing valid outranking situations do not allow to judge if a given digraph does indeed model a potential outranking relation. In our present bipolar-valued epistemic approach, a valid outranking digraph instance, following from a given performance tableau and the disjunctive epistemic fusion construction of the outranking relation, will necessarily verify the :ref:`strong completeness condition and the coduality principle <Sufficiency-Tutorial-label>`. As a consequence, incomparability situations are now modelled by *epistemic indeterminateness* and not by the actual absence of a reciprocal outranking relation.

The digraph put forward by *Bouyssou* in the October 2005 discussion is not strongly complete --node *a* is not outranking node *d* and vice versa-- and does hence not represent, in our present sense, a valid outranking digraph instance. Yet, it may be a partial tournament and as such it could be a strict outranking digraph, i.e. the asymmetrical part --the codual-- of a valid outranking digraph. In this case, nodes *a* and *d* --the kernel of the strict outranking digraph-- would actually positively outrank each other and, hence, represent both indifferently the natural best choice candidates. However, in this not strict outranking digraph, node *a* becomes also the unique *Condorcet* winner --positively outranking all other nodes-- and gives hence the evident unique best choice recommendation. Only after 2013, when the strong completeness and the coduality properties of the outranking digraph were discovered, became it obvious that the initial prekernels of the strict outranking digraph, coupled with the solution of the corresponding kernel equation system, could in fact deliver convincing best choice recommendations (see [BIS-2013]_).

Yet, *Bouyssou* and the critical audience of the 2005 seminar would be satisfied to see their doubts somehow confirmed by the solution of the office location choice problem shown previously. Indeed, the initial prekernel {*A*, *C*, *D*} of the corresponding strict outranking digraph does not retain location *G* --as it is actually strictly outranked by location *C* -- and proposes solely locations *C* and *D* as credible best choice candidates. This latter location appears however certainly outranked by location *G*. Questioning the confidence of outranking statements showing, the case given, weak positive credibilities, may result in a more convincing first-choice recommendation.

A major computational breakthrough could be recently achieved by reviewing the implementation of the conjunctive epistemic fusion operator. It is now possible to compute bipolar-valued sets of *weak Condorcet winners and losers* in :math:`\mathcal{O}(n^2)` complexity.

But it is eventually also the new :ref:`Bachet partial ranking rule <Partial-Ranking-Tutorial-label>` that allows nowadays to compute a partial transitive tournament, very close in a bipolar-valued  ordinal correlation sense to the actual transitive part of the given strict outranking digraph, that definitely supports our kernels based recommending approach. The unique initial and terminal kernels of such a transitive asymmetric digraph, easily found via a topological sort algorithm, may indeed deliver more effectively convincing first and/or last choice recommendations.

.. seealso::

   - :ref:`A new efficient choice recommender algorithm <Bipolar-Valued-Condorcet-Winners>`
   - :ref:`Bachet partial ranking rule <Partial-Ranking-Tutorial-label>`

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _New-PerformanceTableau-Tutorial-label:

How to create a new performance tableau instance
------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

In this tutorial we illustrate a way of creating a new :py:class:`~perfTabs.PerformanceTableau` instance by editing a template with 5 decision alternatives, 3 decision objectives and 6 performance criteria. 

Editing a template file
```````````````````````

For this purpose we provide the following `perfTab_Template.py <_static/perfTab_Template.py>`_ file in the *examples* directory of the **Digraph3** resources.

.. code-block:: python
   :name: perfTabTemplate
   :caption: PerformanceTableau object template
   :linenos:
   :emphasize-lines: 13,27,42,61,65

   #########################################################
   # Digraph3 documentation
   # Template for creating a new PerformanceTableau instance
   # (C) R. Bisdorff Mar 2021
   # Digraph3/examples/perfTab_Template.py
   ##########################################################
   from decimal import Decimal
   from collections import OrderedDict
   #####
   # edit the decision actions
   # avoid special characters, like '_', '/' or ':',
   # in action identifiers and short names
   actions = OrderedDict([
    ('a1', {
     'shortName': 'action1',
     'name': 'decision alternative a1',
     'comment': 'some specific features of this alternative',
      }),
     ...
     ...
   ])
   #####
   # edit the decision objectives
   # adjust the list of performance criteria
   # and the total weight (sum of the criteria weights)
   # per objective
   objectives = OrderedDict([
    ('obj1', {
     'name': 'decision objective obj1',
     'comment': "some specific features of this objective",
     'criteria': ['g1', 'g2'],
     'weight': Decimal('6'),
     }),
     ...
     ...
    ])
   #####
   # edit the performance criteria
   # adjust the objective reference
   # Left Decimal of a threshold = constant part and
   #  right Decimal = proportional part of the threshold 
   criteria = OrderedDict([
    ('g1', {
     'shortName': 'crit1',
     'name': "performance criteria 1",
     'objective': 'obj1',
     'preferenceDirection': 'max',
     'comment': 'measurement scale type and unit',
     'scale': (Decimal('0.0'), Decimal('100.0'),
     'thresholds': {'ind':  (Decimal('2.50'), Decimal('0.0')),
		    'pref': (Decimal('5.00'), Decimal('0.0')),
		    'veto': (Decimal('60.00'), Decimal('0.0'))
                   },
     'weight': Decimal('3'),
     }),
     ...
     ...
    ])
   #####
   # default missing data symbol = -999
   NA = Decimal('-999')
   #####
   # edit the performance evaluations
   # criteria to be minimized take negative grades
   evaluation = {
    'g1': {
       'a1':Decimal("41.0"),
       'a2':Decimal("100.0"),
       'a3':Decimal("63.0"),
       'a4':Decimal('23.0'),
       'a5': NA,
      },
    # g2 is of ordinal type and scale 0-10
    'g2': {
       'a1':Decimal("4"),
       'a2':Decimal("10"),
       'a3':Decimal("6"),
       'a4':Decimal('2'),
       'a5':Decimal('9'),
      },
    # g3 has preferenceDirection = 'min'
    'g3': {
       'a1':Decimal("-52.2"),
       'a2':NA,
       'a3':Decimal("-47.3"),
       'a4':Decimal('-35.7'),
       'a5':Decimal('-68.00'),
      },
    ...
    ...
    }
   ####################

The template file, shown in :numref:`perfTabTemplate`, contains first the instructions to import the required *Decimal* and *OrderedDict* classes (see Lines 7-8). Four main sections are following: the potential decision **actions**, the decision **objectives**, the performance **criteria**, and finally the performance **evaluation**.  

Editing the decision alternatives
`````````````````````````````````

Decision alternatives are stored in attribute **actions** under the *OrderedDict* format (see the `OrderedDict <https://docs.python.org/3/library/collections.html>`_ description in the Python documentation).

Required attributes of each decision alternative, besides the object **identifier**,  are: **shortName**, **name** and **comment** (see Lines 15-17). The *shortName* attribute is essentially used when showing the performance tableau or the performance heatmap in a browser view.

.. note::

   Mind that graphviz drawings require digraph actions' (nodes) identifier strings without any special characters like `_` or `/`.

Decision actions descriptions are stored in the order of which they appear in the stored instance file. The `OrderedDict` object keeps this given order when iterating over the decision alternatives.

The random performance tableau models presented in the previous tutorial use the *actions* attribute for storing special features of the decision alternatives. The *Cost-Benefit* model, for instance, uses a **type** attribute for distinguishing between *advantageous*, *neutral* and *cheap* alternatives. The *3-Objectives* model keeps a detailed record of the performance profile per decision objective and the corresponding random generators per performance criteria (see Lines 7- below).

.. code-block:: pycon
   :linenos:

   >>> t = Random3ObjectivesPerformanceTableau()
   >>> t.actions
    OrderedDict([
     ('p01', {'shortName': 'p01',
              'name': 'action p01 Eco~ Soc- Env+',
              'comment': 'random public policy',
	      'Eco': 'fair',
	      'Soc': 'weak',
	      'Env': 'good',
              'profile': {'Eco':'fair',
	                  'Soc':'weak',
			  'Env':'good'}
              'generators': {'ec01': ('triangular', 50.0, 0.5),
                             'so02': ('triangular', 30.0, 0.5),
		             'en03': ('triangular', 70.0, 0.5),
		             ...
		             },
              }
         ),
      ...
      ])

The second section of the template file concerns the decision *objectives*.

Editing the decision objectives
```````````````````````````````

The minimal required attributes (see :numref:`perfTabTemplate` Lines 27-33) of the ordered decision **objectives** dictionary, besides the individual objective identifiers, are **name**, **comment**, **criteria** (the list of significant performance criteria) and **weight** (the importance of the decision objective). The latter attribute contains the sum of the *significance* weights of the objective's criteria list. 

The **objectives** attribute is methodologically useful for specifying the performance criteria significance in building decision recommendations. Mostly, we assume indeed that decision objectives are all equally important and the performance criteria are equi-significant per objective. This is, for instance, the default setting in the random *3-Objectives* performance tableau model.

.. code-block:: pycon
   :caption: Example of decision objectives' description
   :name: 3Objectives
   :linenos:

   >>> t = Random3ObjectivesPerformanceTableau()
   >>> t.objectives
    OrderedDict([
     ('Eco',
      {'name': 'Economical aspect',
       'comment': 'Random3ObjectivesPerformanceTableau generated',
       'criteria': ['ec01', 'ec06', 'ec09'],
       'weight': Decimal('48')}),
     ('Soc',
      {'name': 'Societal aspect',
       'comment': 'Random3ObjectivesPerformanceTableau generated',
       'criteria': ['so02', 'so12'],
       'weight': Decimal('48')}),
     ('Env',
      {'name': 'Environmental aspect',
       'comment': 'Random3ObjectivesPerformanceTableau generated',
       'criteria': ['en03', 'en04', 'en05', 'en07',
                    'en08', 'en10', 'en11', 'en13'],
       'weight': Decimal('48')})
    ])

The importance weight sums up to 48 for each one of the three example decision objectives shown in :numref:`3Objectives` (Lines 8,13 and 19), so that the significance of each one of the 3 economic criteria is set to 16, of both societal criteria is set to 24, and of each one of the 8 environmental criteria is set to 8.

.. note::

   Mind that the **objectives** attribute is always present in a *PerformanceTableau* object instance, even when empty. In this case, we consider that each performance criterion canonically represents in fact its own decision objective. The criterion significance equals in this case the corresponding decision objective's importance weight.

The third section of the template file concerns now the *performance criteria*.

Editing the family of performance criteria
``````````````````````````````````````````

In order to assess how well each potential decision alternative is satisfying a given decision objective, we need *performance criteria*, i.e. decimal-valued grading functions gathered in an ordered **criteria** dictionary. The required attributes (see :numref:`criterionDescription`), besides the criteria identifiers, are the usual **shortName**, **name** and **comment**. Specific for a criterion are furthermore the **objective** reference, the significance **weight**, the grading **scale** (minimum and  maximum performance values), the **preferenceDirection** ('max' or 'min') and the performance discrimination **thresholds**.

.. code-block:: python
   :caption: Example of performance criteria description
   :name: criterionDescription
   :linenos:

   criteria = OrderedDict([
    ('g1', {
     'shortName': 'crit1',
     'name': "performance criteria 1",
     'comment': 'measurement scale type and unit',
     'objective': 'obj1',
     'weight': Decimal('3'),
     'scale': (Decimal('0.0'), Decimal('100.0'),
     'preferenceDirection': 'max',
     'thresholds': {'ind':  (Decimal('2.50'), Decimal('0.0')),
		    'pref': (Decimal('5.00'), Decimal('0.0')),
		    'veto': (Decimal('60.00'), Decimal('0.0'))
                   },
     }),
    ...
    ...])

In our bipolar-valued outranking approach, all performance criteria implement *decimal-valued* grading functions, where preferences are either *increasing* or *decreasing* with measured performances.

.. note::

   In order to model a **coherent** performance tableau, the decision criteria must satisfy two methodological requirements:

       1. **Independance**: Each decision criterion implements a grading that is *functionally independent* of the grading of the other decision criteria, i.e. the performance measured on one of the criteria does not *constrain* the performance measured on any other criterion.
       2. **Non redundancy**: Each performance criterion is only *significant* for a *single* decision objective.

In order to take into account any, usually *unavoidable*, **imprecision** of the performance grading procedures, we may specify three performance **discrimination thresholds**: an **indifference** ('ind'), a **preference** ('pref') and a **considerable performance difference** ('veto') threshold (see :numref:`criterionDescription` Lines 10-12). The left decimal number of a threshold description tuple indicates a *constant part*, whereas the right decimal number indicates a proportional part.

On the template performance criterion *g1*, shown in :numref:`criterionDescription`, we observe for instance a grading scale from 0.0 to 100.0 with a constant *indifference* threshold of 2.5, a constant *preference* threshold of 5.0, and a constant *considerable performance difference* threshold of 60.0. The latter theshold  will trigger, the case given, a *polarisation* of the outranking statement [BIS-2013]_ .

In a random *Cost-Benefit* performance tableau model we may obtain by default the following content.

.. code-block:: pycon
   :caption: Example of cardinal Costs criterion
   :name: costsCriterion
   :linenos:

   >>> tcb = RandomCBPerformanceTableau()
   >>> tcb.showObjectives()
    *------ decision objectives -------"
     C: Costs
      c1 random cardinal cost criterion 6
     Total weight: 6.00 (1 criteria)
    ...
    ...
   >>> tcb.criteria
    OrderedDict([
     ('c1', {'preferenceDirection': 'min',
             'scaleType': 'cardinal',
	     'objective': 'C',
	     'shortName': 'c1',
	     'name': 'random cardinal cost criterion',
	     'scale': (0.0, 100.0),
	     'weight': Decimal('6'),
	     'randomMode': ['triangular', 50.0, 0.5],
	     'comment': 'Evaluation generator: triangular law ...',
             'thresholds':
	      OrderedDict([
	       ('ind', (Decimal('1.49'), Decimal('0'))),
	       ('pref', (Decimal('3.7'), Decimal('0'))),
	       ('veto', (Decimal('67.71'), Decimal('0')))
	       ])
	     }
      ...
      ...
      ])

Criterion *c1* appears here (see :numref:`costsCriterion`) to be a cardinal criterion to be minimized and significant for the *Costs* (*C*) decision objective. We may use the :py:meth:`~perfTabs.PerformanceTableau.showCriteria` method for printing the corresponding performance discrimination thresholds.

.. code-block:: pycon
   :linenos:

   >>> tcb.showCriteria(IntegerWeights=True)
    *----  criteria -----*
     c1 'Costs/random cardinal cost criterion'
      Scale = (0.0, 100.0)
      Weight = 6 
      Threshold ind : 1.49 + 0.00x ; percentile: 5.13
      Threshold pref : 3.70 + 0.00x ; percentile: 10.26
      Threshold veto : 67.71 + 0.00x ; percentile: 96.15

The *indifference* threshold on this criterion amounts to a constant value of 1.49 (Line 6 above). More or less 5% of the observed performance differences on this criterion appear hence to be **insignificant**. Similarly, with a preference threshold of 3.70, about 90% of the observed performance differences are preferentially **significant** (Line 7). Furthermore, 100.0 - 96.15 = 3.85% of the observed performance differences appear to be **considerable** (Line 8) and will trigger a *polarisation* of the corresponding outranking statements.

After the performance criteria description, we are ready for recording the actual *performance table*.

Editing the performance table
`````````````````````````````

The individual grades of each decision alternative on each decision criterion are recorded in a double *criterion* x *action* dictionary called **evaluation** (see :numref:`evaluationDescription`). As we may encounter missing data cases, we previously define a *missing data* symbol **NA** which is set here to a value disjoint from all the measurement scales, by default *Decimal('-999')* (Line 2).

.. code-block:: python
   :caption: Editing performance grades
   :name: evaluationDescription
   :linenos:
      
   #----------
   NA = Decimal('-999')
   #----------
   evaluation = {
    'g1': {
       'a1':Decimal("41.0"),
       'a2':Decimal("100.0"),
       'a3':Decimal("63.0"),
       'a4':Decimal('23.0'),
       'a5': NA,  # missing data
      },
     ...
     ...
    # g3 has preferenceDirection = 'min'
    'g3': {
       'a1':Decimal("-52.2"), # negative grades
       'a2':NA,
       'a3':Decimal("-47.3"),
       'a4':Decimal('-35.7'),
       'a5':Decimal('-68.00'),
      },
    ...
    ...
    }

Notice in :numref:`evaluationDescription` (Lines 16- ) that on a criterion with *preferenceDirection* = '**min**' all performance grades are recorded as **negative** values.

We may now inspect the eventually recorded complete template performance table.

.. code-block:: pycon
   :linenos:

   >>> from perfTabs import PerformanceTableau   
   >>> t = PerformanceTableau('perfTab_Template')
   >>> t.showPerformanceTableau(ndigits=1)
    *----  performance tableau -----*
     Criteria  |  'g1'   'g2'  'g3'  'g4'   'g5'   'g6'   
     Actions   |    3      3     6     2      2      2    
      ---------|-----------------------------------------
     'action1' |  41.0   4.0  -52.2  71.0   63.0   22.5  
     'action2' | 100.0  10.0    NA   89.0   30.7   75.0  
     'action3' |  63.0   6.0  -47.3  55.4   63.5    NA   
     'action4' |  23.0   2.0  -35.7  83.5   37.5   54.9  
     'action5' |   NA    9.0  -68.0  10.0   88.0   75.0

We may furthermore compute the associated outranking digraph and check if we observe any polarised outranking situtations.

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> g = BipolarOutrankingDigraph(t)
   >>> g.showPolarisations()
    *----  Negative polarisations ----*
     number of negative polarisations : 1 
     1: r(a4 >= a2) = -0.44
     criterion: g1
     Considerable performance difference : -77.00
     Veto discrimination threshold       : -60.00
     Polarisation: r(a4 >= a2) = -0.44 ==> -1.00
    *----  Positive polarisations ----*
     number of positive polarisations: 1 
     1: r(a2 >= a4) = 0.56
     criterion: g1
     Considerable performance difference : 77.00
     Counter-veto threshold              : 60.00
     Polarisation: r(a2 >= a4) = 0.56 ==> +1.00

Indeed, due to the considerable performance difference (77.00) oberved on performance criterion *g1*, alternative *a2* **for sure** *outranks* alternative *a4*, respectively *a4* **for sure** *does not outrank* *a2*.

Inspecting the template outranking relation
```````````````````````````````````````````

Let us have a look at the outranking relation table.

.. code-block:: pycon
   :caption: The template outranking relation
   :name: templateRelation
   :linenos:

   >>> g.showRelationTable()
    * ---- Relation Table -----
       r   |  'a1'   'a2'   'a3'   'a4'   'a5'   
      -----|-----------------------------------
      'a1' | +1.00  -0.44  -0.22  -0.11  +0.06  
      'a2' | +0.44  +1.00  +0.33  +1.00  +0.28  
      'a3' | +0.67  -0.33  +1.00  +0.00  +0.17  
      'a4' | +0.11  -1.00  +0.00  +1.00  +0.06  
      'a5' | -0.06  -0.06  -0.17  -0.06  +1.00

We may notice in the outranking relation table above (see :numref:`templateRelation`) that decision alternative *a2* positively **outranks** all the other four alternatives  (Line 6). Similarly, alternative *a5* is positively **outranked** by all the other alternatives (see Line 9). We may orient this way the *graphviz* drawing of the template outranking digraph. 

   >>> g.exportGraphViz(fileName= 'template',
   ...                  firstChoice =['a2'],
   ...                  lastChoice=['a5'])
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to template.dot
     dot -Grankdir=BT -Tpng template.dot -o template.png

    
.. figure:: template.png
   :name: templateDrawing
   :width: 200 px
   :align: center

   The template outranking digraph


In :numref:`templateDrawing` we may notice that the template outranking digraph models in fact a **partial order** on the five potential decision alternatives. Alternatives *action3* ('a3' ) and *action4* ('a4') appear actually **incomparable**. In :numref:`templateRelation`  their pairwise outranking chracteritics show indeed the **indeterminate** value 0.00 (Lines 7-8). We may check their pairwise comparison as follows.

.. code-block:: pycon
   :linenos:

   >>> g.showPairwiseComparison('a3','a4')
    *------------  pairwise comparison ----*
    Comparing actions : (a3, a4)
     crit. wght.  g(x)   g(y)   diff  	| ind   pref   r()  | 
     -------------------------------  	 -------------------
     g1   3.00  63.00   23.00  +40.00 	| 2.50  5.00  +3.00 | 
     g2   3.00   6.00    2.00   +4.00 	| 0.00  1.00  +3.00 | 
     g3   6.00 -47.30  -35.70  -11.60 	| 0.00 10.00  -6.00 | 
     g4   2.00  55.40   83.50  -28.10 	| 2.09  4.18  -2.00 | 
     g5   2.00  63.50   37.50  +26.00 	| 0.00 10.00  +2.00 | 
     g6   NA    54.90
     Outranking characteristic value:   r(a3 >= a4) = +0.00
     Valuation in range: -18.00 to +18.00

The incomparability situation between 'a3' and 'a4' results here from a perfect balancing of positive (+8) and negative (-8) criteria significance weights.

Ranking the template peformance tableau
```````````````````````````````````````

We may eventually rank the five decision alternatives shown in  :numref:`templateDrawing` with a coloured heatmap browser view following the *Copeland* ranking rule which consistently reproduces the apparent partial outranking order. 

   >>> g.showHTMLPerformanceHeatmap(ndigits=1,colorLevels=5,
   ...    Correlations=True,rankingRule='Copeland',GrayScales=False,
   ...    pageTitle='Heatmap of the template performance tableau')

.. image:: templateHeatmapCop.png
   :width: 600 px
   :align: center

Due to a 11 against 7 **plurality tyranny** effect, the *Copeland* ranking rule, essentially based on crisp majority outranking counts, puts here alternative *action5* (*a5*) last, despite its excellent grades observed on criteria *g2*, *g5* and *g6*. A slightly **fairer** ranking result may be obtained with the *NetFlows* ranking rule. Notice below by the way the *GrayScales* parameter which may produce a grayscale version of the heatmap [72]_.

.. code-block:: python
   :linenos:
   :emphasize-lines: 3

   >>> g.showHTMLPerformanceHeatmap(ndigits=1,colorLevels=5,
   ...    Correlations=True,rankingRule='NetFlows',
   ...    GrayScales=True,
   ...    pageTitle='Grayscale version of the template heatmap')

.. image:: templateHeatmapNF.png
   :width: 450 px
   :align: center

It might be opportune to furthermore study the robustness of the apparent outranking situations when assuming only *ordinal* or *uncertain* criteria significance weights. If interested in mainly objectively *unopposed* (multipartisan) outranking situations, one might also try the :py:class:`~outrankingDigraphs.UnOpposedOutrankingDigraph` constructor. (see the :ref:`advanced topics of the Digraph3 documentation <Advanced-Topics-label>`). 

Back to :ref:`Content Table <Tutorial-label>`

------------------------

.. _RandomPerformanceTableau-Tutorial-label:

Generating random performance tableaux with the :py:mod:`randPerfTabs` module
-----------------------------------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

Introduction
````````````

The :py:mod:`randomPerfTabs` module provides several constructors for generating random performance tableaux models of different kind, mainly for the purpose of testing implemented methods and tools presented and discussed in the Algorithmic Decision Theory course at the University of Luxembourg. This tutorial concerns the most useful models.

The simplest model, called **RandomPerformanceTableau**, generates
a set of *n* decision actions, a set of *m* real-valued
performance criteria, ranging by default from 0.0 to 100.0,
associated with default discrimination thresholds: 2.5 (ind.),
5.0 (pref.) and 60.0 (veto). The generated performances are
Beta(2.2) distributed on each measurement scale.

One of the most useful models, called
**RandomCBPerformanceTableau**, proposes a performance tableau
involving two decision objectives,
named *Costs* (to be minimized) respectively *Benefits* (to be
maximized); its purpose being to generate more or less
contradictory performances on these two, usually conflicting,
objectives. *Low costs* will randomly be coupled with *low
benefits*, whereas *high costs* will randomly be coupled
with high benefits.

Many public policy decision problems involve three often
conflicting decision objectives taking into account *economical*,
*societal* as well as *environmental* aspects. For this type of
performance tableau model, we provide a specific model,
called **Random3ObjectivesPerformanceTableau**.

Deciding which students, based on the grades obtained in a
number of examinations, validate or not their academic studies,
is the common decision practice of universities and academies.
To thouroughly study these kind of decision problems,
we provide a corresponding performance tableau model, called
**RandomAcademicPerformanceTableau**, which gathers grades
obtained by a given number of students in a given number of
weighted courses.    

In order to study aggregation of election results (see the tutorial on
:ref:`LinearVoting-Tutorial-label`) in the context
of bipolar-valued outranking digraphs, we provide furthermore a
specific performance tableau model called **RandomRankPerformanceTableau**
which provides ranks (linearly ordered performances without ties) of a given number of election candidates (decision actions) for a given number of weighted voters (performance criteria).
 
Random standard performance tableaux
````````````````````````````````````
    
The :py:class:`~randomPerfTabs.RandomPerformanceTableau` class, the simplest of the kind, specializes the generic :py:class:`~perfTabs.PerformanceTableau` class, and takes the following parameters.

    * numberOfActions := nbr of decision actions.
    * numberOfCriteria := number performance criteria.
    * weightDistribution := 'random' (default) | 'fixed' | 'equisignificant':
      
         | If 'random', weights are uniformly selected randomly
         | from the given weight scale;
         | If 'fixed', the weightScale must provided a corresponding weights
         | distribution;
         | If 'equisignificant', all criterion weights are put to unity.
	 
    * weightScale := [Min,Max] (default =(1,numberOfCriteria).
    * IntegerWeights := True (default) | False (normalized to proportions of 1.0).
    * commonScale := [a,b]; common performance measuring scales (default = [0.0,100.0])
    * commonThresholds := [(q0,q1),(p0,p1),(v0,v1)]; common indifference(q), preference (p) and considerable performance difference discrimination thresholds. For each threshold type *x* in *{q,p,v}*, the float x0 value represents a constant percentage of the common scale and the float x1 value a proportional value of the actual performance measure. Default values are [(2.5.0,0.0),(5.0,0.0),(60.0,0,0)]. 
    * commonMode := common random distribution of random performance measurements (default = ('beta',None,(2,2)) ):
      
         | ('uniform',None,None), uniformly distributed float values on the given common scales' range [Min,Max]. 
         | ('normal',*mu*,*sigma*), truncated Gaussian distribution, by default *mu* = (*b-a*)/2 and *sigma* = (*b-a*)/4. 
         | ('triangular',*mode*,*repartition*), generalized triangular distribution with a probability repartition parameter specifying the probability mass accumulated until the mode value. By default, *mode* = (*b-a*)/2 and *repartition* = 0.5.
         | ('beta',None,(alpha,beta)), a beta generator with default alpha=2 and beta=2 parameters.
	 
    * valueDigits := <integer>, precision of performance measurements (2 decimal digits by default).
    * missingDataProbability := 0 <= float <= 1.0 ; probability of missing performance evaluation on a criterion for an alternative (default 0.025).
    * NA := <Decimal> (default = -999); missing data symbol. 
  
Code example.

.. code-block:: pycon
   :name: randomPerformanceTableau
   :caption: Generating a random performance tableau
   :linenos:
   :emphasize-lines: 24

   >>> from randomPerfTabs import RandomPerformanceTableau
   >>> t = RandomPerformanceTableau(numberOfActions=21,numberOfCriteria=13,seed=100)
   >>> t.actions
	{'a01': {'comment': 'RandomPerformanceTableau() generated.',
		'name': 'random decision action'},
	 'a02': { ... },
	 ...
	}
   >>> t.criteria
	{'g01': {'thresholds': {'ind' : (Decimal('10.0'), Decimal('0.0')),
			       'veto': (Decimal('80.0'), Decimal('0.0')),
			       'pref': (Decimal('20.0'), Decimal('0.0'))},
		'scale': [0.0, 100.0],
		'weight': Decimal('1'),
		'name': 'digraphs.RandomPerformanceTableau() instance',
		'comment': 'Arguments: ; weightDistribution=random;
		    weightScale=(1, 1); commonMode=None'},
	  'g02':  { ... },
	  ...
	 }
   >>> t.evaluation
	{'g01': {'a01': Decimal('15.17'),
		 'a02': Decimal('44.51'),
		 'a03': Decimal('-999'),  # missing evaluation
		 ...
		 },
	  ...
	 }
   >>> t.showHTMLPerformanceTableau()

.. figure:: randomPerfTab1.png
   :width: 500 px
   :align: center

   Browser view on random performance tableau instance

.. note::

   Missing (NA) evaluation are registered in a performance tableau by default as *Decimal('-999')* value (see :numref:`randomPerformanceTableau` Line 24). Best and worst performance on each criterion are marked in *light green*, respectively in *light red*.

.. _Cost-Benefit-Performance-Tableau-label:
	    
Random Cost-Benefit performance tableaux
````````````````````````````````````````

We provide the :py:class:`~randomPerfTabs.RandomCBPerformanceTableau` class for generating random *Cost* versus *Benefit* organized performance tableaux following the directives below:

    * We distinguish three types of decision actions: *cheap*, *neutral* and *expensive* ones with an equal proportion of 1/3. We also distinguish two types of weighted criteria: *cost* criteria to be *minimized*, and *benefit* criteria to be *maximized*; in the proportions 1/3 respectively 2/3. 
    * Random performances on each type of criteria  are drawn, either from an ordinal scale [0;10], or from a cardinal scale [0.0;100.0], following a parametric triangular law of mode: 30\% performance for cheap, 50% for neutral, and 70% performance for expensive decision actions, with constant probability repartition 0.5 on each side of the respective mode. 
    * Cost criteria use mostly cardinal scales (3/4), whereas benefit criteria use mostly ordinal scales (2/3). 
    * The sum of weights of the cost criteria by default equals the sum weights of the benefit criteria: weighDistribution = 'equiobjectives'. 
    * On cardinal criteria, both of cost or of benefit type, we observe following constant preference discrimination quantiles: 5\% indifferent situations, 90\% strict preference situations, and 5\% considerable performance differences. 

*Parameters*:
    * If *numberOfActions* is *None*, a uniform random number between 10 and 31 of cheap, neutral or advantageous actions (equal 1/3 probability each type) actions is instantiated, otherwise a minimal integer greater than 5 is required
    * If *numberOfCriteria* is *None*, a uniform random number between 5 and 21 of cost or benefit criteria (1/3 respectively 2/3 probability) is instantiated, otherwise a poitive integer is required
    * *weightDistribution* := {'equiobjectives'|'fixed'|'random'|'equisignificant' (default = 'equisignificant')}
    * Default *weightScale* for 'random' weightDistribution is 1 - numberOfCriteria
    * All *cardinal* criteria are evaluated with decimals between 0.0 and 100.0 whereas *ordinal* criteria are evaluated with integers between 0 and 10
    * *commonPercentiles* := {'ind':5, 'pref':10, 'veto':95} (default) are expressed in percents (reversed for vetoes) and only concern cardinal criteria.
    * *missingDataProbability* := 0 <= float <= 1.0 ; probability of missing performance evaluation on a criterion for an alternative (default 0.025).
    * NA := <Decimal> (default = -999); missing data symbol. 

.. warning::

    Minimal number of decision actions required is 6 ! 

Example Python session

.. code-block:: pycon
   :name: randomCBPerformanceTableau
   :caption: Generating a random Cost-Benefit performance tableau
   :linenos:
   :emphasize-lines: 13,16,20,23,27

   >>> from randomPerfTabs import RandomCBPerformanceTableau
   >>> t = RandomCBPerformanceTableau(
   ...       numberOfActions=7,
   ...       numberOfCriteria=5,
   ...       weightDistribution='equiobjectives',
   ...       commonPercentiles={'ind':0.05,'pref':0.10,'veto':0.95},
   ...       seed=100)

   >>> t.showActions()
    *----- show decision action --------------*
    key:  a1
      short name: a1c
      name:       random cheap decision action
    key:  a2
      short name: a2n
      name:       random neutral decision action
    ...
    key:  a7a
      short name: a7
      name:       random advantageous decision action
   >>> t.showCriteria()
    *----  criteria -----*
    c1 random cardinal cost criterion
     Preference direction: min
     Scale = (0.00, 100.00)
     Weight = 0.167 
     Threshold ind : 2.33 + 0.00x ; percentile: 4.76
     Threshold pref : 4.46 + 0.00x ; percentile: 14.29
     Threshold veto : 64.23 + 0.00x ; percentile: 95.24
    c2 'random cardinal cost criterion'
    ...
    c3 'random cardinal cost criterion'
    ...
    b1 random ordinal benefit criterion
     Preference direction: max
     Scale = (0.00, 10.00)
     Weight = 0.250 
    b2 random cardinal benefit criterion
    ... 

In the example above, we may notice the three types of decision actions (:numref:`randomCBPerformanceTableau` Lines 10-20), as well as the two types (Lines 22-32) of criteria with either an **ordinal** or a **cardinal** performance measuring scale. In the latter case, by default about 5% of the random performance differences will be below the **indifference** and 10% below the **preference discriminating threshold**. About 5% will be considered as **considerably large**. More statistics about the generated performances is available as follows.

.. code-block:: pycon
   :linenos:

   >>> t.showStatistics()
    *-------- Performance tableau summary statistics -------*
    Instance name      : randomCBperftab
    #Actions           : 7
    #Criteria          : 5
     Criterion name       : b1
       Criterion weight     : 3
       criterion scale    : 0.00 - 10.00
       missing evaluations : 0
       mean evaluation       : 4.43
       standard deviation    : 2.50
       maximal evaluation    : 9.00
       quantile Q3 (x_75)    : 7.50
       median evaluation     : 4.00
       quantile Q1 (x_25)    : 2.75
       minimal evaluation    : 2.00
       mean absolute difference      : 2.69
       standard difference deviation : 3.53
      ...
     Criterion name       : c1
       Criterion weight     : 2
       criterion scale      : -100.00 - 0.00
       missing evaluations : 0
       mean evaluation       : -54.18
       standard deviation    :  24.82
       maximal evaluation    :   0.00
       quantile Q3 (x_75)    : -25.36
       median evaluation     : -48.33
       quantile Q1 (x_25)    : -77.81
       minimal evaluation    : -81.69
       mean absolute difference      : 27.62
       standard difference deviation : 35.11
      ...

A *Copeland* ranked colored heatmap with 5 color levels is also provided.
    
>>> t.showHTMLPerformanceHeatmap(colorLevels=5,Correlations=True,
...                              rankingRule='Copeland')

.. figure:: randomCBHeatmap.png
   :width: 350 px
   :align: center

   Ranked heatmap of a random Cost-Benefit performance tableau
   
Such a performance tableau may be stored and re-accessed as follows.

.. code-block:: pycon
   :linenos:

   >>> t.save('temp')
    *----- saving performance tableau in XMCDA 2.0 format  -------------*
    File: temp.py saved !
   >>> from perfTabs import PerformanceTableau
   >>> t = PerformanceTableau('temp')

If needed --for instance in an R session-- a CSV version of the performance tableau may be created as follows.

.. code-block:: pycon
   :linenos:

   >>> t.saveCSV('temp')
    * --- Storing performance tableau in CSV format in file temp.csv

Back to :ref:`Content Table <Tutorial-label>`

.. _Three-Objectives-Performance-Tableau-label:

Random three objectives performance tableaux
````````````````````````````````````````````

We provide the :py:class:`~randomPerfTabs.Random3ObjectivesPerformanceTableau` class for generating random performance tableaux concerning potential public policies evaluated with respect to three preferential decision objectives taking respectively into account *economical*, *societal* as well as *environmental* aspects.

Each public policy is qualified randomly as performing **weak** (-), **fair** (~) or **good** (+) on each of the three objectives. 

Generator directives are the following:

    * numberOfActions = 20 (default),
    * numberOfCriteria = 13 (default),
    * weightDistribution = 'equiobjectives' (default) | 'random' | 'equisignificant', 
    * weightScale = (1,numberOfCriteria): only used when random criterion weights are requested,
    * integerWeights = True (default): False gives normalized rational weights, 
    * commonScale = (0.0,100.0),
    * commonThresholds = [(5.0,0.0),(10.0,0.0),(60.0,0.0)]: Performance discrimination thresholds may be set for 'ind', 'pref' and 'veto',  
    * commonMode = ['triangular','variable',0.5]: random number generators of various other types ('uniform','beta') are available,
    * valueDigits = 2 (default): evaluations are encoded as Decimals,
    * missingDataProbability = 0.05 (default): random insertion of missing values with given probability,  
    * NA := <Decimal> (default = -999); missing data symbol. 
    * seed= None. 

.. note::

    If the mode of the **triangular** distribution is set to '*variable*',
    three modes at 0.3 (-), 0.5 (~), respectively 0.7 (+) of the common scale span are set at random for each coalition and action.
    
.. warning::

    Minimal number of decision actions required is 3 ! 

Example Python session

.. code-block:: pycon
   :name: random3ObjectivesPerformanceTableau
   :caption: Generating a random 3 Objectives performance tableau
   :linenos:
   :emphasize-lines: 10,16,23

   >>> from randomPerfTabs import Random3ObjectivesPerformanceTableau
   >>> t = Random3ObjectivesPerformanceTableau(
   ...              numberOfActions=31,
   ...              numberOfCriteria=13,
   ...              weightDistribution='equiobjectives',
   ...              seed=120)

   >>> t.showObjectives()
    *------ show objectives -------"
    Eco: Economical aspect
       ec04 criterion of objective Eco 20
       ec05 criterion of objective Eco 20
       ec08 criterion of objective Eco 20
       ec11 criterion of objective Eco 20
      Total weight: 80.00 (4 criteria)
    Soc: Societal aspect
       so06 criterion of objective Soc 16
       so07 criterion of objective Soc 16
       so09 criterion of objective Soc 16
       s010 criterion of objective Soc 16
       s013 criterion of objective Soc 16
      Total weight: 80.00 (5 criteria)
    Env: Environmental aspect
       en01 criterion of objective Env 20
       en02 criterion of objective Env 20
       en03 criterion of objective Env 20
       en12 criterion of objective Env 20
      Total weight: 80.00 (4 criteria)

In :numref:`random3ObjectivesPerformanceTableau` above, we notice that 5 *equisignificant* criteria (g06, g07, g09, g10, g13) evaluate for instance the performance of the public policies from a **societal** point of view (Lines 16-22). 4 *equisignificant* criteria do the same from an **economical** (Lines 10-15), respectively an **environmental** point of view (Lines 23-28). The *equiobjectives* directive results hence in a balanced total weight (80.00) for each decision objective. 

.. code-block:: pycon
   :linenos:

   >>> t.showActions()
    key:  p01
      name:       random public policy Eco+ Soc- Env+
      profile:    {'Eco': 'good', 'Soc': 'weak', 'Env': 'good'}
    key:  p02
    ...
    key:  p26
      name:       random public policy Eco+ Soc+ Env-
      profile:    {'Eco': 'good', 'Soc': 'good', 'Env': 'weak'}
    ...
    key:  p30
      name:       random public policy Eco- Soc- Env-
      profile:    {'Eco': 'weak', 'Soc': 'weak', 'Env': 'weak'}
    ...

Variable triangular modes (0.3, 0.5 or 0.7 of the span of the measure scale) for each objective result in different performance status for each public policy with respect to the three objectives. Policy *p01*, for instance, will probably show *good* performances wrt the *economical*  and environmental aspects, and *weak* performances wrt the *societal* aspect.

For testing purposes we provide a special :py:class:`~perfTabs.PartialPerformanceTableau` class for extracting a **partial performance tableau** from a given tableau instance. In the example blow, we may construct the partial performance tableaux corresponding to each one of the three decision objectives.

.. code-block:: pycon
   :linenos:

   >>> from perfTabs import PartialPerformanceTableau
   >>> teco = PartialPerformanceTableau(t,criteriaSubset=\
   ...                           t.objectives['Eco']['criteria'])

   >>> tsoc = PartialPerformanceTableau(t,criteriaSubset=\
   ...                           t.objectives['Soc']['criteria'])

   >>> tenv = PartialPerformanceTableau(t,criteriaSubset=\
   ...                           t.objectives['Env']['criteria'])

One may thus compute a partial bipolar-valued outranking digraph for each individual objective.

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> geco = BipolarOutrankingDigraph(teco)
   >>> gsoc = BipolarOutrankingDigraph(tsoc)
   >>> genv = BipolarOutrankingDigraph(tenv)

The three partial digraphs: *geco*, *gsoc* and *genv*,  hence model the preferences represented in each one of the partial performance tableaux. And, we may aggregate these three outranking digraphs with an epistemic fusion operator.

.. code-block:: pycon
   :linenos:

   >>> from digraphs import FusionLDigraph
   >>> gfus = FusionLDigraph([geco,gsoc,genv])
   >>> gfus.strongComponents()
    {frozenset({'p30'}), 
     frozenset({'p10', 'p03', 'p19', 'p08', 'p07', 'p04', 'p21', 'p20', 
                'p13', 'p23', 'p16', 'p12', 'p24', 'p02', 'p31', 'p29', 
                'p05', 'p09', 'p28', 'p25', 'p17', 'p14', 'p15', 'p06', 
                'p01', 'p27', 'p11', 'p18', 'p22'}), 
     frozenset({'p26'})}
   >>> from digraphs import StrongComponentsCollapsedDigraph
   >>> scc = StrongComponentsCollapsedDigraph(gfus)
   >>> scc.showActions()
    *----- show digraphs actions --------------*
    key:  frozenset({'p30'})
      short name: Scc_1
      name:       _p30_
      comment:    collapsed strong component
    key:  frozenset({'p10', 'p03', 'p19', 'p08', 'p07', 'p04', 'p21', 'p20', 'p13', 
                     'p23', 'p16', 'p12', 'p24', 'p02', 'p31', 'p29', 'p05', 'p09', 'p28', 'p25', 
                     'p17', 'p14', 'p15', 'p06', 'p01', 'p27', 'p11', 'p18', 'p22'})
      short name: Scc_2
      name:       _p10_p03_p19_p08_p07_p04_p21_p20_p13_p23_p16_p12_p24_p02_p31_\
                   p29_p05_p09_p28_p25_p17_p14_p15_p06_p01_p27_p11_p18_p22_
      comment:    collapsed strong component
    key:  frozenset({'p26'})
      short name: Scc_3
      name:       _p26_
      comment:    collapsed strong component

A graphviz drawing illustrates the apparent preferential links between the strong components.

.. code-block:: pycon
   :linenos:

   >>> scc.exportGraphViz('scFusionObjectives')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to scFusionObjectives.dot
    dot -Grankdir=BT -Tpng scFusionObjectives.dot -o scFusionObjectives.png

.. figure:: sccFusionObjectives.png
   :width: 300 px
   :align: center

   Strong components digraph
	   
Public policy *p26* (Eco+ Soc+ Env-) appears dominating the other policies, whereas policy *p30* (Eco- Soc- Env-) appears to be dominated by all the others.

Random academic performance tableaux
````````````````````````````````````

The :py:class:`~randomPerfTabs.RandomAcademicPerformanceTableau` class generates temporary performance tableaux with random grades for a given number of students in different courses (see Lecture 4: *Grading*, Algorithmic decision Theory Course http://hdl.handle.net/10993/37933)
    
*Parameters*:

    * number of students,
    * number of courses,
    * weightDistribution := 'equisignificant' | 'random' (default)
    * weightScale := (1, 1 | numberOfCourses (default when random))
    * IntegerWeights := Boolean (True = default)
    * commonScale := (0,20) (default)
    * ndigits := 0
    * WithTypes := Boolean (False = default)
    * commonMode := ('triangular',xm=14,r=0.25) (default)
    * commonThresholds := {'ind':(0,0), 'pref':(1,0)} (default)
    * missingDataProbability := 0.0 (default)
    * NA := <Decimal> (default = -999); missing data symbol. 
        
When parameter *WithTypes* is set to *True*, the students are randomly allocated to one of the four categories: *weak* (1/6), *fair* (1/3), *good* (1/3), and *excellent* (1/3), in the bracketed proportions. In a default 0-20 grading range, the random range of a weak student is 0-10, of a fair student 4-16, of a good student 8-20, and of an excellent student 12-20. The random grading generator follows in this case a double triangular probablity law with *mode* (*xm*) equal to the middle of the random range and *median repartition* (*r* = 0.5) of probability each side of the mode.

.. code-block:: pycon
   :name: academicPerformanceTableau
   :caption: Generating a random academic performance tableau	  
   :linenos:

   >>> from randomPerfTabs import RandomAcademicPerformanceTableau
   >>> t = RandomAcademicPerformanceTableau(
   ...           numberOfStudents=11,
   ...           numberOfCourses=7, missingDataProbability=0.03,
   ...           WithTypes=True, seed=100)

   >>> t
    *------- PerformanceTableau instance description ------*
    Instance class   : RandomAcademicPerformanceTableau
    Seed             : 100
    Instance name    : randstudPerf
    # Actions        : 11
    # Criteria       : 7
    Attributes       : ['randomSeed', 'name', 'actions',
                        'criteria', 'evaluation', 'weightPreorder']
   >>> t.showPerformanceTableau()
    *----  performance tableau -----*
     Courses |   'm1'  'm2'  'm3'  'm4'  'm5'  'm6'  'm7' 
       ECTS  |    2     1     3     4     1     1     5    
    ---------|------------------------------------------
      's01f' |    12    13    15    08    16    06    15   
      's02g' |    10    15    20    11    14    15    18   
      's03g' |    14    12    19    11    15    13    11   
      's04f' |    13    15    12    13    13    10    06   
      's05e' |    12    14    13    16    15    12    16   
      's06g' |    17    13    10    14    NA    15    13   
      's07e' |    12    12    12    18    NA    13    17   
      's08f' |    14    12    09    13    13    15    12   
      's09g' |    19    14    15    13    09    13    16   
      's10g' |    10    12    14    17    12    16    09   
      's11w' |    10    10    NA    10    10    NA    08
   >>> t.weightPreorder
    [['m2', 'm5', 'm6'], ['m1'], ['m3'], ['m4'], ['m7']]


The example tableau, generated for instance above with *missingDataProbability* = 0.03, *WithTypes* = True and *seed* = 100 (see :numref:`academicPerformanceTableau` Lines 2-5), results in a set of two excellent (*s05*, *s07*), five good (*s02*, *s03*, *s06*, *s09*, *s10*), three fair (*s01*, *s04*, *s08*) and one weak (*s11*) student performances. Notice that six students get a grade below the course validating threshold 10 and we observe four missing grades (NA), two in course *m5* and one in course *m3* and course *m6* (see Lines 21-31).

We may show a statistical summary of the students' grades obtained in the heighest weighted course, namely *m7*, followed by a performance heatmap browser view showing a global ranking of the students' performances from best to weakest.

.. code-block:: pycon
   :name: academicStatistics
   :caption: Student performance summary statistics per course	  
   :linenos:
    
   >>> t.showCourseStatistics('m7')
    *----- Summary performance statistics ------*
     Course name    : g7
     Course weight  : 5
     # Students     : 11
     grading scale  : 0.00 - 20.00
     # missing evaluations : 0
     mean evaluation       : 12.82
     standard deviation    : 3.79
     maximal evaluation    : 18.00
     quantile Q3 (x_75)    : 16.25
     median evaluation     : 14.00
     quantile Q1 (x_25)    : 10.50
     minimal evaluation    : 6.00
     mean absolute difference      : 4.30
     standard difference deviation : 5.35
   >>> t.showHTMLPerformanceHeatmap(colorLevels=5,
   ...                  pageTitle='Ranking the students')

.. figure:: rankingStudents.png
   :name: rankingStudents
   :width: 400 px
   :align: center

   Ranking the students with a performance heatmap view

The ranking shown here in :numref:`rankingStudents` is produced with the default :ref:`NetFlows ranking rule <NetFlows-Ranking-label>`. With a mean marginal correlation of +0.361 (see :numref:`rankingQuality` Lines 17-) associated with a low standard deviation (0.248), the result represents a rather *fair weighted consensus* made between the individual courses' marginal rankings.

.. code-block:: pycon
   :name: rankingQuality
   :caption: Consensus quality of the students's ranking 	  
   :linenos:

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> g = BipolarOutrankingDigraph(t)
   >>> t.showRankingConsensusQuality(g.computeNetFlowsRanking())
    Consensus quality of ranking:
     ['s07', 's02', 's09', 's05', 's06', 's03', 's10',
      's01', 's08', 's04', 's11']
    criterion (weight): correlation
    -------------------------------
     m7 (0.294): +0.727
     m4 (0.235): +0.309
     m2 (0.059): +0.291
     m3 (0.176): +0.200
     m1 (0.118): +0.109
     m6 (0.059): +0.091
     m5 (0.059): +0.073
    Summary:
     Weighted mean marginal correlation (a): +0.361
     Standard deviation (b)                : +0.248
     Ranking fairness (a)-(b)              : +0.113


Random linearly ranked performance tableaux
```````````````````````````````````````````

Finally, we provide the :py:class:`~randomPerfTabs.RandomRankPerformanceTableau` class for generating multiple criteria ranked performance tableaux, i.e. on each criterion, all decision action's evaluations appear linearly ordered without ties.

This type of random performance tableau is matching the :py:class:`~votingProfiles.RandomLinearVotingProfile` class provided by the :py:mod:`votingProfiles` module.  
        
*Parameters*:
    * number of actions,
    * number of performance criteria,
    * weightDistribution := 'equisignificant' | 'random' (default, see `above <tutorial.html#the-randomperformancetableau-generator>`_,)
    * weightScale := (1, 1 | numberOfCriteria (default when random)).
    * integerWeights := Boolean (True = default) 
    * commonThresholds (default) := {
      
        | 'ind':(0,0),
        | 'pref':(1,0),
        | 'veto':(numberOfActions,0)
        | } (default) 

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _Ranking-Tutorial-label:

Linearly ranking with multiple incommensurable criteria
-------------------------------------------------------
   
.. contents:: 
	:depth: 2
	:local:

The ranking problem
```````````````````

We need to rank without ties a set *X* of items (usually decision alternatives) that are evaluated on multiple incommensurable performance criteria; yet, for which we may know their pairwise bipolar-valued *strict outranking* characteristics, i.e. :math:`r(x\, \succnsim \, y)` for all *x*, *y* in *X* (see :ref:`CoDual-Digraph-label` and [BIS-2013]_).

Let us consider a didactic outranking digraph *g* generated from a random :ref:`Cost-Benefit performance tableau <Cost-Benefit-Performance-Tableau-label>` concerning 9 decision alternatives evaluated on 13 performance criteria. We may compute the corresponding *strict outranking digraph* with a :ref:`codual transform <Codual-Transform-label>` as follows.

.. code-block:: pycon
   :name: strictOutranking
   :caption: Random bipolar-valued strict outranking relation characteristics
   :linenos:

   >>> from outrankingDigraphs import *
   >>> t = RandomCBPerformanceTableau(numberOfActions=9,
   ...                       numberOfCriteria=13,seed=200)
   
   >>> g = BipolarOutrankingDigraph(t,Normalized=True)
   >>> gcd = ~(-g) # codual digraph
   >>> gcd.showRelationTable(ReflexiveTerms=False)
    * ---- Relation Table -----
    r(>) |  'a1'  'a2'  'a3'  'a4'  'a5'  'a6'  'a7'  'a8'  'a9'   
    -----|------------------------------------------------------
    'a1' |    -   0.00 +0.10 -1.00 -0.13 -0.57 -0.23 +0.10 +0.00  
    'a2' | -1.00   -    0.00 +0.00 -0.37 -0.42 -0.28 -0.32 -0.12  
    'a3' | -0.10  0.00   -   -0.17 -0.35 -0.30 -0.17 -0.17 +0.00  
    'a4' |  0.00  0.00 -0.42   -   -0.40 -0.20 -0.60 -0.27 -0.30  
    'a5' | +0.13 +0.22 +0.10 +0.40   -   +0.03 +0.40 -0.03 -0.07  
    'a6' | -0.07 -0.22 +0.20 +0.20 -0.37   -   +0.10 -0.03 -0.07  
    'a7' | -0.20 +0.28 -0.03 -0.07 -0.40 -0.10   -   +0.27 +1.00  
    'a8' | -0.10 -0.02 -0.23 -0.13 -0.37 +0.03 -0.27   -   +0.03  
    'a9' |  0.00 +0.12 -1.00 -0.13 -0.03 -0.03 -1.00 -0.03   -   

Some ranking rules will work on the associated **Condorcet Digraph**, i.e. the corresponding *strict median cut* polarised digraph.

.. code-block:: pycon
   :name: polarisedAStrictOutranking
   :caption: Median cut polarised strict outranking relation characteristics
   :linenos:

   >>> ccd = PolarisedOutrankingDigraph(gcd,
   ...                  level=g.valuationdomain['med'],
   ...                  KeepValues=False,StrictCut=True)
   >>> ccd.recodeValuation(ndigits=0)
   >>> ccd.showRelationTable(ReflexiveTerms=False)
    *---- Relation Table -----
     r(>)_med | 'a1' 'a2' 'a3' 'a4' 'a5' 'a6' 'a7' 'a8' 'a9'   
     ---------|---------------------------------------------
        'a1'  |   -    0   +1   -1   -1   -1   -1   +1    0  
        'a2'  |  -1    -   +0    0   -1   -1   -1   -1   -1  
        'a3'  |  -1    0    -   -1   -1   -1   -1   -1    0  
        'a4'  |   0    0   -1    -   -1   -1   -1   -1   -1  
        'a5'  |  +1   +1   +1   +1    -   +1   +1   -1   -1  
        'a6'  |  -1   -1   +1   +1   -1    -   +1   -1   -1  
        'a7'  |  -1   +1   -1   -1   -1   -1    -   +1   +1  
        'a8'  |  -1   -1   -1   -1   -1   +1   -1    -   +1  
        'a9'  |   0   +1   -1   -1   -1   -1   -1   -1    -   

Unfortunately, such crisp median-cut *Condorcet* digraphs, associated with a given strict outranking digraph, present only exceptionally a linear ordering. Usually, pairwise majority comparisons do not even render a *complete* or, at least, a *transitive* partial order. There may even frequently appear *cyclic* outranking situations (see the tutorial on :ref:`linear voting profiles <LinearVoting-tutorial-label>`).

To estimate how *difficult* this ranking problem here may be, we may have a look at the corresponding strict outranking digraph *graphviz* drawing ([1]_).

.. code-block:: pycon
   :linenos:

   >>> gcd.exportGraphViz('rankingTutorial')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to rankingTutorial.dot
    dot -Grankdir=BT -Tpng rankingTutorial.dot -o rankingTutorial.png

.. Figure:: rankingTutorial.png
   :name: rankingTutorial
   :width: 300 px
   :align: center

   The *strict outranking* digraph	   

The strict outranking relation  :math:`\succnsim` shown here is apparently *not transitive*: for instance, alternative *a8* outranks alternative *a6* and alternative *a6* outranks *a4*, however *a8* does not outrank *a4* (see :numref:`rankingTutorial`). We may compute the transitivity degree of the outranking digraph, i.e. the ratio of the difference between the number of outranking arcs and the number of transitive arcs over the difference of the number of arcs of the transitive closure minus the transitive arcs of the digraph *gcd*.

   >>> gcd.computeTransitivityDegree(Comments=True)
    Transitivity degree of graph <codual_rel_randomCBperftab>
     #triples x>y>z: 78, #closed: 38, #open: 40
     #closed/#triples =  0.487
    
With only 49% of the required transitive triples, the strict outranking relation here is hence very far from being transitive; a serious problem when a linear ordering of the decision alternatives is looked for. Let us furthermore see if there are any cyclic outrankings.
    
.. code-block:: pycon
   :linenos:

   >>> gcd.computeChordlessCircuits()
   >>> gcd.showChordlessCircuits()
    1 circuit(s).
    *---- Chordless circuits ----*    
    1: ['a6', 'a7', 'a8'] , credibility : 0.033

There is one chordless circuit detected in the given strict outranking digraph *gcd*, namely *a6* outranks *a7*, the latter outranks *a8*, and *a8* outranks again *a6* (see :numref:`rankingTutorial`). Any potential linear ordering of these three alternatives will, in fact, always contradict somehow the given outranking relation.

Now, several heuristic ranking rules have been proposed for constructing a linear ordering which is closest in some specific sense to a given outranking relation. The Digraph3 resources provide some of the most common of these ranking rules, like *Copeland*'s, *Kemeny*'s, *Slater*'s, *Kohler*'s, *Arrow-Raynaud*'s or *Tideman*'s ranking rule. Recently, new *Bachet* ranking rules have been added.

.. _Copeland-Ranking-label:

The *Copeland* ranking
``````````````````````

*Copeland*'s rule, the most intuitive one as it balances the outdegrees --the number of *outranking* situations-- against the indegrees --the number of *outranked* situations, of the *median cut* polarised strict outranking digraph *ccd*. The rule computes for each alternative *x* a score resulting from the sum of the differences between the polarised **strict outranking** characteristics :math:`r(x\, \succnsim \,y)_{>0}` and the polarised **strict outranked** characteristics :math:`r(y\, \succnsim \, x)_{>0}`  for all alternatives *y* different from *x*. The set of alternatives is eventually ranked in decreasing order of these *Copeland* scores; ties, the case given, being resolved by a lexicographical rule. 

.. code-block:: pycon
   :name: CopelandRanking
   :caption: Computing a *Copeland* Ranking
   :emphasize-lines: 2,4-12,14
   :linenos:

   >>> from linearOrders import CopelandRanking
   >>> cop = CopelandRanking(gcd,Comments=True)
    Copeland decreasing scores
     a5 : 12
     a1 : 2
     a6 : 2
     a7 : 2
     a8 : 0
     a4 : -3
     a9 : -3
     a3 : -5
     a2 : -7
    Copeland Ranking:
    ['a5', 'a1', 'a6', 'a7', 'a8', 'a4', 'a9', 'a3', 'a2']

Alternative *a5* obtains here the best *Copeland* score (+12), followed by alternatives *a1*, *a6* and *a7* with same score (+2); following the lexicographic rule, *a1* is hence ranked before *a6* and *a6* before *a7*. Same situation is observed for *a4* and *a9* with a score of -3 (see :numref:`CopelandRanking` Lines 4-12 and 14).

*Copeland*'s ranking rule appears in fact **invariant** under the :ref:`codual transform <Codual-Transform-label>` and renders a same linear order indifferently from digraphs *g* or *gcd* . The *Copeland* rule is furthermore **Condorcet consistent**, i.e. when the strict outranking relation models a *transitive* relation, this relation is preserved in the *Copeland* ranking result.

The *Copeland* ranking result (see :numref:`CopelandRanking` Line 14) is rather correlated (+0.463) with the given pairwise outranking relation in the ordinal *Kendall* sense (see :numref:`CopelandCorrelationIndexes`).

.. code-block:: pycon
   :name: CopelandCorrelationIndexes
   :caption: Checking the quality of the *Copeland* Ranking
   :emphasize-lines: 4-6
   :linenos:

   >>> corr = g.computeRankingCorrelation(cop.copelandRanking)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation : +0.463
     Valued equivalalence      : +0.107
     Epistemic determination   :  0.230

With an epistemic determination level of 0.230, the *extended Kendall tau* index (see [BIS-2012]_) is in fact computed on 61.5% (100.0 x (1.0 + 0.23)/2) of the pairwise strict outranking comparisons. Furthermore, the bipolar-valued *relational equivalence* characteristics between the strict outranking relation and the *Copeland* ranking equals +0.107, i.e. a *majority* of 55.35% of the criteria significance supports the relational equivalence between the given strict outranking relation and the corresponding *Copeland* ranking [59]_.

The *Copeland* scores deliver actually only a unique *weak ranking*, i.e. a ranking with potential ties. This weak ranking may be constructed with the :py:class:`transitiveDigraphs.WeakCopelandOrder` class.

.. code-block:: pycon
   :name: weakCopelandRanking
   :caption: Computing a weak *Copeland* ranking
   :emphasize-lines: 6,8
   :linenos:

   >>> from transitiveDigraphs import WeakCopelandOrder
   >>> wcop = WeakCopelandOrder(g)
   >>> wcop.showRankingByChoosing()
    Ranking by Choosing and Rejecting
     1st ranked ['a5']
       2nd ranked ['a1', 'a6', 'a7']
	 3rd ranked ['a8']
	 3rd last ranked ['a4', 'a9']
       2nd last ranked ['a3']
     1st last ranked ['a2']

We recover in :numref:`weakCopelandRanking` Lines 6 and 8 above, the ranking with ties delivered by the *Copeland* scores (see :numref:`CopelandRanking`). We may draw its corresponding *Hasse* diagram (see :numref:`weakCopelandRankingDrawing`).

.. code-block:: pycon
   :name: weakCopelandRankingDrawing
   :caption: Drawing a weak *Copeland* ranking
   :linenos:

   >>> wcop.exportGraphViz(fileName='weakCopelandRanking')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to weakCopelandRanking.dot
    0 subgraph { rank = same; a5; }
    1 subgraph { rank = same; a1; a7; a6; }
    2 subgraph { rank = same; a8; }
    3 subgraph { rank = same; a4; a9}
    4 subgraph { rank = same; a3; }
    5 subgraph { rank = same; a2; }
    dot -Grankdir=TB -Tpng weakCopelandRanking.dot\
        -o weakCopelandRanking.png

.. Figure:: weakCopelandRanking.png
   :name: weakRankingDrawing
   :width: 200 px
   :align: center

   A weak Copeland ranking 	   

A similar ranking-by-scoring rule is provided by the :py:class:`~linearOrders.BachetRanking` class.	

The polarised *Bachet* ranking
``````````````````````````````
*Bachet* numbers --bipolar-valued {-1,0,+1} base 3 encoded integers, provided by the :py:class:`~bachetNumbers.BachetInteger` class and instantiated by the row vectors and the column vectors --both without reflexive terms-- of the strict outranking digraph's polarised relation table, model in fact per decision action respectively an **outrankingness** and a **negated outrankedness** ranking fitness score similar to the previous *Copeland* ranking scores (see the advanced topic on :ref:`a new ranking rule based on bipolar-valued base 3 Bachet numbers <Bachet-Tutorial-label>` ).

Now, *Bachet* numbers are formulated in a positional numbering system and the integer values of the *Bachet* ranking scores therefore depend on the actual ordering of the outranking digraph's *actions* dictionary. The polarised :py:class:`~linearOrders.BachetRanking` rule is nevertheless **Condorcet consistent**, ie. when the outranking digraph models a transitive relation, this relation will be preserved by the polarised *BachetRanking* ranking scores. However, unlike the *Copeland* rule, the rule is **not invariant** under the **codual** transform [62]_.

Here, as we have seen above, the given digraph's transitivity degree is only 0.487. To reduce the dependency on the given initial ordering of the *actions* dictionary, we compute below *Bachet* ranking results for the permutation and their reversed ordering of its 40 intransitive triples (see :numref:`BachetRanking` Line 2) and keep the one ranking that is best correlated with the given outranking digraph (see :ref:`BachetRanking-rule-label`). 

.. code-block:: pycon
   :name: BachetRanking
   :caption: Computing a *Bachet* ranking
   :emphasize-lines: 2,16,20
   :linenos:

   >>> from linearOrders import BachetRanking
   >>> ba = BachetRanking(g,Polarised=True,sampleSize=40)
   >>> ba.showScores()
    Bachet scores in descending order
     action 	 score
      a5 	 +5084
      a6 	 +4478
      a7 	 +3954
      a3 	   +79
      a4 	   +75
      a1 	   -22
      a8 	 -3240
      a9 	 -4411
      a2 	 -6081
   >>> ba.bachetRanking
    ['a5', 'a6', 'a7', 'a3', 'a4', 'a1', 'a8', 'a9', 'a2']
   >>> corr = g.computeRankingCorrelation(ba.bachetRanking)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.767
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.177

In :numref:`BachetRanking` Line 20 above, we may observe that the *Bachet* scores lead eventually to a ranking result that is much better correlated  with the given outranking relation than the previous *Copeland* ranking (+0.767 versus +0.463).

A heatmap view on the performance tableau illustrates the actual quality of this *Bachet* ranking result.

.. code-block:: pycon
   :linenos:

   >>> g.showHTMLPerformanceHeatmap(Correlations=True,
   ...                              colorLevels=7,
   ...                              actionsList=ba.bachetRanking)

.. Figure:: bachetHeatmapT.png
   :name: bachetHeatmapT
   :width: 500 px
   :align: center

   *Bachet* rule ranked heatmap view on the performance records 	   

In :numref:`bachetHeatmapT` we may notice that action *a5*, with all grades above the third 7-tile (> 42.86%), appears convincingly first-ranked. Similarly, with six grades in the two lowest 7-tiled classes (< 28.57%), action *a2* appears last-ranked. Most significant in this ranking appear to be the *Benefit* criteria *b09*, *b04* , *b01*, *c01* and *b08* with a correlation > +0.20, whereas *Costs* criteria *c03* and *b05* appear somehow in contradiction (< -0.20 ) with the proposed *Bachet* ranking. Action *a7*, with only three weak grades, is not first-ranked because of the fact that on all three *Costs* criteria and on the *Benefit* criterion *b08*, i.e on a majority (33/60) of criteria significance, action *a7* is positively outranked by actions *a6* and *a5*. Notice also the highly contrasted performance record of action *a1* with three grades in the highest 7-tile (> 85.71%) and four grades in the lowest 7-tile (<14.29%). A similar contrasted situation is given for action *a3* with 7 grades in the two top 7-tiles (>71.43%) and four grades in the two lowest 7-tiles (<28.57%). The mean marginal correlation over all 13 criteria is slightly positive (+0.10). The standard deviation of the marginal correlations is a bit high (+0.198) so that the ranking may lack a bit of fairness (-0.096) [71]_.

Let us now consider a similar ranking rule, but working directly on the *bipolar-valued* outranking digraph.

.. _NetFlows-Ranking-label:

The *NetFlows* ranking
``````````````````````

A further valued version of the *Copeland* rule, called **NetFlows** rule, computes for each alternative *x* a *net flow* score,  i.e. the sum of the differences between the **strict outranking** characteristics :math:`r(x\, \succnsim \,y)` and the **strict outranked** characteristics :math:`r(y\, \succnsim \,x)` for all pairs of alternatives where *y* is different from *x*.
  
.. code-block:: pycon
   :name: NetFlowsRanking
   :caption: Computing a *NetFlows* ranking
   :emphasize-lines: 14,16
   :linenos:

   >>> from linearOrders import NetFlowsRanking
   >>> nf = NetFlowsRanking(gcd,Comments=True)
    Net Flows :
    a5 : 3.600
    a7 : 2.800
    a6 : 1.300
    a3 : 0.033
    a1 : -0.400
    a8 : -0.567
    a4 : -1.283
    a9 : -2.600
    a2 : -2.883
    NetFlows Ranking:
    ['a5', 'a7', 'a6', 'a3', 'a1', 'a8', 'a4', 'a9', 'a2']
   >>> cop.copelandRanking
    ['a5', 'a1', 'a6', 'a7', 'a8', 'a4', 'a9', 'a3', 'a2']

It is worthwhile noticing again that, similar to the *Copeland* ranking rule seen before, the *NetFlows* ranking rule is also **invariant** under the :ref:`codual transform <Codual-Transform-label>` and delivers again the same ranking result indifferently from digraphs *g* or *gcd* (see :numref:`NetFlowsRanking` Line 14). Yet, the *NetFlows* ranking rule, working directly with the bipolar characteristic values of the outranking relation is **not** necessarily **Condorcet consistent**. 

In our example here, the *NetFlows* scores deliver  a ranking *without ties* which is rather different from the one delivered by *Copeland*'s rule (see :numref:`NetFlowsRanking` Line 16). It may happen, however, that we obtain, as with the *Copeland* scores above, only a ranking result with ties, which may then be resolved again by following a lexicographic rule. In such cases, it is possible to construct again a *weak ranking* with the corresponding :py:class:`~transitiveDigraphs.WeakNetFlowsOrder` class.

The **NetFlows** ranking result appears to be better correlated (+0.638) with the given outranking relation than its crisp cousin, the *Copeland* ranking (see :numref:`CopelandCorrelationIndexes` Lines 4-6).

.. code-block:: pycon
   :name: NetFlowsCorrelationIndexes
   :caption: Checking the quality of the *NetFlows* Ranking
   :emphasize-lines: 4,6
   :linenos:
    
   >>> corr = gcd.computeOrdinalCorrelation(nf)
   >>> gcd.showCorrelation(corr)
    Correlation indexes:
     Extended Kendall tau       : +0.638
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.147

Indeed, the extended *Kendall* tau index of +0.638 leads to a bipolar-valued *relational equivalence* characteristics of +0.147, i.e. a *majority* of 57.35% of the criteria significance supports the relational equivalence between the given outranking digraphs *g* or *gcd*  and the corresponding *NetFlows* ranking. The lesser ranking performance of the previous *Copeland* rule stems in this example here essentially from the *weakness* of the actual *Copeland* ranking result and our subsequent *arbitrary* lexicographic resolution of the many ties given by the *Copeland* scores (see :numref:`weakRankingDrawing`).

.. _Valued-Bachet-Ranking-label:

The valued *Bachet* ranking
```````````````````````````

The polarised *Bachet* ranking rule only considers the crisp relational structure of the outranking digraph, ignoring the actual credibility of the individual outranking situations. The :py:class:`~linearOrders.BachetRanking` rule now provides the *Polarised=False* parameter for taking into account, like the *NetFlows* rule, the actual bipolar-valued characteristic determination of the outranking situations. The *Bachet* numbers making up the ranking scores are therefore instantiated from the rows and columns of the normalized relation instead of the polarised relation of the outranking digraph. 

.. code-block:: pycon
   :name: ValuedBachetRanking
   :caption: Computing a valued *Bachet* ranking
   :emphasize-lines: 2-3,17,21
   :linenos:

   >>> from linearOrders import BachetRanking
   >>> bav = BachetRanking(g,Polarised=False,sampleSize=40,
   ...                     Randomized=True,seed=11)
   >>> bav.showScores()
    Bachet scores in descending order
     action      score 
      a5 	 +1676
      a6 	 +1492
      a7 	  +712
      a3 	  +370
      a4 	   +74
      a8 	  -120
      a1 	  -269
      a2 	  -286
      a9 	 -2071
   >>> bav.bachetRanking
    ['a5', 'a6', 'a7', 'a3', 'a4', 'a8', 'a1', 'a2', 'a9']
   >>> ba.bachetRanking
    ['a5', 'a6', 'a7', 'a3', 'a4', 'a1', 'a8', 'a9', 'a2']
   >>> corr = g.computeRankingCorrelation(bav.bachetRanking)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.715
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.165

With the *valued* version of the *Bachet* ranking rule we recover a similar ranking as the one obtained with the previous polarised version. We are randomly permuting the 40 intransitive triples (see :numref:`ValuedBachetRanking` Lines 2-3). This way we obtain a better correlated ranking result than with the simple *NetFlows* rule (+715 vs +0.638). The valued *BachetRanking* class result is, like the previous polarised *BachetRanking* class result **not** invariant under the **codual transform** [62]_ and, like the *NetFlows* rule  **not** necessarily **Condorcet consistent**. 

To appreciate now the actual ranking performances of the *ranking-by-scoring* rules seen so far, it is useful to consider *Kemeny*'s and *Slater*'s **optimal fitting** ranking rules.

Optimal *Kemeny* rankings
`````````````````````````

A **Kemeny** ranking is a linear ranking without ties which is *closest*, in the sense of the ordinal (Kendall) correlation index (see :ref:`the advanced topic on the bipolar-valued relational equivalence between bipolar-valued digraphs <OrdinalCorrelation-Tutorial-label>` [BIS-2012]_), to the given valued outranking digraphs *g* or *gcd*. This rule is also *invariant* under the *codual* transform, yet, not necessarily *Condorcet consistent*.

.. code-block:: pycon
   :name: KemenyRanking
   :caption: Computing a *Kemeny* ranking
   :linenos:

   >>> from linearOrders import KemenyRanking
   >>> ke = KemenyRanking(gcd,orderLimit=9) # default orderLimit is 7
   >>> ke.showRanking()
    ['a5', 'a6', 'a7', 'a3', 'a9', 'a4', 'a1', 'a8', 'a2']
   >>> corr = gcd.computeOrdinalCorrelation(ke)
   >>> gcd.showCorrelation(corr)
    Correlation indexes:
     Extended Kendall tau       : +0.779
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.179
    
So, **+0.779** represents the *highest possible* ordinal correlation any potential linear ranking can achieve with the given pairwise outranking digraph (see :numref:`KemenyRanking` Lines 7-10).

A *Kemeny* ranking may not be unique. In our example here, we obtain in fact two *Kemeny* rankings with a same **maximal** correlation of +0.779 (see [BIS-2012]_). 

.. code-block:: pycon
   :caption: Optimal *Kemeny* rankings
   :name: optimalKemeny
   :linenos:

   >>> ke.maximalRankings
    [['a5', 'a6', 'a7', 'a3', 'a8', 'a9', 'a4', 'a1', 'a2'],
     ['a5', 'a6', 'a7', 'a3', 'a9', 'a4', 'a1', 'a8', 'a2']]

We visualize the partial order defined by the :ref:`epistemic fusion <Epistemic-Fusion-label>` of both optimal *Kemeny* rankings by using the :py:class:`~transitiveDigraphs.RankingsFusionDigraph` class as follows.

.. code-block:: pycon
   :name: KemenyRankingsFusion
   :caption: Computing the epistemic fusion of all optimal *Kemeny* rankings
   :linenos:

   >>> from transitiveDigraphs import RankingsFusionDigraph
   >>> wke = RankingsFusionDigraph(ke,ke.maximalRankings)
   >>> wke.exportGraphViz(fileName='tutorialKemeny')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutorialKemeny.dot
    0 subgraph { rank = same; a5; }
    1 subgraph { rank = same; a6; }
    2 subgraph { rank = same; a7; }
    3 subgraph { rank = same; a3; }
    4 subgraph { rank = same; a9; a8; }
    5 subgraph { rank = same; a4; }
    6 subgraph { rank = same; a1; }
    7 subgraph { rank = same; a2; }
    dot -Grankdir=TB -Tpng tutorialKemeny.dot -o tutorialKemeny.png

.. Figure:: tutorialKemeny.png
   :name: tutorialKemeny
   :width: 175pt
   :align: center

   Disjunctive epistemic fusion of optimal *Kemeny* rankings	   

It is interesting to notice in :numref:`tutorialKemeny` and :numref:`optimalKemeny`, that both *Kemeny* rankings only differ in their respective positioning of alternative *a8*; either before or after alternatives *a9*, *a4* and *a1*.

To choose now a specific representative among all the potential rankings with maximal ordinal correlation index, we will choose, with the help of the :py:func:`~perfTabs.PerformanceTableau.showRankingConsensusQuality` method, the **most consensual** one.

.. code-block:: pycon
   :caption: Computing Consensus Quality of Rankings
   :name: consensualKemeny
   :linenos:
   :emphasize-lines: 20-22,42-44

   >>> g.showRankingConsensusQuality(ke.maximalRankings[0])
     Consensus quality of ranking:
      ['a5', 'a6', 'a7', 'a3', 'a8', 'a9', 'a4', 'a1', 'a2']
     criterion (weight): correlation
     -------------------------------
      b09 (0.050): +0.361
      b04 (0.050): +0.333
      b08 (0.050): +0.292
      b01 (0.050): +0.264
      c01 (0.167): +0.250
      b03 (0.050): +0.222
      b07 (0.050): +0.194
      b05 (0.050): +0.167
      c02 (0.167): +0.000
      b10 (0.050): +0.000
      b02 (0.050): -0.042
      b06 (0.050): -0.097
      c03 (0.167): -0.167
     Summary:
      Weighted mean marginal correlation (a): +0.099
      Standard deviation (b)                : +0.177
      Ranking fairness (a)-(b)              : -0.079
   >>> g.showRankingConsensusQuality(ke.maximalRankings[1])
     Consensus quality of ranking:
      ['a5', 'a6', 'a7', 'a3', 'a9', 'a4', 'a1', 'a8', 'a2']
     criterion (weight): correlation
     -------------------------------
      b09 (0.050): +0.306
      b08 (0.050): +0.236
      c01 (0.167): +0.194
      b07 (0.050): +0.194
      c02 (0.167): +0.167
      b04 (0.050): +0.167
      b03 (0.050): +0.167
      b01 (0.050): +0.153
      b05 (0.050): +0.056
      b02 (0.050): +0.014
      b06 (0.050): -0.042
      c03 (0.167): -0.111
      b10 (0.050): -0.111
     Summary:
      Weighted mean marginal correlation (a): +0.099
      Standard deviation (b)                : +0.132
      Ranking fairness (a)-(b)              : -0.033

Both Kemeny rankings show the same *weighted mean marginal correlation* (+0.099, see :numref:`consensualKemeny` Lines 19-22, 42-44) with all thirteen performance criteria. However, the second ranking shows a slightly lower *standard deviation* (+0.132 vs +0.177), resulting in a slightly **fairer** ranking result (-0.033 vs -0.079).

When several rankings with maximal correlation index are given, the :py:class:`~linearOrders.KemenyRanking` class constructor instantiates a **most consensual** one, i.e. a ranking with *highest* mean marginal correlation and, in case of ties, with *lowest* weighted standard deviation. Here we obtain ranking: ['a5', 'a6', 'a7', 'a3', 'a9', 'a4', 'a1', 'a8', 'a2'] (see :numref:`KemenyRanking` Line 4).

Let us now present the non-valued cousin of the optimal *Kemeny* rule.  

Optimal *Slater* rankings
`````````````````````````

The **Slater** ranking rule is identical to *Kemeny*'s but works, instead, on the *median cut polarised* digraph. *Slater*'s ranking rule is also *invariant* under the *codual* transform and delivers again indifferently on *g* or *gcd* the following results.

.. code-block:: pycon
   :name: SlaterRanking
   :caption: Computing a *Slater* ranking 
   :linenos:

   >>> from linearOrders import SlaterRanking
   >>> sl = SlaterRanking(gcd,orderLimit=9)
   >>> sl.slaterRanking
    ['a5', 'a6', 'a4', 'a1', 'a3', 'a7', 'a8', 'a9', 'a2']
   >>> corr = gcd.computeRankingCorrelation(sl.slaterRanking)
   >>> sl.showCorrelation(corr)
    Correlation indexes:
     Extended Kendall tau       : +0.676
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.156
   >>> len(sl.maximalRankings)
    7

We notice in :numref:`SlaterRanking` Line 7 that the first *Slater* ranking is a rather good fit (+0.676), slightly better apparently than the *NetFlows* ranking result (+638). However, there are in fact 7 such potentially optimal *Slater* rankings (see :numref:`SlaterRanking` Line 11). The corresponding :ref:`epistemic fusion <Epistemic-Fusion-label>` gives the following partial ordering.

.. code-block:: pycon
   :name: SlaterRankingsFusion
   :caption: Computing the epistemic disjunction of optimal *Slater* rankings 
   :linenos:

   >>> slw = RankingsFusionDigraph(sl,sl.maximalRankings)
   >>> slw.exportGraphViz(fileName='tutorialSlater')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutorialSlater.dot
    0 subgraph { rank = same; a5; }
    1 subgraph { rank = same; a6; }
    2 subgraph { rank = same; a7; a4; }
    3 subgraph { rank = same; a1; }
    4 subgraph { rank = same; a8; a3; }
    5 subgraph { rank = same; a9; }
    6 subgraph { rank = same; a2; }
    dot -Grankdir=TB -Tpng tutorialSlater.dot -o tutorialSlater.png

.. Figure:: tutorialSlater.png
    :name: tutorialSlater
    :width: 175pt
    :align: center

    Epistemic fusion of optimal *Slater* rankings
       
What precise ranking result should we hence adopt? With a complexity of :math:`O(n!)` where *n* is the order of the outranking digraph, *Kemeny*'s and *Slater*'s optimal ranking rules are computationally *difficult* problems and effective ranking results are only computable for small outranking digraphs (< 20 objects).

Efficient *ranking-by-scoring* heuristics, like the *Copeland* and the *NetFlows* rules with a complexity of :math:`O(n^2)` are therefore needed in practice.

Let us finally present two popular *ranking-by-choosing* strategies.

*Kohler*'s ranking-by-choosing rule
```````````````````````````````````

**Kohler**'s *ranking-by-choosing* rule can be formulated like this. 

At step *i* (*i* goes from 1 to *n*) do the following:

1. Compute for each row of the bipolar-valued *strict* outranking relation table (see :numref:`strictOutranking`) the smallest value;
2. Select the row where this minimum is maximal. Ties are resolved in lexicographic order;
3. Put the selected decision alternative at rank *i*;
4. Delete the corresponding row and column from the relation table and restart until the table is empty.
    
.. code-block:: pycon
   :name: KohlerRanking
   :caption: Computing a *Kohler* ranking 
   :linenos:

   >>> from linearOrders import KohlerRanking
   >>> kocd = KohlerRanking(gcd)
   >>> kocd.showRanking()
    ['a5', 'a7', 'a6', 'a3', 'a9', 'a8', 'a4', 'a1', 'a2']
   >>> corr = gcd.computeOrdinalCorrelation(kocd)
   >>> gcd.showCorrelation(corr)
    Correlation indexes:
     Extended Kendall tau       : +0.747
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.172

With this *min-max* lexicographic *ranking-by-choosing* strategy, we find a correlation result (+0.747) that is until now the nearest to an optimal *Kemeny* ranking (see :numref:`optimalKemeny`). Only two adjacent pairs: *[a6, a7]* and *[a8, a9]* are actually inverted here. Notice that *Kohler*'s ranking rule, contrary to the previously mentioned rules, is **not** *invariant* under the *codual* transform and requires to work on the *strict outranking* digraph *gcd* for a better correlation result.

.. code-block:: pycon
   :linenos:

   >>> ko = KohlerRanking(g)  
   >>> corr = g.computeOrdinalCorrelation(ko)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.483
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.111

But *Kohler*'s ranking has a *dual* version, the prudent **Arrow-Raynaud** *ordering-by-choosing* rule, where a corresponding *max-min* strategy, when used on the *non-strict* outranking digraph *g*, for ordering the from *last* to *first* produces a similar ranking result (see [LAM-2009]_, [DIA-2010]_).

Noticing that the *NetFlows* score of an alternative *x* represents in fact a bipolar-valued characteristic of the assertion '**alternative x is ranked first**', we may enhance *Kohler*'s or *Arrow-Raynaud*'s rules by replacing the *min-max*, respectively the *max-min*, strategy with an **iterated** maximal, respectively its *dual* minimal, *Netflows* score selection.

For a ranking (resp. an ordering) result, at step *i* (*i* goes from 1 to *n*) do the following:

1. Compute for each row of the bipolar-valued outranking relation table (see :numref:`strictOutranking`) the corresponding :ref:`net flow score <NetFlows-Ranking-label>` ;
2. Select the row where this score is maximal (resp. minimal); ties being resolved by lexicographic order;
3. Put the corresponding decision alternative at rank (resp. order) *i*;
4. Delete the corresponding row and column from the relation table and restart until the table is empty.

A first *advantage* is that the so modified *Kohler*'s and  *Arrow-Raynaud*'s rules become **invariant** under the *codual* transform. And we may get both the *ranking-by-choosing* as well as the *ordering-by-choosing* results with the :py:class:`~linearOrders.IteratedNetFlowsRanking` class constructor (see :numref:`iteratedNetFlowsRanking` Lines 12-13).

.. code-block:: pycon
   :name: iteratedNetFlowsRanking
   :caption: Ordering-by-choosing with iterated minimal *NetFlows* scores 
   :linenos:
   :emphasize-lines: 18,26

   >>> from linearOrders import IteratedNetFlowsRanking  
   >>> inf = IteratedNetFlowsRanking(g)
   >>> inf
    *------- Digraph instance description ------*
     Instance class      : IteratedNetFlowsRanking
     Instance name       : rel_randomCBperftab_ranked
     Digraph Order       : 9
     Digraph Size        : 36
     Valuation domain    : [-1.00;1.00]
     Determinateness (%) : 100.00
     Attributes          : ['valuedRanks', 'valuedOrdering',
                            'iteratedNetFlowsRanking',
			    'iteratedNetFlowsOrdering',
			    'name', 'actions', 'order',
			    'valuationdomain', 'relation',
			    'gamma', 'notGamma']
   >>> inf.iteratedNetFlowsOrdering
    ['a2', 'a9', 'a1', 'a4', 'a3', 'a8', 'a7', 'a6', 'a5']
   >>> corr = g.computeOrderCorrelation(inf.iteratedNetFlowsOrdering)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.751
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.173    
   >>> inf.iteratedNetFlowsRanking
    ['a5', 'a7', 'a6', 'a3', 'a4', 'a1', 'a8', 'a9', 'a2']
   >>> corr = g.computeRankingCorrelation(inf.iteratedNetFlowsRanking)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.743
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.171

The iterated *NetFlows* ranking and its *dual*, the iterated *NetFlows* ordering, do not usually deliver both the same result (:numref:`iteratedNetFlowsRanking` Lines 18 and 26). With our example outranking digraph *g* for instance, it is the *ordering-by-choosing* result that obtains a slightly better correlation with the given outranking digraph *g* (+0.751), a result that is also slightly better than *Kohler*'s original result (+0.747, see :numref:`KohlerRanking` Line 8).

With different *ranking-by-choosing* and *ordering-by-choosing* results, it may be useful to *fuse* now, similar to what we have done before with *Kemeny*'s and *Slaters*'s optimal rankings (see :numref:`KemenyRankingsFusion` and :numref:`SlaterRankingsFusion`), both, the iterated *NetFlows* ranking and ordering into a partial ranking. But we are hence back to the practical problem of what linear ranking should we eventually retain ? 

Let us finally mention another interesting *ranking-by-choosing* approach.

*Tideman*'s ranked-pairs rule
`````````````````````````````

*Tideman*'s *ranking-by-choosing* heuristic, the **RankedPairs** rule, working best this time on the non strict outranking digraph *g*, is based on a *prudent incremental* construction of linear orders that avoids on the fly any cycling outrankings (see [LAM-2009]_). The ranking rule may be formulated as follows:

1. Rank the ordered pairs :math:`(x,y)` of alternatives in decreasing order of :math:`r(x\, \succsim \,y) \,+\, r(y\, \not\succsim \,x)`;
2. Consider the pairs in that order (ties are resolved by a lexicographic rule):

   - if the next pair does not create a *circuit* with the pairs already blocked, block this pair;
   - if the next pair creates a *circuit* with the already blocked pairs, skip it.

With our didactic outranking digraph *g*, we get the following result.

.. code-block:: pycon
   :name: rankedPairsRanking
   :caption: Computing a *RankedPairs* ranking 
   :linenos:

   >>> from linearOrders import RankedPairsRanking
   >>> rp = RankedPairsRanking(g)
   >>> rp.showRanking()
    ['a5', 'a6', 'a7', 'a3', 'a8', 'a9', 'a4', 'a1', 'a2']

The *RankedPairs* ranking rule renders in our example here luckily one of the two optimal *Kemeny* ranking, as we may verify below.
 
.. code-block:: pycon
   :linenos:

   >>> ke.maximalRankings
    [['a5', 'a6', 'a7', 'a3', 'a8', 'a9', 'a4', 'a1', 'a2'],
     ['a5', 'a6', 'a7', 'a3', 'a9', 'a4', 'a1', 'a8', 'a2']]
   >>> corr = g.computeOrdinalCorrelation(rp)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Extended Kendall tau       : +0.779
     Epistemic determination    :  0.230
     Bipolar-valued equivalence : +0.179

Similar to *Kohler*'s rule, the *RankedPairs* rule has also a prudent *dual* version, the **Dias-Lamboray** *ordering-by-choosing* rule, which produces, when working this time on the codual *strict outranking* digraph *gcd*, a similar ranking result (see [LAM-2009]_, [DIA-2010]_).

Besides of not providing a unique linear ranking, the *ranking-by-choosing* rules, as well as their dual *ordering-by-choosing* rules, are unfortunately *not scalable* to outranking digraphs of larger orders (> 100). For such bigger outranking digraphs, with several hundred or thousands of alternatives, only the *Copeland* and the *NetFlows* ranking-by-scoring rules, with a polynomial complexity of :math:`O(n^2)`, where *n* is the order of the outranking digraph, remain in fact computationally tractable.

It is important finally to notice that for all outranking digraphs of small **or** larger orders there does usually **not exist** a unique optimal linear ranking result when the corresponding strict outranking digraph lacks transitivity and contains chordless cycles. In such a case, it may be interesting to compute a **ranking consensus** from multiple plausible linear rankings.


Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _Partial-Ranking-Tutorial-label:

On partially ranking outranking digraphs
----------------------------------------

.. contents:: 
	:depth: 2
	:local:

In this section, instead of computing linear rankings or orders, we illustrate algorithmic strategies for computing *partial rankings* --partially determined transitive asymmetric relations-- from a given outranking digraph.

Computing a ranking consensus from several linear rankings
``````````````````````````````````````````````````````````

.. epigraph::
   "*... Competing criteria will yield different rankings of alternatives, with some shared elements and some divergent ones. The intersection --of the shared elements of the rankings -- of the diverse orderings generated by the different priorities will yield a partial ordering that ranks some alternatives against each other with great clarity and internal consistency, while failing altogether to rank other pairs of alternatives.*" -- A. Sen, The Idea of Justice (2009)

To compare for instance the four rankings we have previously obtained with *ranking-by-scoring* strategies, it is worthwhile vizualizing the **ranking consensus**  one may observe between the *Copeland*, the *NetFlows* and both *Bachet* ranking results (see :numref:`RankingConsensus` Lines 16-19). To compute such a ranking consensus we make usage of the :py:class:`transitiveDigraphs.RankingsFusionDigraph` class (see Lines 20-21).

.. code-block:: pycon
   :name: RankingConsensus
   :caption: Computing a rankings consensus
   :emphasize-lines: 16-19,20-21,33-34

   >>> from outrankingDigraphs import *
   >>> t = RandomCBPerformanceTableau(numberOfActions=9,
   ...                       numberOfCriteria=13,seed=200)
   >>> g = BipolarOutrankingDigraph(t,Normalized=True)
   >>> from linearOrders import *
   >>> cop = CopelandOrder(g)
   >>> ba = BachetRanking(g,Polarised=True,sampleSize=40)
   >>> nf = NetFlowsRanking(g)
   >>> bav = BachetRanking(g,Polarised=False,sampleSize=40,
   ...                     Randomized=True,seed=11)
   >>> rankings = [cop.copelandRanking,
   ...             ba.bachetRanking,
   ...             nf.netFlowsRanking,
   ...             bav.bachetRanking]
   >>> rankings
    [['a5', 'a1', 'a6', 'a7', 'a8', 'a4', 'a9', 'a3', 'a2'],
     ['a5', 'a6', 'a7', 'a3', 'a4', 'a1', 'a8', 'a9', 'a2'],
     ['a5', 'a7', 'a6', 'a3', 'a1', 'a8', 'a4', 'a9', 'a2'],
     ['a5', 'a6', 'a7', 'a3', 'a4', 'a8', 'a1', 'a2', 'a9']]
   >>> from transitiveDigraphs import RankingsFusionDigraph
   >>> rfdg = RankingsFusionDigraph(g,rankings)
   >>> rfdg
    *------- Digraph instance description ------*
    Instance class      : RankingsFusionDigraph
    Instance name       : rel_randomCBperftab_wk
    Digraph Order       : 9
    Digraph Size        : 25
    Valuation domain    : [-1.00;1.00]
    Determinateness (%) : 84.72
    Attributes          : ['name', 'actions', ... ,
                           'valuationdomain', 'relation', ... ,
	                   'rankings', 'fusionOperator']
   >>> rfdg.isTransitive()
    True

By :ref:`disjunctive epistemic fusion <Epistemic-Fusion-label>` of the four *rankings*, the :py:class:`~transitiveDigraphs.RankingsFusionDigraph` constructor computes a transitive asymmetric partial digraph (see :numref:`RankingConsensus`  Lines 33-34). Notice in Lines 16-19 the unstable ranks of alternative *a1* (rank 2,5,6 and 7) which induce contradictory ranking results leadind to many incomparability situations. Ranking and ordering of partial relations do not give now the same result when such incomparabilities do appear.

The generic :py:class:`~transitiveDigraphs.TransitiveDigraph` class provides therefore a :py:meth:`~transitiveDigraphs.TransitiveDigraph.showTransitiveDigraph` method which recursively extracts conjointly first and last choices --:ref:`initial and terminal kernels <Bipolar-Valued-Kernels-Tutorial-label>`-- as shown in :numref:`RankingConsensus1` Lines 2-6 below. 

.. code-block:: pycon
   :name: RankingConsensus1
   :caption: Inspecting a partial ranking
   :emphasize-lines: 3-6

   >>> rfdg.showTransitiveDigraph()
    Ranking by Choosing and Rejecting
     1st ranked ['a5']
       2nd ranked ['a1', 'a6', 'a7']
       2nd last ranked ['a1', 'a3', 'a4', 'a8']
     1st last ranked ['a2', 'a9']

The nine alternatives are gathered into four levels. Mind that alternative a1 is at the same time 2nd-first and 2nd-last ranked (Lines 4-5). To draw such partial rankings, we make usage of an optimistic topological sort algorithm keeping ambiguously ranked alternatives on their best-ranked positions [60]_ (see :numref:`RankingConsensus2` Line 5). 

.. code-block:: pycon
   :name: RankingConsensus2
   :caption: Inspecting a partial ranking
   :emphasize-lines: 5

   >>> rfdg.exportGraphViz('rankingsByScoringFusion')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to rankingsByScoringFusion.dot
     0 subgraph { rank = same; a5; }
     1 subgraph { rank = same; a1; a6; a7; }
     2 subgraph { rank = same; a3; a8; a4; }
     3 subgraph { rank = same; a2; a9; }
    dot -Grankdir=TB -Tpng rankingsByScoringFusion.dot \
                        -o rankingsByScoringFusion.png

.. Figure:: rankingsByScoringFusion.png
   :name: rankingConsensusFigure
   :width: 200 px
   :align: center

   *Copeland*, *NetFlows* and *Bachet* ranking consensus 	   
    
:numref:`rankingConsensusFigure` makes apparent a ranking consensus with the four levels of agreement where action *a5* appears consistently first-ranked and actions *a2* and *a9*, both, last-ranked. Notice the incomparabilities of alternatives *a1* and *a9*, a consequence of their contrasted performance records (see :numref:`bachetHeatmapT`).
	
.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3-5
   
   >>> g.showCorrelation(g.computeOrdinalCorrelation(rfdg))
    Correlation indexes:
     Crisp ordinal correlation  : +0.847
     Epistemic determination    :  0.157
     Bipolar-valued equivalence : +0.133

The epistemic fusion of all four *ranking-by-scoring* results delivers here a convincing transitive partial ordering, highly correlated with the given outranking digraph *g* (+0.847), supported by a criteria significance majority of 56.6% (see Lines 3-5 above) . 

A second strategy for constructing partial rankings makes usage of the *randomized Bachet* ranking rules.

On partially ranking with the *Bachet* rules
````````````````````````````````````````````

Due to its *Condorcet consistency* property, the polarsed *Bachet* ranking rule applied to random orderings of the actions will potentially produce multiple ranking results of unequal correlation quality, yet respecting all the actual transitive part of the given outranking digraph. A subset of best correlated *Bachet* rankings represents hence a suitable sample for computing a convincing ranking consensus (see :ref:`Bachet-Tutorial-label`). This second strategy is provided by the :py:class:`transitiveDigraphs.PartialBachetRanking` class. To illustrate its usefulness, let us reconsider the example outranking digraph *g* of :numref:`RankingConsensus`. 

.. code-block:: pycon
   :caption: Partial polarised Bachet ranking digraph
   :name: partialBachet3
   :emphasize-lines: 6-7,21-26

   >>> from outrankingDigraphs import *
   >>> t = RandomCBPerformanceTableau(numberOfActions=9,
   ...                       numberOfCriteria=13,seed=200)
   >>> g = BipolarOutrankingDigraph(t,Normalized=True)
   >>> from transitiveDigraphs import PartialBachetRanking
   >>> pbr = PartialBachetRanking(g,Polarised=True,
   ...                randomized=100,seed=1,maxNbrOfRankings=5)
   >>> pbr
    *------- Digraph instance description ------*
     Instance class      : PartialBachetRanking
     Instance name       : rel_randomCBperftab_wk
     Digraph Order       : 9
     Digraph Size        : 27
     Valuation domain    : [-1.00;1.00]
     Determinateness (%) : 87.50
     Attributes          : ['name', 'actions', 'order', ...,
                            'valuationdomain', 'relation', ...,
                            'randomized', 'seed', 'bachetRankings',
		            'maxNbrOfRankings','Polarised',
			    'partialBachetCorrelation']
   >>> pbr.bachetRankings
    [(0.6824, ['a5', 'a6', 'a3', 'a4', 'a1', 'a7', 'a8', 'a9', 'a2']),
     (0.6523, ['a5', 'a6', 'a4', 'a7', 'a1', 'a3', 'a9', 'a2', 'a8']),
     (0.6482, ['a5', 'a6', 'a4', 'a1', 'a7', 'a3', 'a9', 'a2', 'a8']),
     (0.6442, ['a5', 'a6', 'a4', 'a3', 'a1', 'a7', 'a9', 'a8', 'a2']),
     (0.6382, ['a5', 'a6', 'a1', 'a7', 'a3', 'a4', 'a8', 'a2', 'a9'])]

In :numref:`partialBachet3` Line 6-8, we notice that we sample 100 polarised *Bachet* rankings and keep the five best correlated rankings for constructing the ranking consensus. In Lines 21-26, we may notice that alternative *a5* is always first-ranked and alternative *a6* second-ranked. Whereas alternatives *a2*, *a8* and *a9* make up the tail group. The :py:meth:`~transitiveDigraphs.TransitiveDigraph.showTransitiveDigraph` method confirms this partial ranking (see :numref:`partialBachet4` Lines 2-6 below and :numref:`partialBachetpol`).

.. code-block:: pycon
   :caption: Partial polarised Bachet ranking result
   :name: partialBachet4
   :emphasize-lines: 2-6,9-11

   >>> pbr.showTransitiveDigraph()
    Ranking by Choosing and Rejecting
     1st ranked ['a5']
       2nd ranked ['a6']
       2nd last ranked ['a1', 'a3', 'a4', 'a7'])
     1st last ranked ['a2', 'a8', 'a9'])
   >>> pbr.showCorrelation(pbr.partialBachetCorrelation)
    Correlation indexes:
     Crisp ordinal correlation  : +0.806
     Epistemic determination    :  0.179
     Bipolar-valued equivalence : +0.144
   >>> pbr.exportGraphViz('partialBachetpol')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to partialBachetpol.dot
     dot -Grankdir=TB -Tpng partialBachetpol.dot -o partialBachetpol.png

.. Figure:: partialBachetpol.png
   :name: partialBachetpol
   :width: 200 px
   :align: center

   Polarised Bachet partial ranking result  	   

The resulting *partial ranking* is highly correlated with the common determinated part of the given outranking digraph *g* (+0.806) leading to a *relational equivalence* with the given outranking digraph *g* supported by a criteria significance majority of 57.2% (see Lines 9-11 above).

We recover with the polarised *Bachet* ranking rule a ranking consensus actually very similar to the previous consensus obtained from all four *ranking-by-scoring* results (see :numref:`rankingConsensusFigure`).

The :py:class:`~transitiveDigraphs.PartialBachetRanking` constructor uses by default the *polarised* version of the *Bachet* ranking rule. Due to its *Condorcet consistency* property, the partial ranking result obtained in :numref:`partialBachetpol` represents in fact a ranking consensus respecting the actual **transitive parts** of the given outranking digraph (see the advanced topic dedicated to the :ref:`Bachet ranking rules <Bachet-Tutorial-label>`).

The :py:class:`~transitiveDigraphs.PartialBachetRanking` now provides a "**Polarised == False**" flag allowing to use instead the **valued** version of the *Bachet* ranking rule (see below :numref:`weakBachet5` Line 1). The five best qualified valued *Bachet* rankings are shown in Lines 4-8. 

.. code-block:: pycon
   :caption: Five best correlated valued Bachet ranking results
   :name: weakBachet5
   :emphasize-lines: 1,4-8

   >>> pvbr = PartialBachetRanking(g,Polarised=False,
   ...            randomized=100,seed=1,maxNbrOfRankings=5)
   >>> pvbr.bachetRankings
    [(0.6764, ['a6', 'a5', 'a7', 'a4', 'a1', 'a8', 'a3', 'a2', 'a9']),
     (0.6583, ['a5', 'a6', 'a7', 'a1', 'a3', 'a8', 'a2', 'a4', 'a9']),
     (0.6543, ['a5', 'a6', 'a1', 'a7', 'a3', 'a8', 'a2', 'a4', 'a9']),
     (0.6503, ['a5', 'a6', 'a7', 'a8', 'a3', 'a9', 'a2', 'a4', 'a1']),
     (0.6462, ['a5', 'a6', 'a1', 'a7', 'a8', 'a2', 'a3', 'a4', 'a9'])]

Again we may notice that alternatives *a5* and *a6* are first-ranked and alternatives *a2*, *a4* and *a9* are last-ranked. It is worthwhile noticing in Lines 4-8 above that alternative *a1* appears in rank 3,4,5 and 9.

In :numref:`weakBachet6` Lines 3-6 we observe now a partial ranking taking into account not only the polarised relational structure, but also the **epistemic determination** of the given outranking digraph *g*. And the ordinal correlation with *g*, supported by a similar criteria significance of 57%, gets even higher: +0.888 vs +0.806 (see Lines 9-11).

.. code-block:: pycon
   :caption: Valued partial ranking result
   :name: weakBachet6
   :emphasize-lines: 3-6,9-11

   >>> pvbr.showTransitiveDigraph()
    Ranking by Choosing and Rejecting
     1st ranked ['a5', 'a6']
       2nd ranked ['a7'], 
       2nd last ranked [''a3', 'a8'])
     1st last ranked ['a1', 'a2', 'a4', 'a9'])
   >>> pvbr.showCorrelation(pvbr.partialBachetCorrelation)
    Correlation indexes:
     Crisp ordinal correlation  : +0.888
     Epistemic determination    :  0.157
     Bipolar-valued equivalence : +0.139
   >>> pvbr.exportGraphViz('partialBachetval')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to partialBachetval.dot
     dot -Grankdir=TB -Tpng partialBachetval.dot -o partialBachetval.png

It is worthwhile noticing in :numref:`partialBachetval` that alternative *a1* appears indeed incomparable to the other alternatives except alternatives *a5* and *a6*, a fact already made previously apparent with the partial *polarised Bachet* ranking shown in :numref:`rankingConsensusFigure`.

.. Figure:: partialBachetval.png
   :name: partialBachetval
   :width: 200 px
   :align: center

   Valued Bachet partial ranking result  	   

Let us now verify in :numref:`partialBachet7` below the consensus quality of the partial polarised *Bachet* ranking *pbr*.

.. code-block:: pycon
   :caption: Consensus quality of the partial polarised Bachet ranking
   :name: partialBachet7
   :emphasize-lines: 1,5-6,21

   >>> pbr.computePartialOutrankingConsensusQuality(Comments=True)
    Consensus quality of partial polarised Bachet ranking
    criterion (weight): bipolar-valued relational equivalence
    -------------------------------
     c01 (0.167): +0.444
     b09 (0.050): +0.444
     b02 (0.050): +0.358
     b08 (0.050): +0.296
     b04 (0.050): +0.259
     b01 (0.050): +0.208
     c02 (0.167): +0.074
     b05 (0.050): +0.000
     b10 (0.050): -0.095
     b07 (0.050): -0.111
     c03 (0.167): -0.148
     b03 (0.050): -0.185
     b06 (0.050): -0.245
    Summary:
     Weighted mean marginal correlation (a) : +0.108
     Standard deviation (b)                 : +0.240
     Partial ranking fairness (a)-(b)       : -0.132

Best correlated (+0.444) with the partial ranking appear *Cost* criterion *c01* and Benefit criterion *b09*. The relational equivalences are supported by a nearly 75% significance majority (Lines 5-6). Eight out of thirteen criteria show a non negative equivalence and the weighted mean marginal equivalence is slightly positive (+0.108, Line 19). With a standard deviation of +0.240, we obtain however an overall negative fairness score of -0.132 for the partial polarised *Bachet* ranking.

We may redo in :numref:`partialBachet8` below the same computation for the partial valued *Bachet* ranking. 

.. code-block:: pycon
   :caption: Consensus quality of the partial valued Bachet ranking
   :name: partialBachet8
   :emphasize-lines: 1,5-6,16,19-21
		     
   >>> pvbr.computePartialOutrankingConsensusQuality(Comments=True)
    Consensus quality of the partial valued Bachet ranking
    criterion (weight): bipolar-valued relational equivalence
    --------------------------------------
     c01 (0.167): +0.472
     b09 (0.050): +0.222
     b05 (0.050): +0.194
     b04 (0.050): +0.167
     b01 (0.050): +0.139
     b02 (0.050): +0.125
     c02 (0.167): +0.083
     b08 (0.050): +0.083
     b07 (0.050): -0.056
     b03 (0.050): -0.111
     b10 (0.050): -0.111
     c03 (0.167): -0.111
     b06 (0.050): -0.181
    Summary:
     Weighted mean marginal correlation (a): +0.098
     Standard deviation (b)                : +0.204
     Partial ranking fairness (a)-(b)      : -0.107

The valued partial *Bachet* ranking pays a more accurate attention to the marginal criteria significance weights: 10/60 = 0.167 for the three  Costs criteria and 3/60 = 0.050 for the Benefit criteria. Criteria *c01* and *c03* for instance, with a significance of 0.167, are hence given more attention. The weighted mean marginal correlation appears slightly lower (+0.098 vs +0.108). The standard deviation being however lower (+0.204 vs +0.240), we obtain a slightly better overall fairness score (-0.107 vs -0.132, see Lines 19-21).    
 
Consensus of iterated Bachet ranking and ordering by choosing
`````````````````````````````````````````````````````````````
Noticing that the *Bachet* ranking score of an alternative x represent in fact a bipolar-valued characteristic of the assertion ‘alternative x is ranked first’, we may enhance *Kohler*'s iterating *ranking-by-choosing*, resp. *ordering-by-choosing*, rule by replacing the *min-max*, respectively the *max-min*, strategy with an iterated respective *Bachet* ranking score [69]_.

For a ranking (resp. an ordering) result, at step i (i goes from 1 to n), do the following:

    (a) Compute for each row of the bipolar-valued outranking relation table the corresponding *Bachet* ranking score;

    (b) Select the row where this score is maximal (resp. minimal); ties being resolved by lexicographic order;

    (c) Put the corresponding decision alternative at rank (resp. order) i;

    (d) Delete the corresponding row and column from the relation table and restart from (a) until the table is empty.

The :py:mod:`~linearOrders.IteratedBachetRanking` constructor, provided by the :py:mod:`linearOrders` module, implements this algorithm and in :numref:`partialIteratedBachet1` Lines 12-13 below we may notice that the iterated *ranking-by-choosing* strategy and its dual, the iterated *ordering-by-choosing* strategy, do not usually deliver both quite the same ranking result.

.. code-block:: pycon
   :caption: iterated Bachet ranking and order
   :name: partialIteratedBachet1
   :emphasize-lines: 6,12,13

   >>> from outrankingDigraphs import *
   >>> t = RandomCBPerformanceTableau(numberOfActions=9,
   ...                       numberOfCriteria=13,seed=1)
   >>> g = BipolarOutrankingDigraph(t,Normalized=True)
   >>> from linearOrders import IteratedBachetRanking
   >>> iba = IteratedBachetRanking(g)
   >>> ranking1 = iba.iteratedBachetRanking
   >>> ranking2 = copy(iba.iteratedBachetOrder)
   >>> ranking2.reverse()
   >>> ibaRankings = [ranking1,ranking2]
   >>> print(ibaRankings)
    [['a3', 'a2', 'a5', 'a8', 'a1', 'a9', 'a7', 'a6', 'a4'],
     ['a5', 'a3', 'a2', 'a8', 'a6', 'a7', 'a9', 'a4', 'a1']] 

With such slightly diverging ranking-by-choosing and ordering-by-choosing results, it is useful to fuse now both, the iterated ranking-bychoosing and ordering-by-choosing results into a partial ranking consensus. In :numref:`partialIteratedBachet2` below we may thus discover the actual transitive part of the given random outranking digraph *g* (see Lines 5-10). The head group contains alternatives *a3*, *a5* and *a2*. Alternative *a8* is consistently third-ranked, whereas alternatives *a1* and *a4* appear last-ranked. 

.. code-block:: pycon
   :caption: iterated Bachet ranking and order fusion
   :name: partialIteratedBachet2
   :emphasize-lines: 2,5-10,14,16

   >>> from transitiveDigraphs import RankingsFusionDigraph
   >>> pba = RankingsFusionDigraph(g,ibaRankings)
   >>> pba.showTransitiveDigraph()
    Ranking by recursively first and last choosing
     1st ranked ['a3', 'a5']
       2nd ranked ['a2']
         3rd ranked ['a8']
         3rd last ranked ['a8']
       2nd last ranked ['a6', 'a7', 'a9']
     1st last ranked ['a1', 'a4']
   >>> corrpba = g.computeOrdinalCorrelation(pba)
   >>> g.showCorrelation(corrpba)
    Correlation indexes:
     Crisp ordinal correlation  : +0.976
     Epistemic determination    :  0.321
     Bipolar-valued equivalence : +0.313
   >>> pba.exportGraphViz('iBachetRanking')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to BachetRanking.dot
     dot -Grankdir=TB -Tpng iBachetRanking.dot -o iBachetRanking.png

.. Figure:: iBachetRanking.png
   :name: iBachetRanking
   :width: 200 px
   :align: center

   Iterated Bachet partial ranking result  	   

This partial ranking structure, illustrated in :numref:`iBachetRanking` is highly correlated (+0.976) with the given outranking digraph *g* and supported by a nearly 2/3rd significance majority (see Lines 14 and 16 below).

Extracting the transitive triples part of the outranking digraph
````````````````````````````````````````````````````````````````
The transitive closure of the transitive triples part of the strict outranking digraph delivers also a partial ranking. The :py:mod:`transitiveDigraphs` module provides therefore the :py:class:`~transitiveDigraphs.TransitiveTriplesPartDigraph` class as shown in :numref:`transitiveTriples1` Lines 6 and 7 below.

.. code-block:: pycon
   :caption: Transitve triples part of the ranking digraph
   :name: transitiveTriples1
   :emphasize-lines: 6-7,9-16

   >>> from outrankingDigraphs import *
   >>> t = RandomCBPerformanceTableau(numberOfActions=9,
   ...                       numberOfCriteria=13,seed=200)
   >>> og = BipolarOutrankingDigraph(t)
   >>> from transitiveDigraphs import TransitiveTriplesPartDigraph
   >>> trog = TransitiveTriplesPartDigraph(og,CoDual=True)
   >>> trog.showTransitiveDigraph()
    Ranking by recursively first and last choosing
     1st ranked ['a5']
       2nd ranked ['a1']
         3rd ranked ['a6']
           4th ranked ['a7']
           4th last ranked ['a7']
         3rd last ranked ['a8']
       2nd last ranked ['a9']
     1st last ranked ['a2', 'a3', 'a4']

With the :py:meth:`~transitiveDigraphs.TransitiveDigraph.showTransitiveDigraph` method we may again illustrate in Lines 9 to 16 above the resulting partial ranking of the given strict outranking digraph. 

Remarquable is here the fact that this partial ranking does by the way confirm our *Rubis* first choice recommendation as shown below in :numref:`transitiveTriples2` Lines 7 and 15. Alternative *a8*, being incomparable to all other alternatives, represents indeed an ambiguous first or last choice.

.. code-block:: pycon
   :caption: Rubis choice recommendation
   :name: transitiveTriples2
   :emphasize-lines: 1,7,13,15

   >>> og.showChoiceRecommendation('Rubis',fusionType='epistemicFusion')
    Rubis choice recommendation
    ***********************
    First choice recommendation(s) (BCR)  
    Credibility domain: [-1.00,1.00]
    === >> potential first choice(s)
    * choice              : ['a5', 'a8']
     independence        : 0.03
     dominance           : 0.03
     absorbency          : -0.32
     covering (%)        : 50.00
     determinateness (%) : 61.76
     - most credible action(s) = { 'a5': 0.40, 'a8': 0.03, }
    === >> potential last choice(s) 
    * choice              : ['a2', 'a3', 'a4', 'a8']
     independence        : 0.00
     dominance           : -0.35
     absorbency          : 0.10
     covered (%)         : 50.00
     determinateness (%) : 58.52
     - most credible action(s) = { 'a4': 0.20, 'a2': 0.12,
                                   'a3': 0.10, 'a8': 0.02, }

As shown above, bipolar ranking-by-choosing rules operated on transtive parts of the outranking digraph may effectively deliver a new method for constructing convincing partial rankings and, by the way, a tool for computing potential first or last choice recommendations, actually the :ref:`initial and terminal prekernels <Bipolar-Valued-Kernels-Tutorial-label>` of such partial transitive digraphs.

Mind however that all these bipolar ranking-by-chosing rules can in principle handle only small outranking digraphs ( order < 100 ). For larger ( order > 100 ) or big ( order > 1000 ) outranking digraphs it is opportune to turn to order statistics and compute **weak rankings** --rankings with ties-- by sorting the multicriteria performance records into *relative* or *absolute* performance **quantile equivalence classes**.

This order statistics based **rating** approach is presented in the following tutorials.  

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _QuantilesRating-Tutorial-label:

Rating into relative performance quantiles
------------------------------------------

.. contents:: 
	:depth: 2
	:local:

We apply order statistics for sorting a set *X* of *n* potential decision actions, evaluated on *m* incommensurable performance criteria, into *q* quantile equivalence classes, based on pairwise outranking characteristics involving the quantile class limits observed on each criterion. Thus we may implement a weak ordering algorithm of complexity :math:`O(nmq)`.


Performance quantile sorting on a single criterion
``````````````````````````````````````````````````

A single criterion sorting category *K* is a (usually) lower-closed interval :math:`[m_k ; M_k[` on a real-valued performance measurement scale, with :math:`m_k \leq M_k`. If *x* is a measured performance on this scale, we may distinguish three sorting situations.

    #. :math:`x < m_k` and (:math:`x < M_k`): The performance *x* is lower than category *K*.
    #. :math:`x \geqslant m_k` and :math:`x < M_k`: The performance *x* belongs to category *K*.
    #. :math:`x > m_k` and :math:`x \geqslant M_k`: The performance *x* is higher than category *K*.

As the relation :math:`<` is the dual of :math:`\geqslant` (:math:`\not\geqslant`), it will be sufficient to check that :math:`x \geqslant m_k` as well as :math:`x \not\geqslant M_k` are true for *x* to be considered a member of category *K*.

Upper-closed categories (in a more mathematical integration style) may as well be considered. In this case it is sufficient to check that :math:`m_k \not\geqslant x` as well as :math:`M_k \geq x` are true for *x* to be considered a member of category *K*. It is worthwhile noticing that a category *K* such that :math:`m_k = M_k` is hence always empty by definition. In order to be able to properly sort over the complete range of values to be sorted, we will need to use a special, two-sided closed last, respectively first, category.

Let :math:`K = {K_1 , ..., K_q}` be a non trivial partition of the criterion’s performance measurement scale into :math:`q \geq 2` ordered categories :math:`K_k` – i.e. lower-closed intervals :math:`[m_k ; M_k[` – such that :math:`m_k < M_k`, :math:`M_k = m_{k+1}` for *k* = 0, ..., *q* - 1 and :math:`M_q = \infty`. And, let :math:`A=\{a_1 , a_2 , a_3 , ...\}` be a finite set of not all equal performance measures observed on the scale in question.

**Property**: For all performance measure :math:`x \in A` there exists now a unique *k* such that :math:`x \in K_k`. If we assimilate, like in descriptive statistics, all the measures gathered in a category :math:`K_k` to the central value of the category – i.e. :math:`(m_k + M_k)/2` – the sorting result will hence define a weak order (complete preorder) on A.

Let :math:`Q=\{Q_0 , Q_1 , ..., Q_q\}` denote the set of *q* + 1 increasing order-statistical quantiles –like quartiles or deciles– we may compute from the ordered set *A* of performance measures observed on a performance scale. If :math:`Q_0 = \min(X)`, we may, with the following intervals: :math:`[Q_0 ; Q_1 [`, :math:`[Q_1 ; Q_2 [`, ..., :math:`[Q_{q-1}; \infty[`, hence define a set of *q* lower-closed sorting categories. And, in the case of upper-closed categories, if :math:`Q_q = \max(X)`, we would obtain the intervals :math:`] -\infty; Q_1]`, :math:`]Q_1 ; Q_2]`, ..., :math:`]Q_{q-1} ; Q_q]`. The corresponding sorting of *A* will result, in both cases, in a repartition of all measures *x* into the *q* quantile categories :math:`K_k` for *k* = 1, ..., *q*.

**Example**: Let *A* = { :math:`a_7 = 7.03`, :math:`a_{15}=9.45`, :math:`a_{11}= 20.35`, :math:`a_{16}= 25.94`, :math:`a_{10}= 31.44`, :math:`a_9= 34.48`, :math:`a_{12}= 34.50`, :math:`a_{13}= 35.61`, :math:`a_{14}= 36.54`, :math:`a_{19}= 42.83`, :math:`a_5= 50.04`, :math:`a_2= 59.85`, :math:`a_{17}= 61.35`, :math:`a_{18}= 61.61`, :math:`a_3= 76.91`, :math:`a_6= 91.39`, :math:`a_1= 91.79`, :math:`a_4= 96.52`, :math:`a_8= 96.56`, :math:`a_{20}= 98.42` } be a set of 20 increasing performance measures observed on a given criterion. The lower-closed category limits we obtain with quartiles (*q* = 4) are: :math:`Q_0 = 7.03` = :math:`a_7`, :math:`Q_1= 34.485`, :math:`Q_2= 54.945` (median performance), and :math:`Q_3= 91.69`. And the sorting into these four categories defines on *A* a complete preorder with the following four equivalence classes: :math:`K_1=\{a_7,a_{10},a_{11},a_{10},a_{15},a_{16}\}`, :math:`K_2=\{a_5,a_9,a_{13},a_{14},a_{19}\}`, :math:`K_3=\{a_2,a_3,a_6,a_{17},a_{18}\}`, and :math:`K_4=\{a_1,a_4,a_8,a_{20}\}`.

Rating-by-sorting into relative multicriteria performance quantiles
```````````````````````````````````````````````````````````````````

Let us now suppose that we are given a performance tableau with a set *X* of *n* decision alternatives evaluated on a coherent family of *m* performance criteria associated with the corresponding outranking relation :math:`\succsim` defined on *X*. We denote :math:`x_j` the performance of alternative *x* observed on criterion *j*.

Suppose furthermore that we want to sort the decision alternatives into *q* upper-closed quantile equivalence classes. We therefore consider a series : :math:`k = k/q` for *k* = 0, ..., *q* of *q+1* equally spaced quantiles, like quartiles: 0, 0.25, 0.5, 0.75, 1; quintiles: 0, 0.2, 0.4, 0.6, 0.8, 1: or deciles: 0, 0.1, 0.2, ..., 0.9, 1, for instance.

The upper-closed :math:`\mathbf{q}^k` class corresponds to the *m* quantile intervals :math:`]q_j(p_{k-1});q_j(p_k)]` observed on each criterion *j*,  where *k* = 2, ..., *q* , :math:`q_j(p_q) =  \max_X(x_j)`, and the first class gathers all performances below or equal to :math:`Q_j(p_1)`.

The lower-closed :math:`\mathbf{q}_k` class corresponds to the *m* quantile intervals :math:`[q_j(p_{k-1});q_j(p_k)[` observed on each criterion *j*, where *k* = 1, ..., *q*-1, :math:`q_j(p_0) = \min_X(x_j)`, and the last class gathers all performances above or equal to :math:`Q_j(p_{q-1})`.

We call **q-tiles** a complete series of *k* = 1, ..., *q* upper-closed :math:`\mathbf{q}^k`, respectively lower-closed :math:`\mathbf{q}_k`, multiple criteria quantile classes.

**Property**: With the help of the bipolar-valued characteristic of the outranking relation :math:`r(\succsim)` we may compute the bipolar-valued characteristic of the assertion: *x* belongs to upper-closed *q*-tiles class :math:`\mathbf{q}^k` class, resp. lower-closed class :math:`\mathbf{q}_k`, as follows.

   :math:`r(x \in \mathbf{q}^k) \; = \; \min \big[ -r\big(\mathbf{q}(p_{q-1}\big) \succsim x), \,r\big(\mathbf{q}(p_{q}\big) \succsim x)\big]`

   :math:`r(x \in \mathbf{q}_k) \; = \; \min \big[ r\big(x \succsim \mathbf{q}(p_{q-1}\big),\, -r\big(x \succsim\mathbf{q}(p_{q}\big)\big]`

The outranking relation :math:`\succsim` verifying the coduality principle, :math:`-r\big(\mathbf{q}(p_{q-1}) \succsim x\big) \,=\, r\big(\mathbf{q}(p_{q-1}) \prec x\big)`, resp. :math:`-r\big(x \succsim \mathbf{q}(p_{q}) \,=\, r\big(x \prec \mathbf{q}(p_{q}\big)`.

We may compute, for instance, a five-tiling of a given random performance tableau with the help of the :py:class:`ratingDigraphs.RatingByRelativeQuantilesDigraph` class.

.. code-block:: pycon
   :name: quantilesSorting
   :caption: Computing a quintiles rating result 
   :linenos:

   >>> from randomPerfTabs import RandomPerformanceTableau
   >>> t = RandomPerformanceTableau(numberOfActions=50,seed=5)
   >>> from ratingDigraphs import RatingByRelativeQuantilesDigraph
   >>> rqr = RatingByRelativeQuantilesDigraph(t,quantiles=5)
   >>> rqr
       *-----  Object instance description -----------*
	Instance class      : RatingByRelativeQuantilesDigraph
	Instance name       : relative_rating_randomperftab
	Actions             : 55
	Criteria            : 7
	Quantiles           : 5
	Lowerclosed         : False
	Rankingrule         : NetFlows
	Size                : 1647
	Valuation domain    : [-1.00;1.00]
	Determinateness (%): 67.40
	Attributes          : ['name', 'actions', 'actionsOrig',
          'criteria', 'evaluation', 'NA', 'runTimes',
          'quantilesFrequencies', 'LowerClosed', 'categories',
          'criteriaCategoryLimits', 'limitingQuantiles', 'profiles',
          'profileLimits', 'order', 'nbrThreads', 'relation',
          'valuationdomain', 'sorting', 'relativeCategoryContent',
          'sortingRelation', 'rankingRule', 'rankingScores',
          'rankingCorrelation', 'actionsRanking', 'ratingCategories']
       *------  Constructor run times (in sec.) ------*
	Threads             : 1
	Total time          : 0.19248
	Data input          : 0.00710
	Compute quantiles   : 0.00117
	Compute outrankings : 0.17415
	rating-by-sorting   : 0.00074
	rating-by-ranking   : 0.00932
   >>> rqr.showSorting()
    *--- Sorting results in descending order ---*
     ]0.80 - 1.00]: ['a22']
     ]0.60 - 0.80]: ['a03', 'a07', 'a08', 'a11', 'a14', 'a17',
                     'a19', 'a20', 'a29', 'a32', 'a33', 'a37',
		     'a39', 'a41', 'a42', 'a49']
     ]0.40 - 0.60]: ['a01', 'a02', 'a04', 'a05', 'a06', 'a08',
                     'a09', 'a16', 'a17', 'a18', 'a19', 'a21',
		     'a24', 'a27', 'a28', 'a30', 'a31', 'a35',
		     'a36', 'a40', 'a43', 'a46', 'a47', 'a48',
		     'a49', 'a50']
     ]0.20 - 0.40]: ['a04', 'a10', 'a12', 'a13', 'a15', 'a23',
                     'a25', 'a26', 'a34', 'a38', 'a43', 'a44',
		     'a45', 'a49']
     ]   < - 0.20]: ['a44']

Most of the decision actions (26) are gathered in the median quintile :math:`]0.40 - 0.60]` class, whereas the highest quintile :math:`]0.80-1.00]` and the lowest quintile :math:`]< - 0.20]` classes gather each one a unique decision alternative (*a22*, resp. *a44*) (see :numref:`quantilesSorting` Lines XX-).

We may inspect as follows the details of the corresponding sorting characteristics.

.. code-block:: pycon
   :name: sortingCharacteristics
   :caption: Bipolar-valued sorting characteristics (extract) 
   :linenos:
   :emphasize-lines: 10,13-14,21-23

   >>> rqr.valuationdomain
    {'min': Decimal('-1.0'), 'med': Decimal('0'),
     'max': Decimal('1.0')}
   >>> rqr.showSortingCharacteristics()
     x  in  q^k          r(q^k-1 < x)  r(q^k >= x)  r(x in q^k)
    a22 in ]< - 0.20]	    1.00	 -0.86	      -0.86
    a22 in ]0.20 - 0.40]    0.86	 -0.71	      -0.71
    a22 in ]0.40 - 0.60]    0.71	 -0.71	      -0.71
    a22 in ]0.60 - 0.80]    0.71	 -0.14	      -0.14
    a22 in ]0.80 - 1.00]    0.14	  1.00	       0.14
    ...
    ...
    a44 in ]< - 0.20]	    1.00	  0.00	       0.00
    a44 in ]0.20 - 0.40]    0.00	  0.57	       0.00
    a44 in ]0.40 - 0.60]   -0.57	  0.86	      -0.57
    a44 in ]0.60 - 0.80]   -0.86	  0.86	      -0.86
    a44 in ]0.80 - 1.00]   -0.86	  0.86	      -0.86
    ...
    ...
    a49 in ]< - 0.20]	    1.00	 -0.43	      -0.43
    a49 in ]0.20 - 0.40]    0.43	  0.00	       0.00
    a49 in ]0.40 - 0.60]    0.00	  0.00	       0.00
    a49 in ]0.60 - 0.80]    0.00	  0.57	       0.00
    a49 in ]0.80 - 1.00]   -0.57	  0.86	      -0.57


Alternative *a22* verifies indeed positively both sorting conditions only for the highest quintile :math:`[0.80 - 1.00]` class (see :numref:`sortingCharacteristics` Lines 10). Whereas alternatives *a44* and *a49*, for instance, weakly verify both sorting conditions each one for two, resp. three, adjacent quintile classes (see Lines 13-14 and 21-23).  

Quantiles sorting results indeed always verify the following **Properties**.

   #. **Coherence**: Each object is sorted into a non-empty subset of *adjacent* q-tiles classes. An alternative that would *miss* evaluations on all the criteria will be sorted conjointly in all q-tiled classes.
   #. **Uniqueness**: If :math:`r(x \in \mathbf{q}^k) \neq 0`  for *k* = 1, ..., *q*, then performance *x* is sorted into *exactly one single* q-tiled class. 
   #. **Separability**: Computing the sorting result for performance *x* is independent from the computing of the other performances’ sorting results. This property gives access to efficient parallel processing of class membership characteristics.

The *q-tiles* sorting result leaves us hence with more or less *overlapping* ordered quantile equivalence classes. For constructing now a linearly ranked q-tiles partition of *X* , we may apply three strategies:

   #. **Average** (default): In decreasing lexicographic order of the average of the lower and upper quantile limits and the upper quantile class limit;
   #. **Optimistic**: In decreasing lexicographic order of the upper and lower quantile class limits;
   #. **Pessimistic**: In decreasing lexicographic order of the lower and upper quantile class limits;

.. code-block:: pycon
   :name: quantilesOrdering
   :caption: Weakly ranking the quintiles sorting result
   :linenos:
      
   >>> rqr.showRatingByQuantilesSorting(strategy='average')
    ]0.80-1.00] : ['a22']
    ]0.60-0.80] : ['a03', 'a07', 'a11', 'a14', 'a20', 'a29',
                   'a32', 'a33', 'a37', 'a39', 'a41', 'a42']
    ]0.40-0.80] : ['a08', 'a17', 'a19']
    ]0.20-0.80] : ['a49']
    ]0.40-0.60] : ['a01', 'a02', 'a05', 'a06', 'a09', 'a16',
                    'a18', 'a21', 'a24', 'a27', 'a28', 'a30',
		    'a31', 'a35', 'a36', 'a40', 'a46', 'a47',
		    'a48', 'a50']
    ]0.20-0.60] : ['a04', 'a43']
    ]0.20-0.40] : ['a10', 'a12', 'a13', 'a15', 'a23', 'a25',
                    'a26', 'a34', 'a38', 'a45']
    ]  < -0.40] : ['a44']

Following, for instance, the *average* ranking strategy, we find confirmed in the weak ranking shown in :numref:`quantilesOrdering`,  that alternative *a49*  is indeed sorted into three adjacent quintiles classes, namely :math:`]0.20-0.80]` (see Line 6) and precedes the :math:`]0.40-0.60]` class, of same average of lower and upper limits.

Rating-by-ranking with relative quantile limits
```````````````````````````````````````````````

The *actions* attribute of a :py:class:`~ratingDigraphs.RatingByRelativeQuantilesDigraph` class instance contains, besides the *decision actions* gathered from the given performance tableau (stored in the *actionsOrig* attribute, also the quantile limits observed on all the criteria (stored in the *limitingquantiles* attribute, see :numref:`quantilesSorting` Line 20). 

.. code-block:: pycon
   :name: quantilelIMITS
   :caption: The quintiling of the performance evaluation data per criterion
   :linenos:

   >>> rqr.showCriteriaQuantileLimits()
     Quantile Class Limits (q = 5)
     Upper-closed classes
     crit.	 0.20	 0.40	 0.60	 0.80	 1.00	 
     *------------------------------------------------
      g1	 31.35	 41.09	 58.53	 71.91	 98.08	 
      g2	 27.81	 39.19	 49.87	 61.66	 96.18	 
      g3	 25.10	 34.78	 49.45	 63.97	 92.59	 
      g4	 24.61	 37.91	 53.91	 71.02	 89.84	 
      g5	 26.94	 36.43	 52.16	 72.52	 96.25	 
      g6	 23.94	 44.06	 54.92	 67.34	 95.97	 
      g7	 30.94	 47.40	 55.46	 69.04	 97.10	 

We may hence rank this extended actions attribute as follows with the *NetFlows* ranking rule --default with the :py:class:`~ratingDigraphs.RatingByRelativeQuantilesDigraph` class.

.. code-block:: pycon
   :name: ratingByRanking
   :caption: Rating by ranking the quintiling of the performance tableau
   :linenos:
   :emphasize-lines: 9-

   >>> rqr.computeNetFlowsRanking()
    ['5-M', '4-M', 'a22', 'a42', 'a07', 'a33', 'a03', 'a01',
     'a39', 'a48', 'a37', 'a29', 'a41', 'a11', 'a27', 'a05',
     'a46', 'a02', 'a17', 'a32', '3-M', 'a14', 'a12', 'a20',
     'a13', 'a08', 'a06', 'a24', 'a47', 'a31', 'a09', 'a21',
     'a19', 'a43', 'a49', 'a50', 'a40', 'a28', 'a38', 'a25',
     'a45', 'a18', 'a16', 'a36', 'a35', 'a30', 'a23', 'a34',
     'a15', '2-M', 'a10', 'a26', 'a04', 'a44', '1-M']
   >>> rqr.showRatingByQuantilesRanking()
    *-------- rating by quantiles ranking result ---------
     ]0.60 - 0.80] ['a22', 'a42', 'a07', 'a33', 'a03', 'a01',
                    'a39', 'a48', 'a37', 'a29', 'a41', 'a11',
		    'a27', 'a05', 'a46', 'a02', 'a17', 'a32']
     ]0.40 - 0.60] ['a14', 'a12', 'a20', 'a13', 'a08', 'a06',
                    'a24', 'a47', 'a31', 'a09', 'a21', 'a19',
		    'a43', 'a49', 'a50', 'a40', 'a28', 'a38',
		    'a25', 'a45', 'a18', 'a16', 'a36', 'a35',
		    'a30', 'a23', 'a34', 'a15']
     ]0.20 - 0.40] ['a10', 'a26', 'a04', 'a44']

As we are rating into upperclosed quintiles, we obtain from the ranking above an immediate precise rating result. No performance record is rated in the lowest quintile ]0.00 - 0.20] and in the highest quintile ]0.80 - 1.00] and 28 out of the 50 records are rated in the midfiled, i.e. the median quintile ]0.40 - 0.60].

The rating-by-ranking delivers thus a precise quantiling of a given performance tableau. One must however not forget that there does not exist a single optimal ranking rule, and various ranking heuristics may render also various more or less diverging rating results.



Back to :ref:`Content Table <Tutorial-label>`

---------------

.. _LearnedRating-Tutorial-label:

Rating with learned performance quantile norms
----------------------------------------------

.. contents:: 
	:depth: 2
	:local:

Introduction
````````````
	  
In this tutorial we address the problem of **rating multiple criteria performances** of a set of potential decision alternatives with respect to empirical order statistics, i.e. performance quantiles learned from historical performance data gathered from similar decision alternatives observed in the past (see [CPSTAT-L5]_).

To illustrate the decision problem we face, consider for a moment that, in a given decision aid study, we observe, for instance in the Table below, the multi-criteria performances of two potential decision alternatives, named *a1001* and *a1010*, marked on 7 **incommensurable** preference criteria: 2 **costs** criteria *c1* and *c2* (to **minimize**) and 5 **benefits** criteria *b1* to *b5* (to **maximize**). 

   ============= ======== ======== ======== ======== ======== ======== ======== 
     Criterion      b1       b2       b3       b4       b5       c1      c2
   ============= ======== ======== ======== ======== ======== ======== ========
       weight        2        2        2        2        2        5       5
   ------------- -------- -------- -------- -------- -------- -------- --------
      *a1001*      37.0       2        2      61.0     31.0      -4    -40.0   
      *a1010*      32.0       9        6      55.0     51.0      -4    -35.0
   ============= ======== ======== ======== ======== ======== ======== ========

The performances on *benefits* criteria *b1*, *b4* and *b5* are measured on a cardinal scale from 0.0 (worst) to 100.0 (best) whereas, the performances on the *benefits* criteria *b2* and *b3*  and on the *cost* criterion *c1* are measured on an ordinal scale from 0 (worst) to 10 (best), respectively -10 (worst) to 0 (best). The performances on the *cost* criterion *c2* are again measured on a cardinal negative scale from -100.00 (worst) to 0.0 (best).

The importance (sum of weights) of the *costs* criteria is **equal** to the importance (sum of weights) of the *benefits* criteria taken all together.
   
The non trivial decision problem we now face here, is to decide, how the multiple criteria performances of *a1001*, respectively *a1010*,  may be rated (**excellent** ? **good** ?, or **fair** ?; perhaps even, **weak** ? or **very weak** ?) in an **order statistical sense**, when compared with all potential similar multi-criteria performances one has already encountered in the past. 

To solve this *absolute* rating decision problem, first, we need to estimate multi-criteria **performance quantiles** from historical records.  

Incremental learning of historical performance quantiles

````````````````````````````````````````````````````````

.. only:: html

   .. seealso:: The technical documentation of the :ref:`performanceQuantiles module <performanceQuantiles-label>`.

Suppose that we see flying in random multiple criteria performances from a given model of random performance tableau (see the :py:mod:`randomPerfTabs` module). The question we address here is to estimate empirical performance quantiles on the basis of so far observed performance vectors. For this task, we are inspired by [CHAM-2006]_ and [NR3-2007]_, who present an efficient algorithm for incrementally updating a quantile-binned cumulative distribution function (CDF) with newly observed CDFs.

The :py:class:`~performanceQuantiles.PerformanceQuantiles` class implements such a performance quantiles estimation based on a given performance tableau. Its main components are:

  * Ordered **objectives** and a **criteria** dictionaries from a valid performance tableau instance;
  * A list **quantileFrequencies** of quantile frequencies like *quartiles* [0.0, 0.25, 05, 0.75,1.0], *quintiles* [0.0, 0.2, 0.4, 0.6, 0.8, 1.0] or *deciles* [0.0, 0.1, 0.2, ... 1.0] for instance;
  * An ordered  dictionary **limitingQuantiles** of so far estimated *lower* (default) or *upper* quantile class limits for each frequency per criterion;
  * An ordered dictionary **historySizes** for keeping track of the number of evaluations seen so far per criterion. Missing data may make these sizes vary from criterion to criterion.

Below, an example Python session concerning 900 decision alternatives randomly generated from a *Cost-Benefit* Performance tableau model from which are also drawn the performances of alternatives *a1001* and *a1010* above.

.. code-block:: pycon
   :linenos:
   :name: perfQuantiles
   :caption: Computing performance quantiles from a given performance tableau
   :emphasize-lines: 10

   >>> from performanceQuantiles import PerformanceQuantiles
   >>> from randomPerfTabs import RandomCBPerformanceTableau
   >>> nbrActions=900
   >>> nbrCrit = 7
   >>> seed = 100
   >>> tp = RandomCBPerformanceTableau(numberOfActions=nbrActions,
   ...                  numberOfCriteria=nbrCrit,seed=seed)

   >>> pq = PerformanceQuantiles(tp,
   ...                   numberOfBins = 'quartiles',
   ...                   LowerClosed=True)

   >>> pq
    *------- PerformanceQuantiles instance description ------*
    Instance class   : PerformanceQuantiles
    Instance name    : 4-tiled_performances
    # Objectives     : 2
    # Criteria       : 7
    # Quantiles      : 4
    # History sizes  : {'c1': 887, 'b1': 888, 'b2': 891, 'b3': 895,
                        'b4': 892, 'c2': 893, 'b5': 887}
    Attributes       : ['perfTabType', 'valueDigits', 'actionsTypeStatistics',
                        'objectives', 'BigData', 'missingDataProbability',
			'criteria', 'LowerClosed', 'name',
			'quantilesFrequencies', 'historySizes',
			'limitingQuantiles', 'cdf']

The :py:class:`~performanceQuantiles.PerformanceQuantiles` class parameter *numberOfBins* (see :numref:`perfQuantiles` Line 10 above), choosing the wished number of quantile frequencies, may be either **quartiles** (4 bins), **quintiles** (5 bins), **deciles** (10 bins), **dodeciles** (20 bins) or any other integer number of quantile bins. The quantile bins may be either **lower closed** (default) or **upper-closed**.

.. code-block:: pycon
   :linenos:
   :name: limitingQuartiles
   :caption: Printing out the estimated quartile limits

   >>> pq.showLimitingQuantiles(ByObjectives=True)
    ----  Historical performance quantiles -----*
    Costs
    criteria | weights |  '0.00'   '0.25'   '0.50'   '0.75'   '1.00'   
    ---------|-------------------------------------------------------
       'c1'  |    5    |   -10      -7       -5       -3        0  
       'c2'  |    5    | -96.37   -70.65   -50.10   -30.00    -1.43  
    Benefits
    criteria | weights | '0.00'   '0.25'   '0.50'   '0.75'    '1.00'   
    ---------|-------------------------------------------------------
       'b1'  |    2    |  1.99    29.82    49,44     70.73    99.83  
       'b2'  |    2    |    0       3        5        7        10  
       'b3'  |    2    |    0       3        5        7        10  
       'b4'  |    2    |  3.27    30.10    50.82     70.89    98.05  
       'b5'  |    2    |  0.85    29.08    48.55     69.98    97.56  

Both objectives are **equi-important**; the sum of weights (10) of the *costs* criteria balance the sum of weights (10) of the *benefits* criteria (see :numref:`limitingQuartiles` column 2). The preference direction of the *costs* criteria *c1* and *c2* is **negative**; the lesser the costs the better it is, whereas all the *benefits* criteria *b1* to *b5* show **positive** preference directions, i.e. the higher the benefits the better it is. The columns entitled '0.00', resp. '1.00' show the *quartile* *Q0*, resp. *Q4*, i.e. the **worst**, resp. **best** performance observed so far on each criterion. Column '0.50' shows the **median** (*Q2*) performance observed on the criteria.  

New  decision alternatives with random multiple criteria performance vectors from the same random performance tableau model may now be generated with ad hoc random performance generators. We provide for experimental purpose, in the :py:mod:`randomPerfTabs` module, three such generators: one for the standard :py:class:`~randomPerfTabs.RandomPerformanceTableau` model, one the for the two objectives :py:class:`~randomPerfTabs.RandomCBPerformanceTableau` Cost-Benefit model, and one for the :py:class:`~randomPerfTabs.Random3ObjectivesPerformanceTableau` model with three objectives concerning respectively  economic, environmental or social aspects.

Given a new Performance Tableau with 100 new decision alternatives, the so far estimated historical quantile limits may be updated as follows:

.. code-block:: pycon
   :linenos:
   :name: perfGenerator
   :caption: Generating 100 new random decision alternatives of the same model
   :emphasize-lines: 5

   >>> from randomPerfTabs import RandomPerformanceGenerator
   >>> rpg = RandomPerformanceGenerator(tp,seed=seed)
   >>> newTab = rpg.randomPerformanceTableau(100)
   >>> # Updating the quartile norms shown above 
   >>> pq.updateQuantiles(newTab,historySize=None)

Parameter *historySize* (see :numref:`perfGenerator` Line 5) of the :py:meth:`~performanceQuantiles.PerformanceQuantiles.updateQuantiles` method allows to **balance** the **new** evaluations against the **historical** ones. With **historySize = None** (the default setting), the balance in the example above is 900/1000 (90%, weight of historical data) against 100/1000 (10%, weight of the new incoming observations). Putting **historySize = 0**, for instance, will ignore all historical data (0/100 against 100/100) and restart building the quantile estimation with solely the new incoming data. The updated quantile limits may be shown in a browser view (see :numref:`examplePerfQuantiles`).

.. code-block:: pycon
   :linenos:

   >>> # showing the updated quantile limits in a browser view
   >>> pq.showHTMLLimitingQuantiles(Transposed=True)

.. figure:: examplePerfQuantiles.png
    :name: examplePerfQuantiles
    :alt: Example limiting quantiles html show method
    :width: 400 px
    :align: center

    Showing the updated quartiles limits	    
    

Rating-by-ranking new performances with quantile norms
``````````````````````````````````````````````````````

For **absolute** *rating* of a newly given set of decision alternatives with the help of empirical performance quantiles estimated from historical data, we provide the :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` class from the :py:mod:`ratingDigraphs` module. The rating result is computed by **ranking** the new performance records together with the learned quantile limits. The constructor requires a valid :py:class:`~performanceQuantiles.PerformanceQuantiles` instance.

.. note::

   It is important to notice that the :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` class, contrary to the generic :py:class:`~outrankingDigraphs.OutrankingDigraph` class, does not only inherit from the generic :py:class:`~perfTabs.PerformanceTableau` class, but also from the :py:class:`~performanceQuantiles.PerformanceQuantiles` class. The **actions** in such a :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` instance do not contain only the newly given decision alternatives, but also the historical quantile profiles obtained from a given :py:class:`~performanceQuantiles.PerformanceQuantiles` instance, i.e. estimated quantile bins' performance limits from historical performance data.

We reconsider the :py:class:`~performanceQuantiles.PerformanceQuantiles` object instance *pq* as computed in the previous section. Let *newActions* be a list of 10 new decision alternatives generated with the same random performance tableau model and including the two decision alternatives *a1001* and *a1010* mentioned at the beginning.

.. code-block:: pycon
   :linenos:
   :name: normedRatingGraph
   :caption: Computing an absolute rating of 10 new decision alternatives
   :emphasize-lines: 4,5
	     
   >>> from ratingDigraphs import\
   ...                 RatingByLearnedQuantilesDigraph
   >>> newActions = rpg.randomActions(10)
   >>> lqr = RatingByLearnedQuantilesDigraph(pq,newActions,
   ...                                       rankingRule='best')
   >>> lqr
    *-----  Object instance description -----------*
    Instance class      : RatingByLearnedQuantilesDigraph
    Instance name       : learnedRatingDigraph
    Actions             : 14
    Criteria            : 7
    Quantiles           : 4
    Lowerclosed         : True
    Rankingrule         : Copeland
    Size                : 93
    Valuation domain    : [-1.00;1.00]
    Determinateness (%): 76.09
    Attributes          : ['runTimes', 'objectives', 'criteria',
       'LowerClosed', 'quantilesFrequencies', 'criteriaCategoryLimits',
       'limitingQuantiles', 'historySizes', 'cdf', 'NA', 'name',
       'newActions', 'evaluation', 'actionsOrig', 'actions',
       'categories', 'profiles', 'profileLimits', 'order',
       'nbrThreads', 'relation', 'valuationdomain', 'sorting',
       'relativeCategoryContent', 'sortingRelation', 'rankingRule',
       'rankingCorrelation', 'rankingScores', 'actionsRanking',
       'ratingCategories']
    *------  Constructor run times (in sec.) ------*
    Threads             : 1
    Total time          : 0.03680
    Data input          : 0.00119
    Compute quantiles   : 0.00014
    Compute outrankings : 0.02771
    rating-by-sorting   : 0.00033
    rating-by-ranking   : 0.00742

Data input to the :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` class constructor (see :numref:`normedRatingGraph` Line 4) are a valid PerformanceQuantiles object *pq* and a compatible list *newActions* of new decision alternatives generated from the same random origin.

Let us have a look at the digraph's nodes, here called **newActions**.

.. code-block:: pycon
   :linenos:
   :name: newPerfTab
   :caption: Performance tableau of the new incoming decision alternatives

   >>> lqr.showPerformanceTableau(actionsSubset=lqr.newActions)
    *----  performance tableau -----*
    criteria | a1001 a1002 a1003 a1004 a1005 a1006 a1007 a1008 a1009 a1010   
    ---------|-------------------------------------------------------------
       'b1'  |  37.0  27.0  24.0  16.0  42.0  33.0  39.0  64.0  42.0  32.0  
       'b2'  |   2.0   5.0   8.0   3.0   3.0   3.0   6.0   5.0   4.0   9.0  
       'b3'  |   2.0   4.0   2.0   1.0   6.0   3.0   2.0   6.0   6.0   6.0  
       'b4'  |  61.0  54.0  74.0  25.0  28.0  20.0  20.0  49.0  44.0  55.0  
       'b5'  |  31.0  63.0  61.0  48.0  30.0  39.0  16.0  96.0  57.0  51.0  
       'c1'  |  -4.0  -6.0  -8.0  -5.0  -1.0  -5.0  -1.0  -6.0  -6.0  -4.0  
       'c2'  | -40.0 -23.0 -37.0 -37.0 -24.0 -27.0 -73.0 -43.0 -94.0 -35.0  

Among the 10 new incoming decision alternatives (see :numref:`newPerfTab`), we recognize alternatives *a1001* (see column 2) and *a1010* (see last column) we have mentioned in our introduction.

The :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` class instance's *actions* dictionary includes as well the closed lower limits of the four quartile classes: *m1* = [0.0- [, *m2* = [0.25- [, *m3* = [0.5- [, *m4* = [0.75 - [. We find these limits in a *profiles* attribute (see :numref:`limitingProfiles` below).

.. code-block:: pycon
   :linenos:
   :name: limitingProfiles
   :caption: Showing the limiting profiles of the rating quantiles

   >>> lqr.showPerformanceTableau(actionsSubset=lqr.profiles)
    *----  Quartiles limit profiles -----*
    criteria |  'm1'   'm2'   'm3'   'm4'   
    ---------|----------------------------
       'b1'  |  2.0    28.8   49.6   75.3  
       'b2'  |  0.0     2.9    4.9    6.7  
       'b3'  |  0.0     2.9    4.9    8.0  
       'b4'  |  3.3    35.9   58.6   72.0  
       'b5'  |  0.8    32.8   48.1   69.7  
       'c1'  | -10.0   -7.4   -5.4   -3.4  
       'c2'  | -96.4  -72.2  -52.3  -34.0  

The main run time (see :numref:`normedRatingGraph` Lines 27-) is spent by the class constructor in computing a bipolar-valued outranking relation on the extended actions set including both the new alternatives as well as the quartile class limits. In case of large volumes, i.e. many new decision alternatives and centile classes for instance, a multi-threading version may be used when multiple processing cores are available (see the technical description of the :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` class).

The actual rating procedure will rely on a complete ranking of the new decision alternatives as well as the quantile class limits obtained from the corresponding bipolar-valued outranking digraph. Two efficient and scalable ranking rules, the **Copeland** and its valued version, the **Netflows** rule may be used for this purpose. The *rankingRule* parameter allows to choose one of both. With *rankingRule='best'* (see :numref:`limitingProfiles` Line 4) the :py:class:`~ratingDigraphs.RatingByLearnedQuantilesDigraph` constructor will choose the ranking rule that results in the highest ordinal correlation with the given outranking relation (see [BIS-2012]_).

In this rating example, the *Copeland* rule appears to be the more appropriate ranking rule.

.. code-block:: pycon
   :linenos:
   :name: rankingCorrelation
   :caption: Copeland ranking of new alternatives and historical quartile limits

   >>> lqr.rankingRule
    'Copeland'
   >>> lqr.actionsRanking
    ['m4', 'a1005', 'a1010', 'a1002', 'a1008', 'a1006', 'a1001',
     'a1003', 'm3', 'a1007', 'a1004', 'a1009', 'm2', 'm1'] 
   >>> lqr.showCorrelation(lqr.rankingCorrelation)
    Correlation indexes:
     Crisp ordinal correlation  : +0.945
     Epistemic determination    :  0.522
     Bipolar-valued equivalence : +0.493

We achieve here (see :numref:`rankingCorrelation`) a linear ranking without ties (from best to worst) of the digraph's actions set, i.e. including the new decision alternatives as well as the quartile limits *m1* to *m4*, which is very close in an ordinal sense :math:`(\tau = 0.945)` to the underlying strict outranking relation.

The eventual rating procedure is based in this example on the *lower* quartile limits, such that we may collect the quartile classes' contents in increasing order of the *quartiles*.

.. code-block:: pycon
   :linenos:

   >>> lqr.ratingCategories
    OrderedDict([
    ('m2', ['a1007','a1004','a1009']),
    ('m3', ['a1005','a1010','a1002','a1008','a1006','a1001','a1003'])
    ])
    
We notice above that no new decision alternatives are actually rated in the lowest [0.0-0.25[, respectively highest [0.75- [ quartile classes. Indeed, the rating result is shown, in descending order, as follows:

.. code-block:: pycon
   :name: quartilesRatingResult
   :caption: Showing a quantiles rating result 

   >>> lqr.showRatingByQuantilesRanking()
    *-------- rating by quantiles ranking result ---------
    [0.50 - 0.75[ ['a1005', 'a1010', 'a1002', 'a1008',
                   'a1006', 'a1001', 'a1003']
    [0.25 - 0.50[ ['a1004', 'a1007', 'a1009']
   
The same result may more conveniently be consulted in a browser view via a specialised rating heatmap format ( see :py:meth:`~perfTabs:PerformanceTableau.showHTMLPerformanceHeatmap` method (see :numref:`heatMap1`).

.. code-block:: pycon
   :linenos:

   >>> lqr.showHTMLRatingHeatmap(
   ...            pageTitle='Heatmap of Quartiles Rating',
   ...            Correlations=True,colorLevels=5)

.. figure:: heatMap1.png
    :name: heatMap1
    :alt: heatmap of Absolute Quartiles Rating
    :width: 400 px
    :align: center

    Heatmap of absolute quartiles ranking 
	    
Using furthermore a specialised version of the :py:meth:`~transitiveDigraphs.TransitiveDigraph.exportGraphViz` method allows drawing the same rating result in a Hasse diagram format (see :numref:`normedRatingDigraph`).

.. code-block:: pycon
   :linenos:

   >>> lqr.exportRatingByRankingGraphViz('normedRatingDigraph')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to normedRatingDigraph.dot
     dot -Grankdir=TB -Tpng normedRatingDigraph.dot -o normedRatingDigraph.png

.. figure:: normedRatingDigraph.png
    :name: normedRatingDigraph
    :alt: drawing of absolute Quartiles Rating Digraph
    :width: 500 px
    :align: center

    Absolute quartiles rating digraph

We may now answer the **absolute rating decision problem** stated at the beginning. Decision alternative *a1001* and alternative *a1010* (see below) are both rated into the same quartile **Q3** class (see :numref:`normedRatingDigraph`), even if the *Copeland* ranking, obtained from the underlying strict outranking digraph (see :numref:`heatMap1`), suggests that alternative *a1010* is effectively *better performing than* alternative *a1001*. 

   ============= ======== ======== ======== ======== ======== ======== ======== 
     Criterion      b1       b2       b3       b4       b5       c1      c2
   ============= ======== ======== ======== ======== ======== ======== ========
       weight        2        2        2        2        2        5       5
   ------------- -------- -------- -------- -------- -------- -------- --------
      *a1001*      37.0       2        2      61.0     31.0      -4    -40.0   
      *a1010*      32.0       9        6      55.0     51.0      -4    -35.0
   ============= ======== ======== ======== ======== ======== ======== ========

A preciser rating result may indeed be achieved when using **deciles** instead of *quartiles* for estimating the historical marginal cumulative distribution functions.

.. code-block:: pycon
   :linenos:
   :name: decilesRating
   :caption: Absolute deciles rating result 	  

   >>> pq1 = PerformanceQuantiles(tp, numberOfBins = 'deciles',
   ...                 LowerClosed=True)

   >>> pq1.updateQuantiles(newTab,historySize=None)
   >>> lqr1 = RatingByLearnedQuantilesDigraph(pq1,newActions,rankingRule='best')
   >>> lqr1.showRatingByQuantilesRanking()
    *-------- Deciles rating result ---------
    [0.60 - 0.70[ ['a1005', 'a1010', 'a1008', 'a1002']
    [0.50 - 0.60[ ['a1006', 'a1001', 'a1003']
    [0.40 - 0.50[ ['a1007', 'a1004']
    [0.30 - 0.40[ ['a1009']

Compared with the quartiles rating result, we notice in :numref:`decilesRating` that the seven alternatives (*a1001*, *a1002*, *a1003*, *a1005*, *a1006*, *a1008* and *a1010*), rated before into the third quartile class [0.50-0.75[, are now divided up: alternatives *a1002*, *a1005*, *a1008* and *a1010* attain now the 7th decile class [0.60-0.70[, whereas alternatives *a1001*, *a1003* and *a1006* attain only the 6th decile class [0.50-0.60[. Of the three *Q2* [0.25-0.50[ rated alternatives (*a1004*, *a1007* and *a1009*), alternatives *a1004* and *a1007* are now rated into the 5th decile class [0.40-0.50[ and *a1009* is lowest rated into the 4th decile class [0.30-0.40[.

A browser view may again more conveniently illustrate this refined rating result (see :numref:`heatMap2`).

.. code-block:: pycon

   >>> lqr1.showHTMLRatingHeatmap(
   ...       pageTitle='Heatmap of the deciles rating',
   ...       colorLevels=5, Correlations=True)

.. figure:: heatMap2.png
    :name: heatMap2
    :alt: Heatmap of absolute deciles rating
    :width: 400 px
    :align: center

    Heatmap of absolute deciles rating 

In this *deciles* rating, decision alternatives *a1001* and *a1010* are now, as expected, rated in the *6th* decile (D6), respectively in the *7th* decile (D7).

To avoid having to recompute performance deciles from historical data when wishing to refine a rating result, it is useful, depending on the actual size of the historical data, to initially compute performance quantiles with a relatively high number of bins, for instance *dodeciles* or *centiles*. It is then possible to correctly interpolate *quartiles* or *deciles* for instance, when constructing the rating digraph. 

.. code-block:: pycon
   :linenos:
   :name: interpolatedQuartilesRating
   :caption: From deciles interpolated quartiles rating result 	  

   >>> lqr2 = RatingByLearnedQuantilesDigraph(pq1,newActions,
   ...                   quantiles='quartiles')
   >>> lqr2.showRatingByQuantilesRanking()
    *-------- Deciles rating result ---------
    [0.50 - 0.75[ ['a1005', 'a1010', 'a1002', 'a1008',
                   'a1006', 'a1001', 'a1003']
    [0.25 - 0.50[ ['a1004', 'a1007', 'a1009']

With the *quantiles* parameter (see :numref:`interpolatedQuartilesRating` Line 2), we may recover by interpolation the same quartiles rating as obtained directly with historical performance quartiles (see :numref:`quartilesRatingResult`). Mind that a correct interpolation of quantiles from a given cumulative distribution function requires more or less uniform distributions of observations in each bin. 

More generally, in the case of industrial production monitoring problems, for instance, where large volumes of historical performance data may be available, it may be of interest to estimate even more precisely the marginal cumulative distribution functions, especially when **tail** rating results, i.e. distinguishing **very best**, or **very worst** multiple criteria performances, become a critical issue. Similarly, the *historySize* parameter may be used for monitoring on the fly **unstable** random multiple criteria performance data.  	

Back to :ref:`Content Table <Tutorial-label>`   

---------------------

.. _LinearVoting-Tutorial-label:

Computing the winner of a ranked voting election
------------------------------------------------

Ranked voting is an efficient voting system that strongly inhibits evil war-like election campaigns by automatically making highly divisive candidates unfit for winning any election. Only multi-partisan popular candidates have, with such a ranked voting procedure, a positive chance to eventually win an election.

.. contents:: 
	:depth: 2
	:local:

Linear voting profiles
``````````````````````

The :py:mod:`votingProfiles` module provides resources for handling ranked voting election results [ADT-L2]_, like the :py:class:`~votingProfiles.LinearVotingProfile` class. We consider an election involving a finite set of candidates and finite set of weighted voters, who express their voting preferences in a complete linear ranking (without ties) of the candidates. The data is internally stored in two ordered dictionaries, one for the voters and another one for the candidates. The linear ballots are stored in a standard dictionary.

.. code-block:: python
   :linenos:

    candidates = OrderedDict([('c1',...), ('c2',...), ('c3', ...), ...}
    voters = OrderedDict([('v1',{'weight':10}), ('v2',{'weight':3}), ...}
    ## each voter specifies a linearly ranked list of candidates
    ## from the best to the worst (without ties
    linearBallot = {
    'v1' : ['c2','c3','c1', ...],
    'v2' : ['c1','c2','c3', ...],
    ...
    }

The module provides a :py:class:`~votingProfiles.RandomLinearVotingProfile` class for generating random instances of the :py:class:`~votingProfiles.LinearVotingProfile` class. In an interactive Python session we may obtain for the election of 3 candidates by 5 voters the following result.

.. code-block:: pycon
   :name: randomProfile1
   :caption: Example of random linear voting profile 
   :linenos:
   :emphasize-lines: 10-12

   >>> from votingProfiles import RandomLinearVotingProfile
   >>> v = RandomLinearVotingProfile(numberOfVoters=5,
   ...                   numberOfCandidates=3,
   ...                   RandomWeights=True,seed=5)
   >>> v.candidates
    OrderedDict([ ('c1',{'name':'c1}), ('c2',{'name':'c2'}),
                  ('c3',{'name':'c3'}) ])
   >>> v.voters
    OrderedDict(
    [('v1',{'weight': 5}), ('v2':{'weight': 3}), 
     ('v3',{'weight': 3}), ('v4':{'weight': 5}), 
     ('v5',{'weight': 1})])

Notice that in this random example, the five voters are weighted (see :numref:`randomProfile1` Lines 10-12). Their linear ballots can be viewed with the :py:func:`~votingProfiles.LinearVotingProfile.showLinearBallots` method.

.. code-block:: pycon
   :linenos:

   >>> v.showLinearBallots()
    voters(weight) candidates rankings
     v1(5):	 ['c3', 'c1', 'c2']
     v2(3):	 ['c2', 'c1', 'c3']
     v3(3):	 ['c2', 'c3', 'c1']
     v4(5):	 ['c1', 'c3', 'c2']
     v5(1):	 ['c3', 'c2', 'c1']
    # voters:  17

Editing of the linear voting profile may be achieved by storing the data in a file, edit it, and reload it again.

.. code-block:: pycon

   >>> v.save(fileName='tutorialLinearVotingProfile1')
    *--- Saving linear profile in file: <tutorialLinearVotingProfile1.py> ---*
   >>> from votingProfiles import LinearVotingProfile
   >>> v = LinearVotingProfile('tutorialLinearVotingProfile1')

Computing the winner
````````````````````

We may easily compute **uni-nominal votes**, i.e. how many times a candidate was ranked first, and see who is consequently the **simple plurality** winner(s) in this election.

.. code-block:: pycon
   :linenos:

   >>> v.computeUninominalVotes()
    {'c1': 5, 'c2': 6, 'c3': 6}
   >>> v.computeSimpleMajorityWinner()
    ['c2','c3']

As we observe no absolute majority (9/17) of votes for any of the three candidate, we may look for the **instant runoff** winner instead (see [ADT-L2]_).

.. code-block:: pycon
   :name: instantRunOff
   :caption: Example Instant Run Off Winner

   >>> v.computeInstantRunoffWinner(Comments=True)
    Total number of votes =  17.000
    Half of the Votes =  8.50
    ==> stage =  1
       remaining candidates ['c1', 'c2', 'c3']
       uninominal votes {'c1': Decimal('5'),
                         'c2': Decimal('6'),
			 'c3': Decimal('6')}
       minimal number of votes =  5
       maximal number of votes =  6
       candidate to remove =  c1
       remaining candidates =  ['c2', 'c3']
    ==> stage =  2
       remaining candidates ['c2', 'c3']
       uninominal votes {'c2': Decimal('6'), 'c3': Decimal('11')}
       minimal number of votes =  6
       maximal number of votes =  11
       candidate c3 obtains an absolute majority
    ['c3']

In stage 1, no candidate obtains an absolute majority of votes. Candidate *c1* obtains the minimal number of votes (5/17) and is, hence, eliminated. In stage 2, candidate *c3* obtains an absolute majority of the votes (11/17) and is eventually elected (see :numref:`instantRunOff`).

We may also follow the *Chevalier de Borda*'s advice and, after a **rank analysis** of the linear ballots, compute the **Borda score** -the average rank- of each candidate and hence determine the *Borda* **winner(s)**.

.. code-block:: pycon
   :name: BordaScores
   :caption: Example of *Borda* rank scores
   :linenos:

>>> v.computeRankAnalysis()
 {'c1': [5, 8, 4],
  'c2': [6, 1, 10],
  'c3': [6, 8, 3]}
>>> v.computeBordaScores()
 OrderedDict({'c3': {'BordaScore': 31, 'averageBordaScore': 1.82},
              'c1': {'BordaScore': 33, 'averageBordaScore': 1.94},
	      'c2': {'BordaScore': 38, 'averageBordaScore': 2.24}})
>>> v.computeBordaWinners()
['c3']

Candidate *c3* obtains the minimal *Borda* score, followed by candidate *c1* and finally candidate *c2* (see :numref:`BordaScores`). The corresponding *Borda* **rank analysis table** may be printed out with a corresponding :py:meth:`~votingProfiles.LinearVotingProfile.show` command.

.. code-block:: pycon
   :name: rankAnalysis
   :caption: Rank analysis example
   :linenos:

   >>> v.showRankAnalysisTable()
    *----  Borda rank analysis tableau -----*
    candi- | alternative-to-rank |      Borda
    dates  |   1     2     3     | score  average
    -------|------------------------------------
      'c3' |   6     8     3     |  31     1.82
      'c1' |   5     8     4     |  33     1.94
      'c2' |   6     1    10     |  38     2.24

In our randomly generated election results, we are lucky: the instant runoff winner and the *Borda* winner both are candidate *c3* (see :numref:`instantRunOff` and :numref:`rankAnalysis`). However, we could also follow the *Marquis de Condorcet*'s advice, and compute the **majority margins** obtained by voting for each individual pair of candidates.

The *Condorcet* winner
``````````````````````

For instance, candidate *c1* is ranked ten times before and seven times behind candidate *c2*. Hence the corresponding **majority margin** *M(c1,c2)* is 10 - 7 = 3. These *majority margins* define on the set of candidates what we call the **majority margins digraph**. The :py:class:`~votingProfiles.MajorityMarginsDigraph` class (a specialization of the :py:class:`~digraphs.Digraph` class) is available for handling such kind of digraphs.

.. code-block:: pycon
   :name: condorcetDigraph
   :caption: Example of *Majority Margins* digraph
   :linenos:
   :emphasize-lines: 23-28

   >>> from votingProfiles import MajorityMarginsDigraph
   >>> cdg = MajorityMarginsDigraph(v,IntegerValuation=True)
   >>> cdg
    *------- Digraph instance description ------*
    Instance class      : MajorityMarginsDigraph
    Instance name       : rel_randomLinearVotingProfile1
    Digraph Order       : 3
    Digraph Size        : 3
    Valuation domain    : [-17.00;17.00]
    Determinateness (%) : 58.82
    Attributes          : ['name', 'actions', 'voters',
                           'ballot', 'valuationdomain',
			   'relation', 'order',
			   'gamma', 'notGamma']
   >>> cdg.showAll()
    *----- show detail -------------*
    Digraph          : rel_randLinearVotingProfile1
    *---- Actions ----*
    ['c1', 'c2', 'c3']
    *---- Characteristic valuation domain ----*
    {'max': Decimal('17.0'), 'med': Decimal('0'),
     'min': Decimal('-17.0'), 'hasIntegerValuation': True}
    * ---- majority margins -----
       M(x,y)   |  'c1'	  'c2'  'c3'	  
      ----------|-------------------
        'c1'    |    0     3     -1	 
        'c2'    |   -3     0     -5	 
        'c3'    |    1     5      0	 
    Valuation domain: [-17;+17]

Notice that in the case of linear voting profiles, majority margins always verify a zero sum property: *M(x,y)* + *M(y,x)* = 0 for all candidates *x* and *y* (see :numref:`condorcetDigraph` Lines 26-28). This is not true in general for arbitrary voting profiles. The *majority margins* digraph of linear voting profiles defines in fact a *weak tournament* and belongs, hence, to the class of *self-codual* bipolar-valued digraphs ([13]_).
    
Now, a candidate *x*, showing a positive majority margin *M(x,y)*, is beating candidate *y*  with an absolute majority in a pairwise voting. Hence, a candidate showing only positive terms in her row in the *majority margins* digraph relation table, beats all other candidates with absolute majority of votes. *Condorcet* recommends to declare this candidate (is always unique, why?) the winner of the election. Here we are lucky, it is again candidate *c3* who is hence the **Condorcet winner** (see :numref:`condorcetDigraph` Line 26).

.. code-block:: pycon
   :linenos:

   >>> cdg.computeCondorcetWinners()
    ['c3']  
    
By seeing the majority margins like a *bipolar-valued characteristic function* of a global preference relation defined on the set of candidates, we may use all operational resources of the generic :py:class:`~digraphs.Digraph` class (see :ref:`Digraphs-Tutorial-label`), and especially its :py:meth:`~digraphs.Digraph.exportGraphViz` method [1]_, for visualizing an election result.

.. code-block:: pycon
   :linenos:

   >>> cdg.exportGraphViz(fileName='tutorialLinearBallots')
   *---- exporting a dot file for GraphViz tools ---------*
   Exporting to tutorialLinearBallots.dot
   dot -Grankdir=BT -Tpng tutorialLinearBallots.dot -o tutorialLinearBallots.png

.. Figure:: tutorialLinearBallots.png
   :name: tutorialLinearBallots
   :width: 200 px
   :align: center

   Visualizing an election result

In :numref:`tutorialLinearBallots` we notice that the *majority margins* digraph from our example linear voting profile gives a *linear order* of the candidates: ['c3', 'c1', 'c2], the same actually as given by the *Borda* scores (see :numref:`BordaScores`). Yet, this is by far not generally the case. Usually, when aggregating linear ballots, there appear **cyclic** social preferences.

Cyclic social preferences
`````````````````````````

Let us consider for instance the following linear voting profile and construct the corresponding majority margins digraph.

.. code-block:: pycon
   :name: linearVotingProfile2
   :caption: Example of cyclic social preferences 	  
   :linenos:
   :emphasize-lines: 17-21

   >>> v.showLinearBallots()
    voters(weight)	 candidates rankings
    v1(1): 	 ['a1', 'a3', 'a5', 'a2', 'a4']
    v2(1): 	 ['a1', 'a2', 'a4', 'a3', 'a5']
    v3(1): 	 ['a5', 'a2', 'a4', 'a3', 'a1']
    v4(1): 	 ['a3', 'a4', 'a1', 'a5', 'a2']
    v5(1): 	 ['a4', 'a2', 'a3', 'a5', 'a1']
    v6(1): 	 ['a2', 'a4', 'a5', 'a1', 'a3']
    v7(1): 	 ['a5', 'a4', 'a3', 'a1', 'a2']
    v8(1): 	 ['a2', 'a4', 'a5', 'a1', 'a3']
    v9(1): 	 ['a5', 'a3', 'a4', 'a1', 'a2']
   >>> cdg = MajorityMarginsDigraph(v)
   >>> cdg.showRelationTable()
    * ---- Relation Table -----
      S   |  'a1'   'a2'   'a3'	  'a4'	  'a5'	  
    ------|----------------------------------------
    'a1'  |   -     0.11  -0.11	 -0.56	 -0.33	 
    'a2'  | -0.11    -	   0.11	  0.11	 -0.11	 
    'a3'  |  0.11  -0.11    -	 -0.33	 -0.11	 
    'a4'  |  0.56  -0.11   0.33	   -	  0.11	 
    'a5'  |  0.33   0.11   0.11	 -0.11	   -	 
    
Now, we cannot find any completely positive row in the relation table (see :numref:`linearVotingProfile2` Lines 17 - ). No one of the five candidates is beating all the others with an absolute majority of votes. There is no *Condorcet* winner anymore. In fact, when looking at a graphviz drawing of this *majority margins* digraph, we may observe *cyclic* preferences, like (*a1* > *a2* > *a3* > *a1*) for instance (see :numref:`cyclicSocialPreferences`).

.. code-block:: pycon
   :linenos:

   >>> cdg.exportGraphViz('cycles')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to cycles.dot
    dot -Grankdir=BT -Tpng cycles.dot -o cycles.png

.. Figure:: cycles.png
   :name: cyclicSocialPreferences	    
   :width: 200 px
   :align: center

   Cyclic social preferences
	   
But, there may be many cycles appearing in a *majority margins* digraph, and, we may detect and enumerate all minimal chordless circuits in a Digraph instance with the :py:func:`~digraphs.Digraph.computeChordlessCircuits` method.

.. code-block:: pycon
   :linenos:

   >>> cdg.computeChordlessCircuits()
    [(['a2', 'a3', 'a1'], frozenset({'a2', 'a3', 'a1'})), 
     (['a2', 'a4', 'a5'], frozenset({'a2', 'a5', 'a4'})), 
     (['a2', 'a4', 'a1'], frozenset({'a2', 'a1', 'a4'}))]

*Condorcet* 's approach for determining the winner of an election is hence *not decisive* in all circumstances and we need to exploit more sophisticated approaches for finding the winner of the election on the basis of the majority margins of the given linear ballots (see the tutorial on :ref:`ranking with multiple incommensurable criteria <Ranking-Tutorial-label>` and [BIS-2008]_). 

Many more tools for exploiting voting results are available like the browser heat map view on voting profiles (see the technical documentation of the :py:mod:`votingProfiles` module).

.. code-block:: pycon
   :name: votingHeatmap
   :caption: Example linear voting heatmap
   :emphasize-lines: 2
   :linenos:

   >>> v.showHTMLVotingHeatmap(rankingRule='NetFlows',
   ...                         Transposed=False)

.. figure:: votingHeatmap.png
   :width: 550 px
   :align: center
   :name: cyclicVoting	   

   Visualizing a linear voting profile in a heatmap format

Notice that the importance weights of the voters are *negative*, which means that the preference direction of the criteria (in this case the individual voters) is *decreasing*, i.e. goes from lowest (best) rank to highest (worst) rank. Notice also, that the compromise *NetFlows* ranking *[a4,a5,a2,a1,a3]*, shown in this heatmap (see :numref:`cyclicVoting`) results in an optimal *ordinal correlation* index of +0.778 with the pairwise majority voting margins (see the Adavanced topic on  :ref:`Ordinal Correlation equals Relational Equivalence <OrdinalCorrelation-Tutorial-label>` and :ref:`Ranking-Tutorial-label`). The number of voters is usually much larger than the number of candidates. In that case, it is better to generate a transposed *voters X candidates* view (see :numref:`votingHeatmap` Line 2) 

On generating realistic random linear voting profiles
`````````````````````````````````````````````````````

By default, the :py:class:`~votingProfiles.RandomLinearVotingProfile` class generates random linear voting profiles where every candidates has the same uniform probabilities to be ranked at a certain position by all the voters. For each voter's random linear ballot is indeed generated  via a uniform shuffling of the list of candidates.

In reality, political election data appear quite different. There will usually be different favorite and marginal candidates for each political party. To simulate these aspects into our random generator, we are using two random exponentially distributed polls of the candidates and consider a bipartisan political landscape with a certain random balance (default theoretical party repartition = 0.50) between the two sets of potential party supporters (see :py:class:`~votingProfiles.LinearVotingProfile` class). A certain theoretical proportion (default = 0.1) will not support any party.

Let us generate such a linear voting profile for an election with 1000 voters and 15 candidates.

.. code-block:: pycon
   :name: linearVotingProfileWithPolls
   :caption: Generating a linear voting profile with random polls 	  
   :linenos:
   :emphasize-lines: 19

   >>> from votingProfiles import RandomLinearVotingProfile
   >>> lvp = RandomLinearVotingProfile(numberOfCandidates=15,
   ...                                 numberOfVoters=1000,
   ...                                 WithPolls=True,
   ...                                 partyRepartition=0.5,
   ...                                 other=0.1,
   ...                                 seed=0.9189670954954139)
   
   >>> lvp
    *------- VotingProfile instance description ------*
    Instance class   : RandomLinearVotingProfile
    Instance name    : randLinearProfile
    # Candidates     : 15
    # Voters         : 1000
    Attributes       : ['name', 'seed', 'candidates',
                        'voters', 'RandomWeights',
			'sumWeights', 'poll1', 'poll2',
			'bipartisan', 'linearBallot', 'ballot']
   >>> lvp.showRandomPolls()
    Random repartition of voters
     Party_1 supporters : 460 (46.0%)
     Party_2 supporters : 436 (43.6%)
     Other voters       : 104 (10.4%)
    *---------------- random polls ---------------
     Party_1(46.0%) | Party_2(43.6%)|  expected  
    -----------------------------------------------
      a06 : 19.91%  | a11 : 22.94%  | a06 : 15.00%
      a07 : 14.27%  | a08 : 15.65%  | a11 : 13.08%
      a03 : 10.02%  | a04 : 15.07%  | a08 : 09.01%
      a13 : 08.39%  | a06 : 13.40%  | a07 : 08.79%
      a15 : 08.39%  | a03 : 06.49%  | a03 : 07.44%
      a11 : 06.70%  | a09 : 05.63%  | a04 : 07.11%
      a01 : 06.17%  | a07 : 05.10%  | a01 : 05.06%
      a12 : 04.81%  | a01 : 05.09%  | a13 : 05.04%
      a08 : 04.75%  | a12 : 03.43%  | a15 : 04.23%
      a10 : 04.66%  | a13 : 02.71%  | a12 : 03.71%
      a14 : 04.42%  | a14 : 02.70%  | a14 : 03.21%
      a05 : 04.01%  | a15 : 00.86%  | a09 : 03.10%
      a09 : 01.40%  | a10 : 00.44%  | a10 : 02.34%
      a04 : 01.18%  | a05 : 00.29%  | a05 : 01.97%
      a02 : 00.90%  | a02 : 00.21%  | a02 : 00.51%

In this example (see :numref:`linearVotingProfileWithPolls` Lines 19-), we obtain 460 Party_1 supporters (46%), 436 Party_2 supporters (43.6%) and 104 other voters (10.4%). Favorite candidates of *Party_1* supporters, with more than 10%, appear to be *a06* (19.91%), *a07* (14.27%) and *a03* (10.02%). Whereas for *Party_2* supporters, favorite candidates appear to be *a11* (22.94%), followed by *a08* (15.65%), *a04* (15.07%) and *a06* (13.4%). Being *first* choice for *Party_1* supporters and *fourth* choice for *Party_2* supporters, this candidate *a06* is a natural candidate for clearly winning this election game (see :numref:`uninominalWinner`).

.. code-block:: pycon
   :name: uninominalWinner
   :caption: The uninominal election winner 	  
   :linenos:

   >>> lvp.computeSimpleMajorityWinner()
    ['a06']
   >>> lvp.computeInstantRunoffWinner()
    ['a06']  
   >>> lvp.computeBordaWinners()
    ['a06']

Is it also a *Condorcet* winner ? To verify, we start by creating the corresponding *majority margins* digraph *cdg* with the help of the :py:class:`~votingProfiles.MajorityMarginsDigraph` class. The created digraph instance contains 15 *actions* -the candidates- and 105 *oriented* arcs -the *positive* majority margins- (see :numref:`CondorcetWinner` Lines 7-8).

.. code-block:: pycon
   :name: CondorcetWinner
   :caption: A majority margins digraph constructed from a linear voting profile 
   :linenos:
   :emphasize-lines: 7-8

   >>> from votingProfiles import MajorityMarginsDigraph
   >>> cdg = MajorityMarginsDigraph(lvp)
   >>> cdg
    *------- Digraph instance description ------*
    Instance class      : MajorityMarginsDigraph
    Instance name       : rel_randLinearProfile
    Digraph Order       : 15
    Digraph Size        : 104
    Valuation domain    : [-1000.00;1000.00]
    Determinateness (%) : 67.08
    Attributes          : ['name', 'actions', 'voters',
                           'ballot', 'valuationdomain',
			   'relation', 'order',
			   'gamma', 'notGamma']

We may visualize the resulting pairwise majority margins by showing the HTML formated version of the *cdg* relation table in a browser view.

   >>> cdg.showHTMLRelationTable(tableTitle='Pairwise majority margins',
   ...                           relationName='M(x>y)')

.. figure:: majorityMargins.png
   :width: 450 px
   :align: center
   :name: majorityMargins	   

   Browsing the majority margins

In :numref:`majorityMargins`, *light green* cells contain the positive majority margins, whereas *light red* cells contain the negative majority margins. A complete *light green* row reveals hence a *Condorcet* **winner**, whereas a complete *light green* column reveals a *Condorcet* **loser**. We recover again candidate *a06* as *Condorcet* winner ([15]_), whereas the obvious *Condorcet* loser is here candidate *a02*, the candidate with the lowest support in both parties (see :numref:`linearVotingProfileWithPolls` Line 40).

With a same *bipolar* -*first ranked* and *last ranked* candidate- selection procedure, we may *weakly rank* the candidates (with possible ties) by iterating these *first ranked* and *last ranked* choices among the remaining candidates ([BIS-1999]_).

.. code-block:: pycon
   :name: rankingByChoosing
   :caption: Ranking by iterating choosing the *first* and *last* remaining candidates  
   :linenos:
   :emphasize-lines: 2-3,13-14

   >>> cdg.showRankingByChoosing()
    Error: You must first run
     self.computeRankingByChoosing(CoDual=False(default)|True) !
   >>> cdg.computeRankingByChoosing()
   >>> cdg.showRankingByChoosing()
     Ranking by Choosing and Rejecting
      1st first ranked ['a06']
        2nd first ranked ['a11']
	  3rd first ranked ['a07', 'a08']
	    4th first ranked ['a03']
	      5th first ranked ['a01']
	        6th first ranked ['a13']
		  7th first ranked ['a04']
		  7th last ranked ['a12']
	        6th last ranked ['a14']
	      5th last ranked ['a15']
	    4th last ranked ['a09']
	  3rd last ranked ['a10']
        2nd last ranked ['a05']
      1st last ranked ['a02']

Before showing the *ranking-by-choosing* result, we have to compute the iterated bipolar selection procedure (see :numref:`rankingByChoosing` Line 2). The first selection concerns *a06* (first) and *a02* (last), followed by *a11* (first) opposed to *a05* (last), and so on, until there remains at iteration step 7 a last pair of candidates, namely *[a04, a12]* (see Lines 13-14).

Notice furthermore the first ranked candidates at iteration step 3 (see :numref:`rankingByChoosing` Line 9), namely the pair *[a07, a08]*. Both candidates represent indeed conjointly the *first ranked* choice. We obtain here hence a *weak ranking*, i.e. a ranking with a tie.

Let us mention that the *instant-run-off* procedure, we used before (see :numref:`uninominalWinner` Line 3), when operated with a *Comments=True* parameter setting, will deliver a more or less similar *reversed* linear *ordering-by-rejecting* result, namely [*a02*, *a10*, *a14*, *a05*, *a09*, *a13*, *a12*, *a15*, *a04*, *a01*, *a08*, *a03*, *a07*, *a11*, *a06*], ordered from the *last* to the *first* choice.

Remarkable about both these *ranking-by-choosing* or *ordering-by-rejecting* results is the fact that the random voting behaviour, simulated here with the help of two discrete random variables ([16]_), defined respectively by the two party polls, is rendering a ranking that is more or less in accordance with the simulated balance of the polls: -*Party_1* supporters : 460;  *Party_2* supporters: 436 (see :numref:`linearVotingProfileWithPolls` Lines 26-40 third column). Despite a random voting behaviour per voter, the given polls apparently show a *very strong incidence* on the eventual election result. In order to avoid any manipulation of the election outcome, public media are therefore in some countries not allowed to publish polls during the last weeks before a general election.

.. note::

   Mind that the specific *ranking-by-choosing* procedure, we use here on the *majority margins* digraph, operates the selection procedure by extracting at each step *initial* and *terminal* kernels, i.e. NP-hard operational problems (see tutorial :ref:`on computing kernels <Kernel-Tutorial-label>` and [BIS-1999]_); A technique that does not allow in general to tackle voting profiles with much more than 30 candidates. The tutorial on :ref:`ranking <Ranking-Tutorial-label>` provides more adequate and efficient techniques for ranking from pairwise majority margins when a larger number of potential candidates is given.  

.. seealso::

   :ref:`Enhancing social choice procedures <Enhancing-Social-Choice-label>`



Back to :ref:`Content Table <Tutorial-label>`

------------------------

.. _Fair-InterGroup-Pairings-label:

On computing fair intergroup pairings
-------------------------------------

.. contents:: 
	:depth: 1
	:local:
			  
The fair intergroup pairing problem
```````````````````````````````````

.. epigraph::
     **Fairness**: *impartial and just treatment or behaviour without favouritism or discrimination* -- Oxford Languages

A set of persons consists of two groups --group *A* and group *B*-- of equal size *k*. For a social happening, it is requested to build *k* pairs of persons from each group.

In order to guide the matching decisions, each person of group *A* communicates her pairing preferences with a linear ranking of the persons in group *B* and each person of group *B* communicates her pairing preferences with a linear ranking of the persons in group *A*.

The set of all potential matching decisions corresponds to the set of maximal matchings of the complete bipartite graph formed by the two groups *A* and *B*. Its cardinality is factorial *k*.

How to choose now in this possibly huge set the one maximal matching that makes a fair balance of the given individual pairing preferences? To help make this decision we will compute for all maximal matchings a fitness score consisting of their average ordinal correlation index with the given marginal pairing preferences. Eventually we will choose a maximal matching that results in the highest possible fitness score.

Let us consider for instance a set of four persons divided into group A, {*a1*, *a2*}, and group *B*, {*b1*, *b2*}. Person *a1* prefers as partner Person *b2*, and Person *a2* prefers as partner Person *b1*. Reciprocally, Person *b1* prefers Person *a2* over *a1* and Person *b2* finally prefers *a1* over *a2*. There exist only two possible maximal matchings,

     (1) *a1* with *b1* and *a2* with *b2*, or
     (2) *a1* with *b2* and *a2* with *b1*.
	
Making the best matching decision in this setting here is trivial. Choosing matching (1) will result in an ordinal correlation index of -1 for all four persons, whereas matching (2) is in total ordinal concordance with everybody's preferences and will result in an average ordinal correlation index of +1.0.

Can we generalise this approach to larger groups and partially determined ordinal correlation scores?

**Reciprocal linear voting profiles**

Let us consider two groups of size *k* = 5. Individual pairing preferences of the persons in group *A* and group *B* may be randomly generated with *reciprocal* :py:class:`~votingProfiles.RandomLinearVotingProfile` instances called *lvA1* and *lvB1* (see below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5-6,10-11

   >>> from votingProfiles import RandomLinearVotingProfile
   >>> k = 5
   >>> lvA1 = RandomLinearVotingProfile(
   ...         numberOfVoters=k,numberOfCandidates=k,
   ...         votersIdPrefix='a',
   ...         candidatesIdPrefix='b',seed=1)
   >>> lvA1.save('lvA1')
   >>> lvB1 = RandomLinearVotingProfile(
   ...         numberOfVoters=k,numberOfCandidates=k,
   ...         votersIdPrefix='b',
   ...         candidatesIdPrefix='a',seed=2)
   >>> lvB1.save('lvB1')

We may inspect the resulting stored pairing preferences for each person in group *A* and each person in group *B* with the :py:meth:`~votingProfiles.~LinearVotingProfile.showLinearBallots` method [49]_.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6-8,15,17-19

   >>> from votingProfiles import LinearVotingProfile
   >>> lvA1 = LinearVotingProfile('lvA1')
   >>> lvA1.showLinearBallots()
    voters 	      marginal     
   (weight)	 candidates rankings
    a1(1):	 ['b3', 'b4', 'b5', 'b1', 'b2']
    a2(1):	 ['b3', 'b5', 'b4', 'b2', 'b1']
    a3(1):	 ['b4', 'b2', 'b1', 'b3', 'b5']
    a4(1):	 ['b2', 'b4', 'b1', 'b5', 'b3']
    a5(1):	 ['b4', 'b2', 'b3', 'b1', 'b5']
   >>> lvB1 = LinearProfile('lvB1')
   >>> lvB1.showLinearBallots()
    voters 	      marginal     
   (weight)	 candidates rankings
    b1(1):	 ['a3', 'a2', 'a4', 'a5', 'a1']
    b2(1):	 ['a5', 'a3', 'a1', 'a4', 'a2']
    b3(1):	 ['a3', 'a4', 'a1', 'a5', 'a2']
    b4(1):	 ['a3', 'a4', 'a1', 'a2', 'a5']
    b5(1):	 ['a3', 'a4', 'a1', 'a2', 'a5']

With these given individual pairing preferences, there does no more exist a quick trivial matching solution to our pairing problem. Persons *a1* and *a2* prefer indeed to be matched to the same Person *b3*. Worse, Persons *b1*, *b3*, *b4* and *b5* all four want also to be preferably matched to a same Person *a3*, but Person *a3* apparently prefers as partner only Person *b4*.

How to find now a maximal matching that will fairly balance the individual pairing preferences of both groups? To solve this decision problem, we first must generate the potential decision actions, i.e. all potential maximal matchings between group *A* and group *B*.

Generating the set of potential maximal matchings
`````````````````````````````````````````````````

The maximal matchings correspond in fact to the maximal independent sets of edges of the complete bipartite graph linking group *A* to group *B*. To compute this set we will use the :py:class:`~graphs.CompleteBipartiteGraph` class from the :py:mod:`graphs` module (see Lines 3-4 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3-4

   >>> groupA = [p for p in lvA1.voters]
   >>> groupB = [p for p in lvB1.voters]
   >>> from graphs import CompleteBipartiteGraph
   >>> bpg = CompleteBipartiteGraph(groupA,groupB)
   >>> bpg
    *------- Graph instance description ------*
     Instance class   : Graph
     Instance name    : bipartitegraph
     Graph Order      : 10
     Graph Size       : 25
     Valuation domain : [-1.00; 1.00]
     Attributes       : ['name', 'vertices',
                         'verticesKeysA', 'verticesKeysB',
			 'order', 'valuationDomain',
			 'edges', 'size', 'gamma']

Now, the maximal matchings of the bipartte graph *bpg* correspond to the MISs of its line graph *lbpg*. Therefore we use the :py:class:`~graphs.LineGraph` class from the :py:mod:`graphs` module.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 15

   >>> from graphs import LineGraph
   >>> lbpg = LineGraph(bpg)
   >>> lbpg
    *------- Graph instance description ------*
     Instance class   : LineGraph
     Instance name    : line-bipartite_completeGraph_graph
     Graph Order      : 25
     Graph Size       : 100
   >>> lbpg.computeMIS()
   >>> lbpg.showMIS()
    *---  Maximal Independent Sets ---*
     number of solutions:  120
     cardinality distribution
     card.:  [0, 1, 2, 3, 4,  5,  6, 7, 8, 9, 10, ....]
     freq.:  [0, 0, 0, 0, 0, 120, 0, 0, 0, 0,  0, ....]
     stability number :  5
     execution time: 0.01483 sec.
     Results in self.misset

The set of maximal matchings between persons of groups *A* and *B* has cardinality *factorial* 5! = 120 (see Line 15 above) and is stored in attribute *lbpg.misset*. We may for instance print the pairing corresponding to the first maximal matching.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5

   >>> for m in lbpg.misset[0]:
   ...     pair = list(m)
   ...     pair.sort()
   ...     print(pair)
    ['a1', 'b4']
    ['a2', 'b3']
    ['a3', 'b5']
    ['a4', 'b2']
    ['a5', 'b1']

Each maximal matching delivers thus for each person a partially determined ranking. For Person *a1*, for instance, this matching ranks *b4* before all the other persons from group *B* and for Person *b4*, for instance, this matching ranks *a1* before all other persons from group *A*.

How to judge now the global pairing fitness of this matching?

Measuring the fitness of a matching from a personal perspective
```````````````````````````````````````````````````````````````

Below we may reinspect the actual pairing preferences of each person.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 4,15

   >>> lvA1.showLinearBallots()
     voters 	      marginal     
    (weight)	 candidates rankings
     a1(1):	 ['b3', 'b4', 'b5', 'b1', 'b2']
     a2(1):	 ['b3', 'b5', 'b4', 'b2', 'b1']
     a3(1):	 ['b4', 'b2', 'b1', 'b3', 'b5']
     a4(1):	 ['b2', 'b4', 'b1', 'b5', 'b3']
     a5(1):	 ['b4', 'b2', 'b3', 'b1', 'b5']
   >>> lvB1.showLinearBallots()
     voters 	      marginal     
    (weight)	 candidates rankings
     b1(1):	 ['a3', 'a2', 'a4', 'a5', 'a1']
     b2(1):	 ['a5', 'a3', 'a1', 'a4', 'a2']
     b3(1):	 ['a3', 'a4', 'a1', 'a5', 'a2']
     b4(1):	 ['a3', 'a4', 'a1', 'a2', 'a5']
     b5(1):	 ['a3', 'a4', 'a1', 'a2', 'a5']

In the first matching shown in the previous Listing, Person *a1* is for instance matched with Person *b4*, which was her second choice. Whereas for Person *b4* the match with Person *a1* is only her third choice.

For a given person, we may hence compute the ordinal correlation --the relative number of correctly ranked persons minus the relative number of incorrectly ranked persons-- between the partial ranking defined by the given matching and the individual pairing preferences, just ignoring the indeterminate comparisons.

For Person *a1*, for instance, the matching ranks *b4* before all the other persons from group *B* whereas *a1*'s individual preferences rank *b4* second behind *b3*. We observe hence 3 correctly ranked persons --*b5*, *b1* and *b2*-- minus 1 incorrectly ranked person --*b3*-- out of four determined comparisons. The resulting ordinal correlation index amounts to (3-1)/4 = +0.5. 

For Person *b4*, similarly, we count 2 correctly ranked persons --*a2* and *a5*-- and 2 incorrectly ranked persons --*a3* and *a4*-- out of the four determined comparisons. The resulting ordinal correlation amounts hence to (2-2)/4 = 0.0

For a given maximal matching we obtain thus 10 ordinal correlation indexes, one for each person in both groups. And, we may now score the global fitness of a given matching by computing the average over all the individual ordinal correlation indexes observed in group *A* and group *B*.


Computing the fairest intergroup pairing
````````````````````````````````````````
The :py:mod:`pairings` module provides the :py:class:`~pairings.FairestInterGroupPairing` class for solving, following this way, a given pairing problem of tiny order 5 (see below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2,8-11

   >>> from pairings import FairestInterGroupPairing
   >>> fp = FairestInterGroupPairing(lvA1,lvB1)
   >>> fp
    *------- FairPairing instance description ------*
     Instance class      : FairestInterGroupPairing
     Instance name       : pairingProblem
     Groups A and B size : 5
     Attributes          : ['name', 'order', 'vpA', 'vpB',
                            'pairings', 'matching',
		       	    'vertices', 'valuationDomain',
			    'edges', 'gamma', 'runTimes']

The class takes as input two reciprocal :py:class:`~votingProfiles.VotingProfile` objects describing the individual pairing preferences of the two groups *A* and *B*  of persons. The class constructor delivers the attributes shown above. *vpA* and *vpB* contain the pairing preferences. The *pairings* attribute gathers all maximal matchings --the potential decision actions-- ordered by decreasing average ordinal correlation with the individual pairing preferences, whereas the *matching* attribute delivers directly the first-ranked maximal matching --*pairings[0][0]*-- and may be consulted as shown in the Listing below. The resulting *fp* object models in fact a :py:class:`~graphs.BipartiteGraph` object where the *vertices* correspond to the set of persons in both groups and the bipartite *edges* model the fairest maximal matching. The :py:meth:`~pairings.FairestInterGroupPairing.showFairestPairing` method prints out the fairest matching.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 11-12,14-15,20-21,23

   >>> fp.showFairestPairing(rank=1,
   ...   WithIndividualCorrelations=True)
    *------------------------------*
    Fairest pairing
     ['a1', 'b3']
     ['a2', 'b5']
     ['a3', 'b1']
     ['a4', 'b4']
     ['a5', 'b2']
    groupA correlations:
     'a1': +1.000
     'a2': +0.500
     'a3':  0.000
     'a4': +0.500
     'a5': +0.500
    group A average correlations (a) : 0.500
    group A standard deviation       : 0.354
    ----
    groupB Correlations:
     'b1': +1.000
     'b2': +1.000
     'b3':  0.000
     'b4': +0.500
     'b5': -0.500
    group B average correlations (b) : 0.400
    group B standard deviation       : 0.652
    ---- 
    Average correlation    : 0.450
    Standard Deviation     : 0.497
    Unfairness |(a) - (b)| : 0.100

Three persons --*a1*, *b1* and *b2*-- get as partner their first choice (+1.0). Four persons --*a2*, *a4*, *a5* and *b4*-- get their second choice (+0.5). Two persons --*a3* and *b3*-- get their third choice (0.0). Person *b5* gets only her fourth choice. Both group get very similar average ordinal correlation results -- +0.500 versus +0.400-- resulting in a low unfairness score (see last Line above)

In this problem we may observe a 2nd-ranked pairing, of same average correlation score +0.450, but with both a larger standard deviation (0.55 versus 0.45) and a larger unfairness score (0.300 versus 0.100). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 11,13,16,21,23,25,28

   >>> fp.showFairestPairing(rank=2,
   ...      WithIndividualCorrelations=True)
    *------------------------------*
    2nd-ranked pairing
    ['a1', 'b3']
    ['a2', 'b5']
    ['a3', 'b4']
    ['a4', 'b1']
    ['a5', 'b2']
    group A correlations:
     'a1': +1.000
     'a2': +0.500
     'a3': +1.000
     'a4': +0.000
     'a5': +0.500
    group A average correlations (a) : 0.600
    group A standard deviation       : 0.418
    ----
    group B correlations:
     'b1': +0.000
     'b2': +1.000
     'b3': +0.000
     'b4': +1.000
     'b5': -0.500
    group B average correlations (b) : 0.300
    group B standard deviation       : 0.671
    ---
    Average correlation    : 0.450
    Standard Deviation     : 0.550
    Unfairness |(a) - (b)| : 0.300

In this second-fairest pairing solution, four persons --*a1*, *a3*, *b2* and *b4*-- get their first choice. Only two persons --*a2* and *a5*-- get their second choice, but three persons --*a4*, *b1* and *b3*-- now only get their third choice. Person *b5* gets unchanged her fourth choice. Despite a same average correlation (+0.45), the distribution of the individual correlations appears less balanced than in the previous solution, as confirmed by the higher standard deviation. In the latter pairing, group *A* shows indeed an average correlation of +3.000/5 = +0.600, whereas group *B* obtains only an average correlation of 1.500/5 = +0.300.

In the previous pairing, group *A* gets a lesser average correlation of +0.500. And, group *B* obtains here a higher average correlation of 2.000/5 = +0.400. Which makes the first-ranked pairing with same average ordinal correlation yet lower standard deviation, an effectively fairer matching decision. 

One may visualise a pairing result with the :py:meth:`~pairings.~InterGroupPairing.exportPairingGraphViz` method (see :numref:`fairPairing` below).

>>> fp.exportPairingGraphViz(fileName='fairPairing',
...                          matching=fp.matching)
 dot -Tpng fairPairing.dot -o fairPairing.png

.. Figure:: fairPairing.png
   :alt: Fairest first-ranked matching
   :name: fairPairing
   :width: 250 px
   :align: center

   Fairest intergroup pairing decision

A matching corresponds in fact to a certain permutation of the positional indexes of the persons in group *B*. We may compute this permutation and construct the corresponding permutation graph.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 9

   >>> permutation = fp.computePermutation(fp.matching)
   >>> from graphs import PermutationGraph
   >>> pg = PermutationGraph(permutation)
   >>> pg
    *------- Graph instance description ------*
     Instance class   : PermutationGraph
     Instance name    : matching-permutation
     Graph Order      : 5
     Permutation      : [3, 5, 1, 4, 2]
     Graph Size       : 6
     Valuation domain : [-1.00; 1.00]
     Attributes       : ['name', 'vertices', 'order',
                         'permutation', 'valuationDomain',
                         'edges', 'size', 'gamma']
   >>> pg.exportPermutationGraphViz(fileName='fairPairingPermutation')
   *---- exporting a dot file for GraphViz tools ---------*
   Exporting to farPairingPermutation.dot
   neato -n -Tpng fairPairingPermutation.dot -o fairPairingPermutation.png

.. Figure:: fairPairingPermutation.png
   :alt: Fairest first-ranked matching's permutation
   :name: fairPairingPermutation
   :width: 250 px
   :align: center

   Fairest pairing's coloured matching diagram

In :numref:`fairPairingPermutation` is shown the coloured matching diagram of the index permutation [3, 5, 1, 4, 2] modelled by the fairest pairing decision.

Mind that our :py:class:`~pairings.FairestInterGroupPairing` class does not provide an efficient algorithm for computing fair pairings; far from it. Our class constructor's complexity is in :math:`O(k!)`, which makes the class totally unfit for solving any real pairing problem even of small size. The class has solely the didactic purpose of giving a first insight into this important and practically relevant decision problem. For efficiently solving this kind of pairing decision problems it is usual professional practice to concentrate the set of potential pairing decisions on *stable* matchings [45]_ .

Fair versus stable pairings
```````````````````````````
In classical economics, where the homo economicus is supposed to ignore any idea of fairness and behave solely in exact accordance with his rational self-interest, a pairing is only considered suitable when there appear no matching *instabilities*. A matching is indeed called *stable* when there does not exist in the matching a couple of pairs such that it may be interesting for both a paired person from group *A* and a paired person from group *B* to abandon their given partners and form together a new pair. Let us consider for instance the following situation,

    | Person *a3* is paired with Person *b1*.
    | Person *b4* is paired with Person *a4*.
    | Person *a3* would rather be with Person *b4*
    | Person *b4* would rather be with Person *a3*

Computing such a *stable* matching may be done with the famous *Gale-Shapley*  algorithm ([43]_, [45]_), available via the :py:class:`~pairings.FairestGaleShapleyMatching` class (see below Line 1).

.. code-block:: pycon
   :linenos:

   >>> from pairings import FairestGaleShapleyMatching
   >>> fgs = FairestGaleShapleyMatching(lvA1,lvB1)
   >>> fgs.showPairing(fgs.matching)
    *-----------*
       Pairing
     ['a1', 'b3']
     ['a2', 'b5']
     ['a3', 'b4']
     ['a4', 'b1']
     ['a5', 'b2']

We have already seen this *Gale-Shapley* pairing solution. It is in fact the 2nd-ranked fairest pairing, discussed in the previous section. Now, is the fact of being *stable* any essential characteristic of a fair pairing solution?

In a Monte Carlo simulation of solving 1000 random pairing problems of order 5, we obtain the following distribution of the actual fairness ranking indexes of the fairest stable matching. 

.. Figure:: distStableFairness.png
   :alt: Distribution of the ranks of the fairest stable matching
   :name: distStableFairness
   :width: 500 px
   :align: center

   Distribution of the fairness rank of the fairest stable matching

In :numref:`distStableFairness` we may notice that only in a bit more than 50% of the cases, the overall fairest matching --of index 0 in the *fp.pairings* list-- is indeed stable.

And the overall fairest matching in our example above is, for instance, *not* a stable matching (see Lines 2-3 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 8-10

   >>> fp.isStableMatching(fp.matching,Comments=True)
    *------------------------------*
    ['a1', 'b3']
    ['a2', 'b5']
    ['a3', 'b1']
    ['a4', 'b4']
    ['a5', 'b2']
      is unstable!
    a3 b4 <-- b1: rank improvement 0 --> 2
    b4 a3 <-- a4: rank improvement 0 --> 1

If we resolve its unstable pairs --[*a3*, *b1*] --> [*a3*, *b4*] , and [*a4*, *b4*] --> [*a4*, *b1*]-- we recover the previous *Gale-Shapley* solution, i.e the 2nd-fairest pairing solution (see above).

**Unfairness of the Gale-Shapley solution**

The *Gale-Shapley* algorithm is actually based on an asymmetrical handling of the two groups of persons by distinguishing a matches proposing group. In our implementation here [44]_, it is group *A*. Now, the proposing group gets by the *Gale-Shapley* algorithm the best possible average group correlation, but of costs of the non-proposing group who gets the worst possible average group correlation in any stable matching [45]_. We may check as follows this unfair result on the previous *Gale-Shapley* solution.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 10-13,15

   >>> fgs.showMatchingFairness(fgs.matching,
   ...        WithIndividualCorrelations=True)
    *------------------------------*
    ['a1', 'b3']
    ['a2', 'b5']
    ['a3', 'b4']
    ['a4', 'b1']
    ['a5', 'b2']
    -----
    group A correlations:
     'a1': +1.000
     'a2': +0.500
     'a3': +1.000
     'a4': +0.000
     'a5': +0.500
    group A average correlations (a) : 0.600
    group A standard deviation       : 0.418
    -----
    group B correlations:
     'b1': +0.000
     'b2': +1.000
     'b3': +0.000
     'b4': +1.000
     'b5': -0.500
    group B average correlations (b) : 0.300
    group B standard deviation       : 0.671
    -----
    Average correlation    : 0.450
    Standard Deviation     : 0.550
    Unfairness |(a) - (b)| : 0.300

Four persons out of five from group *A* are matched to their first or second choices. When reversing the order of the given linear voting profiles *lvA1* and *lvB1*, we obtain a second *Gale-Shapley* solution *gs2* favouring this time the persons in group *B*.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 21-25,29-31

   >>> gs2 = fgs.computeGaleShapleyMatching(Reverse=True)
   >>> fgs.showMatchingFairness(gs2,
   ...     WithIndividualCorrelations=True)
    *------------------------------*
    ['a1', 'b3']
    ['a2', 'b1']
    ['a3', 'b4']
    ['a4', 'b5']
    ['a5', 'b2']
    -----
    group A correlations:
     'a1': +1.000
     'a2': -1.000
     'a3': +1.000
     'a4': -0.500
     'a5': +0.500
    group A average correlations (a) : 0.200
    group A standard deviation       : 0.908
    -----
    group B correlations:
     'b1': +0.500
     'b2': +1.000
     'b3': +0.000
     'b4': +1.000
     'b5': +0.500
    group B average correlations (b) : 0.600
    group B standard deviation       : 0.418
    -----
    Average correlation    : 0.400
    Standard Deviation     : 0.699
    Unfairness |(a) - (b)| : 0.400

In this reversed *Gale-Shapley* pairing solution, it is indeed the group *B* that appears now better served. Yet, it is necessary to notice now, besides the even more unbalanced group average correlations, the lower global average correlation (+0.400 compared to +0.450) coupled with both an even higher standard deviation (0.699 compared to 0.550) and a higher unfairness score (0.400 versus 0.300).

It may however also happen that both *Gale-Shapley* matchings, as well as the overall fairest one, are a same unique fairest pairing solution. This is for instance the case when considering the following example of reciprocal *lvA2* and *lvB2* profiles [49]_ .

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5,7-8,15,17-18,21,24,26-27,36-37

   >>> lvA2 = LinearVotingProfiles('lvA2')		     
   >>> lvA2.showLinearBallots()
    voters 	      marginal     
    (weight)	 candidates rankings
    a1(1):	 ['b1', 'b5', 'b2', 'b4', 'b3']
    a2(1):	 ['b4', 'b3', 'b5', 'b2', 'b1']
    a3(1):	 ['b3', 'b5', 'b1', 'b2', 'b4']
    a4(1):	 ['b4', 'b2', 'b5', 'b3', 'b1']
    a5(1):	 ['b5', 'b2', 'b3', 'b4', 'b1']
    # voters:  5
   >>> lvB2 = LinearVotingProfile('lvB2')
   >>> lvB2.showLinearBallots()
    voters 	      marginal     
    (weight)	 candidates rankings
    b1(1):	 ['a1', 'a2', 'a5', 'a3', 'a4']
    b2(1):	 ['a2', 'a5', 'a3', 'a4', 'a1']
    b3(1):	 ['a3', 'a4', 'a1', 'a5', 'a2']
    b4(1):	 ['a4', 'a1', 'a2', 'a3', 'a5']
    b5(1):	 ['a2', 'a1', 'a5', 'a3', 'a4']
    # voters:  5
   >>> fp = FairestInterGroupPairing(lvA2,lvB2,StableMatchings=True)
   >>> fp.showMatchingFairness()
    *------------------------------*
    ['a1', 'b1']
    ['a2', 'b5']
    ['a3', 'b3']
    ['a4', 'b4']
    ['a5', 'b2']
    group A average correlations (a) : 0.700
    group A standard deviation       : 0.447
    group B average correlations (b) : 0.900
    group B standard deviation       : 0.224
    Average correlation    : 0.800
    Standard Deviation     : 0.350
    Unfairness |(a) - (b)| : 0.200
   >>> print('Index of stable matchings:'. fp.stableIndex)
    Index of stable matchings: [0]

In this case, the individual pairing preferences lead easily to the overall fairest pairing (see above). Indeed, three couples out of 5, namely [*a1*, *b1*], [*a3*, *b3*] and [*a4*, *b4*], do share their mutual first choices. For the remaining couples -- [*a2*, *b5*] and [*a5*, *b2*]-- the fairest matching gives them their third and first, respectively their first and second choice. Furthermore, their exists only one stable matching and it is actually the overall fairest one. When setting the *StableMatchings* flag of the :py:class:`~pairings.FairestInterGroupPairing` class to *True*, we get the *stableIndex* list with the actual index numbers of all stable maximal matchings (see Lines 19 and 34-35).

But the contrary may also happen. Below we show individual pairing preferences --stored in files *lvA3.py* and *lvB3.py*-- for which the *Gale-Shapley* algorithm is not delivering a satisfactory pairing solution [49]_.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 7,10,19,22

   >>> from votingProfiles import LinearVotingProfile
   >>> lvA3 = LinearVotingProfile('lvA3')
   >>> lvA3.showLinearBallots()
    voters 	      marginal     
    (weight)	 candidates rankings
     a1(1):  ['b5', 'b6', 'b4', 'b3', 'b1', 'b2']
     a2(1):  ['b6', 'b1', 'b4', 'b5', 'b3', 'b2']
     a3(1):  ['b6', 'b3', 'b4', 'b1', 'b5', 'b2']
     a4(1):  ['b3', 'b4', 'b2', 'b6', 'b5', 'b1']
     a5(1):  ['b3', 'b4', 'b5', 'b1', 'b6', 'b2']
     a6(1):  ['b3', 'b5', 'b1', 'b6', 'b4', 'b2']
      # voters:  6
   >>> lvB3 = LinearVotingProfile('lvB3')
   >>> lvB3.showLinearBallots()
    voters 	      marginal     
    (weight)	 candidates rankings
     b1(1):  ['a3', 'a4', 'a6', 'a1', 'a5', 'a2']
     b2(1):  ['a6', 'a4', 'a1', 'a3', 'a5', 'a2']
     b3(1):  ['a3', 'a2', 'a4', 'a1', 'a6', 'a5']
     b4(1):  ['a4', 'a2', 'a5', 'a6', 'a1', 'a3']
     b5(1):  ['a4', 'a2', 'a3', 'a6', 'a1', 'a5']
     b6(1):  ['a4', 'a3', 'a1', 'a5', 'a6', 'a2']
      # voters:  6

The individual pairing preferences are very contradictory. For instance, Person's *a2* first choice is *b6* whereas Person *b6* dislikes Person *a2* most. Similar situation is given with Persons *a5* and *b3*.

In this pairing problem there does exist only one matching which is actually stable and it is a very unfair pairing. Its fairness index is 140 (see Line 3-4 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3-4,19-21,27-32
		   
   >>> fp = FairestInterGroupPairing(lvA3,lvB3,
   ...                  StableMatchings=True)
   >>> fp.stableIndex
    [140]
   >>> g1 = fp.computeGaleShapleyMatching()
   >>> fp.showMatchingFairness(g1,
   ...              WithIndividualCorrelations=True)
   *------------------------------*
    ['a1', 'b1']
    ['a2', 'b4']
    ['a3', 'b6']
    ['a4', 'b3']
    ['a5', 'b2']
    ['a6', 'b5']
   ------ 
   group A correlations:
    'a1': -0.600
    'a2': +0.200
    'a3': +1.000
    'a4': +1.000
    'a5': -1.000
    'a6': +0.600
   group A average correlation (a) : 0.200
   group A standard deviation      : 0.839
   -----
   group B correlations:
    'b1': -0.200
    'b2': -0.600
    'b3': +0.200
    'b4': +0.600
    'b5': -0.200
    'b6': +0.600
   group B average correlation (b) : 0.067
   group B standard deviation      : 0.484
   -----
   Average correlation    : 0.133
   Standard Deviation     : 0.657
   Unfairness |(a) - (b)| : 0.133

Indeed, both group correlations are very weak and show furthermore high standard deviations. Five out of the twelve persons obtain a negative correlation with their respective pairing preferences. Only two persons from group *A* --*a3* and *a4*-- get their first choice, whereas Person *a5* is matched with her least preferred partner (see Lines 19-21). In group *B*, no apparent attention is put on choosing interesting partners (see Lines 27-32). 

The fairest matching looks definitely more convincing.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 13,18,28

   >>> fp.showMatchingFairness(fp.matching,
   ...     WithIndividualCorrelations=True)
   *------------------------------*
    ['a1', 'b6']
    ['a2', 'b5']
    ['a3', 'b3']
    ['a4', 'b2']
    ['a5', 'b4']
    ['a6', 'b1']
    -----
    group A correlations:
     'a1': +0.600
     'a2': -0.200
     'a3': +0.600
     'a4': +0.200
     'a5': +0.600
     'a6': +0.200
    group A average correlation (a) : 0.333
    group A standard deviation      : 0.327
    ----- 
    group B correlations:
     'b1': +0.200
     'b2': +0.600
     'b3': +1.000
     'b4': +0.200
     'b5': +0.600
     'b6': +0.200
    group B average correlation (b) : 0.467
    group B standard deviation      : 0.327
    -----
    Average correlation    : 0.400
    Standard Deviation     : 0.319
    Unfairness |(a) - (b)| : 0.133

Despite the very contradictory individual pairing preferences and a same unfairness score, only one person, namely *a2*, obtains here a choice in negative correlation with her preferences (see Line 13). The group correlations and standard deviations are furthermore very similar (lines 18 and 28).  

The fairest solution is however far from being stable. With three couples of pairs that are potentially unstable, the first and stable unique *Gale-Shapley* matching is with its fairness index 140 indeed far behind many fairer pairing solutions (see below).

.. code-block:: pycon
   :linenos:

   >>> fp.isStableMatching(fp.matching,Comments=True)
    Unstable match:  Pair(groupA='a4', groupB='b2')
                     Pair(groupA='a5', groupB='b4')
      a4 b2 <-- b4
      b4 a5 <-- a4
    Unstable match:  Pair(groupA='a2', groupB='b5')
                     Pair(groupA='a5', groupB='b4')
      a2 b5 <-- b4
      b4 a5 <-- a2
    Unstable match:  Pair(groupA='a3', groupB='b3')
                     Pair(groupA='a1', groupB='b6')
      a3 b3 <-- b6
      b6 a1 <-- a3

How likely is it to obtain such an unfair *Gale-Shapley* matching? With our Monte Carlo simulation of 1000 random pairing problems of order 5, we may empirically check the likely fairness index of the fairest of both *Gale-Shapley* solutions.  

.. Figure:: distGSFairness.png
   :alt: Distribution of the index of the fairest *Gale-Shapley* matching
   :name: distGSFairness
   :width: 500 px
   :align: center

   Distribution of the fairness index of the fairest *Gale-Shapley* matching

In :numref:`distGSFairness`, we see that the fairest of both *Gale-Shapley* solutions will correspond to the overall fairest pairing (index = 0) in about *36%* out of the 1000 random cases. Yet, it is indeed the complexity in :math:`O(k^2)` of the *Gale-Shapley* algorithm that makes it an interesting alternative to our brute force approach in complexity :math:`O(k!)`.

It is worthwhile noticing furthermore that the number of stable matchings is in general  very small compared to the size of the huge set of potential maximal matchings as shown in :numref:`stableFreq`.

.. Figure:: stableFreq.png
   :alt: Frequency of stable matchings
   :name: stableFreq
   :width: 500 px
   :align: center

   Distribution of the number of stable matchings

In the simulation of 1000 random pairing problems of order 5, we observe indeed never more than seven stable matchings and the expected number of stable matchings is between one and two out of 120. It could therefore be opportune to limit our potential set of maximal matchings --the decisions actions-- to solely stable matchings, as is currently the usual professional solving approach in pairing problems of this kind. Even if we would very likely miss the overall fairest pairing solution.

**Dropping the stability requirement**

Dropping however the *stability* requirement opens a second way of reducing the actual complexity of the fair pairing problem. This way  goes by trying to enhance the fairness of a *Gale-Shapley* matching via a *hill-climbing* heuristic where we swap partners in couples of pairs that mostly increase the average ordinal correlation and decrease the gap between the groups' correlations.

With this strategy we may hence expect to likely reach one of the fairest possible matching solutions. In a Monte Carlo simulation of 1000 random pairing problems of order 6 we may indeed notice in :numref:`enhancedFreq` that we reach in a very limited number  of swaps --less than :math:`2 \times k`-- a fairness index less than [3] in nearly 95% of the cases. The weakest fairness index found is 16. 

.. Figure:: enhancedFreq.png
   :alt: Distribution of the fairness index of enhanced Gale-Shapley solutions
   :name: enhancedFreq
   :width: 500 px
   :align: center

   Distribution of the fairness index of enhanced Gale-Shapley solutions

In the following example of a pairing problem of order 6, we observe only one unique stable matching with fairness index [12], in fact a very unfair *Gale-Shapley* matching completely ignoring the individual pairing preferences of the persons in group *B* (see Line 15 below). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 15

   >>> gs = FairestGaleShapleyMatching(lvA,lvB,
   ...                  Comments=True)
    Fairest Gale-Shapley matching
    -----------------------------
     ['a1', 'b3']
     ['a2', 'b5']
     ['a3', 'b4']
     ['a4', 'b1']
     ['a5', 'b6']
     ['a6', 'b2']
     -----
     group A average correlation (a) : 0.867
     group A standard deviation      : 0.327
     -----
     group B average correlation (b) : 0.000
     group B standard deviation      : 0.704
     -----
     Average correlation    : 0.433
     Standard Deviation     : 0.692
     Unfairness |(a) - (b)| : 0.867

Taking this *Gale-Shapley* solution --*gs.matching*--  as initial starting point, we try to swapp partners in couple of pairs in order to improve the average ordinal correlation with all the individual pairing preferences and to reduce the gap between both groups. The :py:mod:`pairings` module provides the :py:class:`~pairings.FairnessEnhancedInterGroupMatching` class for this purpose.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 17,20,25

   >>> from pairings import \
   ...       FairnessEnhancedInterGroupMatching
   >>> egs = FairnessEnhancedInterGroupMatching(
   ...          lvA,lvB,initialMatching=gs.matching)
   >>> egs.iterations
    4
   >>> egs.showMatchingFairness(egs.matching)
    Fairness enhanced matching
    --------------------------
     ['a1', 'b3']
     ['a2', 'b2']
     ['a3', 'b4']
     ['a4', 'b6']
     ['a5', 'b5']
     ['a6', 'b1']
     -----
     group A average correlation (a) : 0.533
     group A standard deviation      : 0.468
     -----
     group B average correlation (b) : 0.533
     group B standard deviation      : 0.641
     -----
     Average correlation    : 0.533
     Standard Deviation     : 0.535
     Unfairness |(a) - (b)| : 0.000
   >>> fp = FairestInterGroupPairing(lvA,lvB)
   >>> fp.computeMatchingFairnessIndex(egs.matching)
    0

With a slightly enhanced overall correlation (+0.533 versus +0.433), both groups obtain after four swapping iterations the same group correlation of +0.533 (Unfairness score = 0.0, see Lines 17, 20 and 25 above). And, furthermore, the fairness enhancing procedure attains the fairest possible pairing solution (see last Line).

Our *hill-climbing* fairness enhancing algorithm seams hence to be quite efficient. Considering that its complexity is about :math:`O(k^3)`, we are effectively able to solve pairing problems of realistic orders.

Do we really need to start the fairness enhancing strategy from a previously computed *Gale-Shapley* solution? No, we may start from any initial matching. This opens the way for taking into account more realistic versions of the individual pairing preferences than complete reciprocal linear voting profiles.   

Relaxing the requirement for complete linear voting profiles
````````````````````````````````````````````````````````````

**Partial individual pairing preferences**

In the classical approach to the pairing decision problem, it is indeed required that each person communicates a complete linearly ordered list of the potential partners. It seams more adequate to ask for only partially ordered lists of potential partners. With the *PartialLinearBallots* flag and the *lengthProbability* parameter the :py:class:`~pairings.RandomLinearVotingProfile` class provides a random generator for such a kind of individual pairing preferences (see Lines 5-6 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5-6,13-14

   >>> from votingProfiles import RandomLinearVotingProfile
   >>> vpA = RandomLinearVotingProfile(
   ...            numberOfVoters=7,numberOfCandidates=7,
   ...            votersIdPrefix='a',candidatesIdPrefix='b',
   ...            PartialLinearBallots=True,
   ...            lengthProbability=0.5,
   ...            seed=1)
   >>> vpA.showLinearBallots()
     voters 	      marginal     
    (weight)	 candidates rankings
     a1(1):	 ['b4', 'b7', 'b6', 'b3', 'b1']
     a2(1):	 ['b7', 'b5', 'b2', 'b6']
     a3(1):	 ['b1']
     a4(1):	 ['b2', 'b3', 'b5']
     a5(1):	 ['b2', 'b1', 'b4']
     a6(1):	 ['b6', 'b7', 'b2', 'b3']
     a7(1):	 ['b7', 'b6', 'b1', 'b3', 'b5']
    # voters:  7

With length probability of 0.5, we obtain here for the seven persons in group *A* the partial lists shown above. Person *a3*, for instance, only likes to be paired with Person *b1*, whereas Person *a4* indicates three preferred partners in decreasing order of preference (see Lines 13-14 above).

We may generate similar reciprocal partial linear voting profiles for the seven persons in group *B*.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5-6,11-12

   >>> vpB = RandomLinearVotingProfile(
   ...          numberOfVoters=7,numberOfCandidates=7,
   ...          votersIdPrefix='b',
   ...          candidatesIdPrefix='a',
   ...          PartialLinearBallots=True,
   ...          lengthProbability=0.5,    
   ...          seed=2)
   >>> vpB.showLinearBallots()
     voters 	      marginal     
    (weight)	 candidates rankings
     b1(1):	 ['a3', 'a4']
     b2(1):	 ['a3', 'a4']
     b3(1):	 ['a2', 'a6', 'a3', 'a1']
     b4(1):	 ['a2', 'a6', 'a4']
     b5(1):	 ['a2', 'a1', 'a5']
     b6(1):	 ['a2', 'a7']
     b7(1):	 ['a7', 'a2', 'a1', 'a4']
    # voters:  7

This time, Persons *b1* and *b2* indicate only two preferred pairing partners, namely both times Person *a3* before Person *a4* (see Lines 11-12 above).

Yet, it may be even more effective to only ask for reciprocal **approvals** and **disapprovals** of potential pairing partners.

**Reciprocal bipolar approval voting profiles**

Such random *bipolar approval* voting profiles may be generated with the :py:class:`~votingProfiles.RandomBipolarApprovalVotingProfile` class (see below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 9-10,17-18

   >>> from votingProfiles import \
   ...       RandomBipolarApprovalVotingProfile
   >>> k = 5
   >>> apA1 = RandomBipolarApprovalVotingProfile(
   ...              numberOfVoters=k,
   ...              numberOfCandidates=k,
   ...              votersIdPrefix='a',
   ...              candidatesIdPrefix='b',
   ...              approvalProbability=0.5,
   ...              disapprovalProbability=0.5,
   ...              seed=None)
   >>> apA1.save('apA1')
   >>> apA1.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    a1 :
    Approvals   : ['b1', 'b5']
    Disapprovals: ['b2']
    a2 :
    Approvals   : ['b2']
    Disapprovals: ['b1', 'b3', 'b4']
    a3 :
    Approvals   : []
    Disapprovals: ['b3', 'b5']
    a4 :
    Approvals   : ['b1', 'b5']
    Disapprovals: ['b2', 'b3', 'b4']
    a5 :
    Approvals   : ['b2', 'b3']
    Disapprovals: ['b1', 'b5']
    Bipolar approval ballots

The *approvalProbability* and *disapprovalProbability* parameters determine the expected number of approved, respectively disapproved, potential pairing partners (see Lines 9-10). Person *a1*, for instance, approves two persons --*b1* and *b5*-- and disapproves only Person *b2* (see Lines 17-18). Whereas Person *a3* does not approve anybody from group *B*, yet, disapproves *b3* and *b5*.

We may generate a similar random reciprocal bipolar approval voting profile for the persons in group *B*.  
   
.. code-block:: pycon
   :linenos:
   :emphasize-lines: 4-7,14-15

   >>> apB1 = RandomBipolarApprovalVotingProfile(
   ...           numberOfVoters=k,
   ...           numberOfCandidates=k,
   ...           votersIdPrefix='b',
   ...           candidatesIdPrefix='a',
   ...           approvalProbability=0.5,
   ...           disapprovalProbability=0.5,
   ...           seed=None)
   >>> apB1.save('apB1')
   >>> apB1.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    b1 :
    Approvals   : ['a2', 'a3']
    Disapprovals: ['a1', 'a4', 'a5']
    b2 :
    Approvals   : ['a1', 'a2']
    Disapprovals: ['a4']
    b3 :
    Approvals   : ['a5']
    Disapprovals: ['a2', 'a3']
    b4 :
    Approvals   : ['a2']
    Disapprovals: ['a3', 'a5']
    b5 :
    Approvals   : ['a4']
    Disapprovals: ['a1']

This time, Person *b1* approves two persons --*a2* and *a3*-- and disapproves three persons --*a1*, *a4*, and *a5*-- (see Lines 14-15 above).

Using Copeland scores for guiding the fairness enhancement
``````````````````````````````````````````````````````````

The partial linear voting profiles as well as the bipolar approval profiles determine for each person in both groups only a partial order on their potential pairing partners. In order to enhance the fairness of any given maximal matching, we must therefore replace the rank information of the complete linear voting profiles, as used in the *Gale-Shapley* algorithm, with the *Copeland* ranking scores obtained from the partial pairwise comparisons of potential partners. For this purpose we reuse again the :py:class:`~pairings.FairnessEnhancedInterGroupMatching` class , but without providing any initial matching (see below [49]_ ). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 7-8,21,23

   >>> from pairings import \
   ...         FairnessEnhancedInterGroupMatching
   >>> from votingProfiles import BipolarApprovalVotingProfile
   >>> apA1 = BipolarApprovalVotingProfile('apA1')
   >>> apB1 = BipolarApprovalVotingProfile('apB1')
   >>> fem = FairnessEnhancedInterGroupMatching(
   ...            apA1,apB1,initialMatching=None,
   ...            maxIterations=2*k,
   ...            Comments=False)
   >>> fem                           
    *------- InterGroupPairing instance description ------*
    Instance class     : FairnessEnhancedInterGroupMatching
    Instance name      : fairness-enhanced-matching
    Group sizes        : 5
    Graph Order        : 10
    Graph size         : 5
    Partners swappings : 5
    Attributes         : ['runTimes', 'vpA', 'vpB',
                  'verticesKeysA', 'verticesKeysB', 'name',
                  'order', 'maxIterations', 'copelandScores',
                  'initialMatching', 'matching', 'iterations', 'history',
                  'maxCorr', 'stDev', 'groupAScores', 'groupBScores',
                  'vertices', 'valuationDomain', 'edges', 'size', 'gamma']

When no initial matching is given --*initialMatching* = *None*, which is the default setting-- two initial matchings --the left matching (*ai*, *bi*)  and the right matching (*ai*, *b-i*) for i = 1, ... k-- are used for starting the fairness enhancing procedure (see Line 7). The best solution of both is eventually retained. When the *initialMatching* parameter is set to *'random'*, a random shuffling --with given seed-- of the persons in group *B* preceeds the construction of the right and left initial matchings. By default, the computation is limited to :math:`2 \times k` swappings of partners in order to master the potential occurrence of cycling situations. This limit may be adjusted if necessary with the *maxIterations* parameter (see Line 8). Such cycling swappings are furthermore controlled by the *history* attribute (see Line 21). The fairness enhanced *fem.matching* solution determines in fact a :py:class:`~graphs.BipartiteGraph` object (see last Line 23). 

The actual pairing result obtained with the given bipolar approval ballots above is shown with the :py:meth:`~pairings.InterGroupPairing.showMatchingFairness` method (see the Listing below). The *WithIndividualCorrelations* flag allows to print out the inidividual pairing preference correlations for all persons in both groups (see Line 2). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2,11,16,23,25,28

   >>> fem.showMatchingFairness(
   ...             WithIndividualCorrelations=True)
    *------------------------------*
    ['a1', 'b4']
    ['a2', 'b2']
    ['a3', 'b1']
    ['a4', 'b5']
    ['a5', 'b3']
    -----
    group A correlations:
     'a1': -0.333
     'a2': +1.000
     'a3': +1.000
     'a4': +1.000
     'a5': +1.000
    group A average correlation (a) : 0.733
    group A standard deviation      : 0.596
    -----
    group B correlations:
     'b1': +1.000
     'b2': +1.000
     'b3': +1.000
     'b4': +0.333
     'b5': +1.000
    group B average correlation (b) : 0.867
    group B standard deviation      : 0.298
    -----
    Average correlation    : 0.800
    Standard Deviation     : 0.450
    Unfairness |(a) - (b)| : 0.133

In group *A* and group *B*, all persons except *a1* and *b4* get an approved partner (see Lines 11 and 23). Yet, Persons *a1* and *b4* do not actually disapprove their respective match. Hence, the resulting overall ordinal correlation is very high (+0.800, see Line 28) and both groups show quite similar marginal correlation values (+0.733 versus +0.867, see Lines 16 and 25). The fairness enhanced matching we obtain in this case corresponds actually to the very fairest among all potential maximal matchings (see Lines 2-3 below). 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2-3

   >>> from pairings import FairestInterGroupPairing
   >>> fp = FairestInterGroupPairing(apA1,apB1)
   >>> fp.computeMatchingFairnessIndex(fem.matching)
    0

Mind however that our fairness enhancing algorithm does not guarantee to end always in the very fairest potential maximal matching. In :numref:`interGroupQuality_6_52` is shown the result of a Monte Carlo simulation of 1000 random intergroup pairing problems of order 6 envolving bipolar approval voting profiles with approval, resp. disapproval probalities of 50%, resp. 20%. The failure rate to obtain the fairest pairing solution amounts to 12.4% with an average failure --optimal minus fairness enhanced average ordinal correlation-- of -0.056 and a maximum failure of -0.292. 

.. Figure:: interGroupQuality_6_52.png
   :alt: Optimal versus fairness enhanced pairings
   :name: interGroupQuality_6_52
   :width: 500 px
   :align: center

   Optimal versus fairness enhanced ordinal correlations

The proportion of failures depends evidently on the difficulty and the order of the pairing problem. We may however enhance the success rate of the fairness enhancing heuristic by choosing, like a Gale-Shapley stable in the case of linear voting profiles, a best determined *Copeland* ranking scores based initial matching. 

Starting the fairness enhancement from a best determined Copeland matching
``````````````````````````````````````````````````````````````````````````

The partner swapping strategy relies on the *Copeland* ranking scores of a potential pairing candidate for all persons in both groups. These scores are precomputed and stored in the *copelandScores* attribute of the :py:class:`~pairings.FairnessEnhancedInterGroupMatching` object. When we add, for a pair {*ai*, *bj*} both the *Copeland* ranking score of partner *bj* from the perspective of Person *ai* to the corresponding *Copeland* ranking score of partner *ai* from the perspective of Person *bj* to two times the observed minimal *Copeland* ranking score, we obtain a weakly determined complete bipartite graph object.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6-10

   >>> from pairings import BestCopelandInterGroupMatching 
   >>> bcop = BestCopelandInterGroupMatching(apA1,apB1)
   >>> bcop.showEdgesCharacteristicValues()
	    |   'b1'    'b2'    'b3'    'b4'    'b5'	 
    --------|---------------------------------------
       'a1' |  +0.56   +0.44   +0.50   +0.50   +0.44	 
       'a2' |  +0.56   +0.94   +0.19   +0.62   +0.62	 
       'a3' |  +0.81   +0.56   +0.12   +0.44   +0.31	 
       'a4' |  +0.56   +0.12   +0.44   +0.44   +0.94	 
       'a5' |  +0.19   +0.62   +0.94   +0.31   +0.31	 
     Valuation domain: [-1.00;1.00]
   >>> bcop.showPairing()
    *------------------------------*
    ['a1', 'b4']
    ['a2', 'b2']
    ['a3', 'b1']
    ['a4', 'b5']
    ['a5', 'b3']

By following a kind of ranked pairs rule, we may construct in this graph a best determined bipartite maximal matching. The matches [*a2*, *b2*], [*a4*, *b5*] and [*a5*, *b3*] show the highest Copeland scores (+0.94, see Lines 7,9-10), followed by [*a3*, *b1*] (+0.81 Line 6). For Person *a1*, the best eventually available partner is *b4* (+050, line 6). 

We are lucky here with the given example of reciprocal bipolar approval voting profiles *apA1* and *apB1* as we recover immediately the fairest enhanced matching obtained previously. The best determined *Copeland* matching is hence very opportune to take as initial start for the fairness enhancing procedure as it may similarly drastically reduce the potential number of fairness enhancing partner swappings (see Lines 3 and last below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3,7-11

   >>> fecop = FairnessEnhancedInterGroupMatching(
   ...                    apA1,apB1,
   ...                    initialMatching='bestCopeland',
   ...                    Comments=False)
   >>> fecop.showPairing()                           
    *------------------------------*
    ['a1', 'b4']
    ['a2', 'b2']
    ['a3', 'b1']
    ['a4', 'b5']
    ['a5', 'b3']
   >>> fecop.Iterations
    0

A Monte Carlo simulation with 1000 intergroup pairing problems of order 6 with approval and disapproval probabilities of 30% shows actually that both starting points --*initialMatching* = *None* and *initialMatching* = 'bestCopeland'-- of the fairness enhancing heuristic may diverge positively and negatively in their respective best solutions.

.. Figure:: femfecopComparison.png
   :alt: Influence of the fairness enhancing start matching
   :name: femfecopComparison
   :width: 500 px
   :align: center

   Influence of the starting point on the fainess enhanced pairing solution

Discuss :numref:`femfecopComparison`
fem 78.18% success rate
fecop 75.78% success rate

If we run the fairness enhancing heuristic from both the left and right initial matchings as well as from the best determined Copeland matching and retain in fact the respective fairest solution of these three, we obtain, as shown in :numref:`femfecopQuality`, a success rate of 87.39% for reaching the fairest possible pairing solution with an average failure of -0.036 and a maximum failure of -0.150.

.. Figure:: femfecopQuality.png
   :alt: Optimal versus best fairness enhanced pairing solution
   :name: femfecopQuality
   :width: 500 px
   :align: center

   Optimal versus best fairness enhanced pairing solution

For intergroup pairing problems of higher order, it appears however that the best determined *Copeland* matching gives in general a more efficient initial starting point for the fairness enhancing heuristic than both the left and right initial ones. In a Monte Carlo simulation with 1000 random bipolar approval pairing problems of order 50 and approval-disapproval probabilities of 20%, we obtain the results shown below.

  ================  ========  ========  =======  ======  =======
    Variables         Mean     Median     S.D.     Min     Max
  ================  ========  ========  =======  ======  =======
   Correlation        +0.886    +0.888    0.018  +0.850  +0.923
   Unfairness          0.053     0.044    0.037   0.000   0.144
   Run time (sec.)     1.901     1.895    0.029   1.868   2.142
  ================  ========  ========  =======  ======  =======

The median overall average correlation with the individual pairing preferences amounts to +0.886 with a maximum at +0.923. The *Unfairness* statistic indicates the absolute difference between the average correlations obtained in group A versus group B.

In order to study the potential difference in quality and fairness of the pairing solutions obtained by starting the fairness enhancing procedure from both the left and right initial matching, from the best determined *Copeland* matching as well as from the fairest *Gale-Shapley* we ran a Monte Carlo simulation with 1000 random intergroup pairing problems of order 20 and where the individual pairing preferences were given with complete linear voting profiles (see :numref:`compFemCopGs`).

.. Figure:: compFemCopGS.png
   :alt: Comapring fairness enhancing results from different initial matchings
   :name: compFemCopGS
   :width: 600 px
   :align: center

   Comparing pairing results from different fairnesss enhancing start points

If the average ordinal correlations obtained with the three starting matchings are quite similar --means within +0.690 and +0.693-- the differences between the average correlations of group *A* and group *B* show a potential advantage for the left&right initial matchings (mean unfairness: 0.065) versus the best *Copeland* (mean unfairness: 0.078) and, even more versus the fairest *Gale-Shapley* matching (mean unfairness: 0.203, see :numref:`compFemCopGS`). The essential unfairness of stable *Gale-Shapley* matchings may in fact not being corrected with our fairness enhancing procedure.

.. seealso::
   The case study :ref:`on fairly matching students and internships <InternshipsMatching-Tutorial-label>`


..                 Mean     Median       S.D.        Min        Max
.. corr3          0.6895     0.6860    0.02845     0.6080     0.7610
.. fair3          0.2029     0.2050    0.06775    0.03900     0.6140
.. corr1          0.6911     0.6830    0.02504     0.6450     0.7610
.. fair1         0.06471    0.08700    0.04696      0.000     0.2000
.. corr2          0.6930     0.6760    0.02801     0.6540     0.7620
.. fair2         0.07766    0.09700    0.03568   0.002000     0.2230


..                   Mean     Median       S.D.        Min        Max
.. corrFem          0.6488     0.6530    0.02907     0.6000     0.6970
.. corrGS           0.6245     0.6180    0.04107     0.5550     0.6900
.. corrCop          0.6174     0.6160    0.03703     0.5680     0.6950
.. fairFem         0.08987    0.08400    0.05446      0.000     0.1840
.. fairCop          0.1053    0.08400    0.03815    0.06300     0.1900
.. fairGS           0.2400     0.1470     0.1648    0.05300     0.5740


Back to :ref:`Content Table <Tutorial-label>`

----------------


.. _Fair-IntraGroup-Pairings-label:

On computing fair intragroup pairings
-------------------------------------

.. contents:: 
	:depth: 2
	:local:
 
   
The fair intragroup pairing problem
```````````````````````````````````

A very similar decision problem to the intergroup pairing one appears when, instead of pairing two different sets of persons, we are asked to pair an even-sized set of persons by fairly balancing again the individual pairing preferences of each person.

Let us consider a set of four persons {*p1*, *p2*, *p3*, *p4*} to be paired. We may propose three potential pairing decisions :

    | (1) *p1* with *p2* and *p3* with *p4*,
    | (2) *p1* with *p3* and *p2* with *p4*, and
    | (3) *p1* with *p4* and *p2* with *p3*.

The individual pairing preferences, expressed under the format of bipolar approval ballots, are shown below:

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3-5,9-11

    Bipolar approval ballots
    ------------------------
    p1 :
    Approvals   : ['p3', 'p4']
    Disapprovals: ['p2']
    p2 :
    Approvals   : ['p1']
    Disapprovals: ['p3']
    p3 :
    Approvals   : ['p1', 'p2', 'p4']
    Disapprovals: []
    p4 :
    Approvals   : ['p2']
    Disapprovals: ['p1', 'p3']

Person *p1*, for instance, approves as potential partner both Persons *p3* and *p4*, but disapproves Person *p2* (see Lines 3-5). Person *p3* approves all potential partners, i.e. disapproves none of them (see Lines 9-11).

Out of the three potential pairing decision, which is the one that most fairly balances the given individual pairing preferences shown above? If we take decision (1), Person *p1* will be paired with a disapproved partner. If we take decision (3), Person *p2* will be paired with a disapproved partner. Only pairing decision (2) allocates no disapproved partner to all the persons.

We will generalise this approach to larger groups of persons in a similar way as we do in the intergroup pairing case.

Generating random intragroup bipolar approval voting profiles
`````````````````````````````````````````````````````````````
Let us consider a group of six persons. Individual intragroup pairing preferences may be randomly generated with the :py:class:`~votingProfiles.RandomBipolarApprovalVotingProfile` class by setting the *IntraGroup* parameter to *True* (see Line 6 below)

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6,14-15,17-18

   >>> from votingProfiles import\
   ...                   RandomBipolarApprovalVotingProfile
   >>> vpG = RandomBipolarApprovalVotingProfile(
   ...                        numberOfVoters=6,
   ...                        votersIdPrefix='p',
   ...                        IntraGroup=True,
   ...                        approvalProbability=0.5,
   ...                        disapprovalProbability=0.2,
   ...                        seed=1)
   >>> vpG.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    p1 :
    Approvals   : ['p4', 'p5']
    Disapprovals: []
    p2 :
    Approvals   : ['p1']
    Disapprovals: ['p5']
    p3 :
    Approvals   : []
    Disapprovals: ['p2']
    p4 :
    Approvals   : ['p1', 'p2', 'p3']
    Disapprovals: ['p5']
    p5 :
    Approvals   : ['p1', 'p2', 'p3', 'p6']
    Disapprovals: ['p4']
    p6 :
    Approvals   : ['p1', 'p2', 'p3', 'p4']
    Disapprovals: []

With an approval probability of 50% and a disapproval probability of 20% we obtain the bipolar approvals shown above. Person *p1* approves *p4* and *p5* and disapproves nobody, whereas Person *p2* approves *p1* and disapproves *p5* (see Lines 14-15 and 17-18). To solve this intragroup pairing problem, we need to generate the set of potential matching decisions.   

The set of potential ìntragroup pairing decisions
`````````````````````````````````````````````````
In the intergroup pairing problem, the potential pairing decisions are given by the maximal independent sets of the line graph of the bipartite graph formed between two even-sized groups of persons. Here the set of potential pairing decisions is given by the maximal independents sets --the perfect matchings [48]_-- of the line graph of the complete graph obtained from the given set of six persons (see below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 6,10

   >>> persons = [p for p in vpG.voters]
   >>> persons
    ['p1', 'p2', 'p3', 'p4', 'p5', 'p6']
   >>> from graphs import CompleteGraph, LineGraph
   >>> cg = CompleteGraph(verticesKeys=persons)
   >>> lcg = LineGraph(cg)
   >>> lcg.computeMIS()
   ... # result is stored into lcg.misset
   >>> len(lcg.misset)
    15
   >>> lcg.misset[0]
    frozenset({frozenset({'p5', 'p2'}),
               frozenset({'p1', 'p6'}),
	       frozenset({'p3', 'p4'})})

In the intragroup case we observe 15 potential pairing decisions (see Line 10). For a set of persons of size :math:`2 \times k`, the number of potential intragroup pairing decisions is actually given by the *double factorial of odd numbers*
[47]_ .

.. math::
   1 \times 3 \times 5 \times ... \times (2 \times k -1) \;=\; (2 \times k - 1)!!

For the first pair we have indeed :math:`(2 \times k)-1` partner choices, for the second pair we have :math:`(2 \times k)-3` partner choices, etc. This double factorial of odd numbers is far larger than the simple *k!* number of potential pairing decisions in a corresponding intergroup pairing problem of order *k*.

In order to find now the fairest pairing among this potentially huge set of intragroup pairing decisions, we will reuse the same strategy as for the intergroup case. For each potential pairing solution, we are computing the average ordinal correlation between each potential pairing solution and the individual pairing preferences. The fairest pairing decision is eventually determined by the highest average coupled with the lowest standard deviation of the individual ordinal correlation indexes. 
   
Computing the fairest intragroup pairing
````````````````````````````````````````
For a pairing problem of tiny order :math:`(2 \times k = 6)` we may use the :py:class:`~pairings.FairestIntraGroupPairing` class for computing in a brute force approach the fairest possible pairing solution :

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 4,7,10-11,14

   >>> from pairings import FairestIntraGroupPairing
   >>> fp = FairestIntraGroupPairing(vpG)
   >>> fp.nbrOfMatchings
    15
   >>> fp.showMatchingFairness()
    Matched pairs
    {'p1', 'p4'}, {'p3', 'p5'}, {'p6', 'p2'}
    ----
    Individual correlations:
     'p1': +1.000, 'p2': +0.000, 'p3': +1.000
     'p4': +1.000, 'p5': +1.000, 'p6': +1.000
    -----
    Average correlation : +0.833
    Unfairness (stdev)    : 0.408

As expected, we observe with a problem of order 6 a set of 1 x 3 x 5 = 15 potential pairings (see Line 4) and the fairest pairing solution  --highest correlation (+0.833) with given individual pairing preferences-- is shown in Line 7 above. All persons, except *p2* are paired with an approved partner and nobody is paired with a disapproved partner (see Lines 10-11).

In the intergroup pairing case, an indicator of the actual fairness of a pairing solution is given by the absolute difference between both group correlation values. In the intragroup case here, an indicator of the fairness is given by the standard deviation of the individual correlations (see Line 14). The lower this standard deviation with a same overall correlation result, the fairer appears to be in fact the pairing solution [50]_ . 

The *fp* object models in fact a generic :py:class:`~graphs.Graph` object whose edges correspond to the fairest possible pairing solution (see Lines 11-12). We may hence produce in :numref:`fairestIntraGroupPairing` a drawing of the fairest pairing solution by using the standard :py:meth:`~graphs.Graph.exportGraphViz` method for undirected graphs.

   >>> fp.exportGraphViz('fairestIntraGroupPairing')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to fairestIntraGroupPairing.dot
    fdp -Tpng fairestIntraGroupPairing.dot -o fairestIntraGroupPairing.png

.. Figure:: fairestIntraGroupPairing.png
    :alt: Fairest Pairing
    :name: fairestIntraGroupPairing
    :width: 250 px
    :align: center

    Fairest intragroup pairing solution

Unfortunately, this brute force approach to find the fairest possible pairing solution fails in view of the explosive character of the double factorial of odd numbers. For a group of 20 persons, we observe indeed already more than 650 millions of potential pairing decisions. Similar to the intergroup pairing case, we may use instead a kind of hill climbing heuristic for computing a fair intragroup pairing solution. 

Fairness enhancing of a given pairing decision
``````````````````````````````````````````````
The :py:class:`~pairings.FairnessEnhancedIntraGroupMatching` class delivers such a solution. When no initial matching is given (see Line 3 below), our hill climbing strategy will start, similar to the intergroup pairing case, from two initial maximal matchings. The *left* one matches Person *pi* with Person *pi+1* for i in range 1 to 5 by step 3 (see Line 5-6) and the right one matches Person *pi* with Person *p-i* for i in range 1 to 3  (see Line 8-9).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3,6,8,11,13,16-17

   >>> from pairings import FairnessEnhancedIntraGroupMatching
   >>> fem = FairnessEnhancedIntraGroupMatching(vpG,
   ...          initialMatching=None,Comments=True)
    ===>>> Enhancing left initial matching
    Initial left matching
    [['p1', 'p2'], ['p3', 'p4'], ['p5', 'p6']]
    Fairness enhanced left matching
    [['p1', 'p4'], ['p3', 'p5'], ['p2', 'p6']] , correlation: 0.833
    ===>>> Enhancing right initial matching
    Initial right matching
    [['p1', 'p6'], ['p3', 'p4'], ['p5', 'p2']]
    Fairness enhanced right matching
    [['p1', 'p4'], ['p3', 'p5'], ['p6', 'p2']] , correlation: 0.833 
    ===>>> Best fairness enhanced matching
    Matched pairs
    {'p1', 'p4'}, {'p2', 'p6'}, {'p3', 'p5'}
    Average correlation: +0.833

The correlation enhancing search is similar to the one used for the intergroup heuristic. For each couple of pairs [{*pi*, *pj*}, {*pr*, *ps*}] in the respective initial matchings we have in the intragroup case in fact **two** partners swapping opportunities: (1) *pj* <-> *ps* or, (2) *pj* <-> *pr*. For both ways, we assess the expected individual correlation gains with the differences of the *Copeland* scores induced by the potential swappings. And we eventually proceed with a swapping of highest expected average correlation gain among all couple of pairs.

In the case of the previous bipolar approval intragroup voting profile *vpG*, both starting points for the hill climbing heuristic give the same solution, in fact the fairest possible pairing solution we have already obtained with the brute force algorithm in the preceding Section (see above).

To illustrate why starting from two initial matchings may be useful, we solve below a random intragroup pairing problem of order 20 where we assume an approval probability of 30% and a disapproval probability of 20% (see Line 3 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3,14,22

   >>> vpG1 = RandomBipolarApprovalVotingProfile(
   ...           numberOfVoters=20,votersIdPrefix='p',
   ...           IntraGroup=True,approvalProbability=0.3,
   ...           disapprovalProbability=0.2,seed=1)
   >>> fem1 = FairnessEnhancedIntraGroupMatching(vpG1,
   ...           initialMatching=None,Comments=True)
    ===>>> Enhancing left initial matching
    Initial left matching
    [['p01', 'p02'], ['p03', 'p04'], ['p05', 'p06'], ['p07', 'p08'], ['p09', 'p10'],
     ['p11', 'p12'], ['p13', 'p14'], ['p15', 'p16'], ['p17', 'p18'], ['p19', 'p20']]
    Fairness enhanced left matching
    [['p01', 'p02'], ['p03', 'p04'], ['p05', 'p15'], ['p06', 'p11'], ['p09', 'p17'],
     ['p07', 'p12'], ['p13', 'p14'], ['p08', 'p16'], ['p20', 'p18'], ['p19', 'p10']],
     correlation: +0.785
    ===>>> Enhancing right initial matching
    Initialright matching
    [['p01', 'p20'], ['p03', 'p18'], ['p05', 'p16'], ['p07', 'p14'], ['p09', 'p12'],
     ['p11', 'p10'], ['p13', 'p08'], ['p15', 'p06'], ['p17', 'p04'], ['p19', 'p02']]
    Fairness enhanced right matching
    [['p01', 'p19'], ['p03', 'p02'], ['p05', 'p15'], ['p07', 'p18'], ['p09', 'p17'],
     ['p14', 'p13'], ['p10', 'p04'], ['p08', 'p12'], ['p20', 'p16'], ['p06', 'p11']],
     correlation: +0.851
    ===>>> Best fairness enhanced matching
    Matched pairs
    {'p01', 'p19'}, {'p03', 'p02'}, {'p05', 'p15'}, {'p06', 'p11'},
    {'p07', 'p18'}, {'p08', 'p12'}, {'p09', 'p17'}, {'p10', 'p04'},
    {'p14', 'p13'}, {'p20', 'p16'}
    Average correlation: +0.851

The hill climbing from the left initial matching attains an average ordinal correlation of +0.785, whereas the one starting from the right initial matching improves this result to an average ordinal correlation of +0.851 (see Lines 14 and 22).

We may below inspect with the :py:meth:`~pairings.IntraGroupPairing.showMatchingFairness` method the individual ordinal correlation indexes obtained this way.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 9-10

   >>> fem1.showMatchingFairness(WithIndividualCorrelations=True)
    Matched pairs
    {'p01', 'p19'}, {'p03', 'p02'}, {'p05', 'p15'},
    {'p06', 'p11'}, {'p07', 'p18'}, {'p08', 'p12'},
    {'p09', 'p17'}, {'p10', 'p04'}, {'p14', 'p13'},
    {'p20', 'p16'}
    ----
    Individual correlations:
     'p01': +1.000, 'p02': +1.000, 'p03': +1.000, 'p04': -0.143, 'p05': +1.000,
     'p06': +1.000, 'p07': +0.500, 'p08': -0.333, 'p09': +1.000, 'p10': +1.000,
     'p11': +1.000, 'p12': +1.000, 'p13': +1.000, 'p14': +1.000, 'p15': +1.000,
     'p16': +1.000, 'p17': +1.000, 'p18': +1.000, 'p19': +1.000, 'p20': +1.000
    -----
    Average correlation : +0.851
    Standard Deviation  :  0.390

Only three persons --*p04*, *p07* and *p08*-- are not matched with a mutually approved partner (see Lines 9-10 above). Yet, they are all three actually matched with a partner they neither approve nor disapprove but who in return approves them as partner(see Lines 10, 19 and 27 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 10,19,27

   >>> vpG1.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    ...
    ...
    p04 :
    Approvals   : ['p03', 'p12', 'p14', 'p19']
    Disapprovals: ['p15', 'p18', 'p20']
    p10 :
    Approvals   : ['p04', 'p17', 'p20']
    Disapprovals: ['p01', 'p02', 'p05', 'p06', 'p07', 'p08',
                   'p09', 'p11', 'p12', 'p16', 'p18']
    ...
    ...
    p07 :
    Approvals   : ['p11']
    Disapprovals: ['p01', 'p14', 'p19']
    p12 :
    Approvals   : ['p06', 'p07', 'p08', 'p10', 'p16', 'p19']
    Disapprovals: ['p11', 'p14']
    ...
    ...
    p08 :
    Approvals   : ['p02', 'p05', 'p06', 'p14', 'p16', 'p19']
    Disapprovals: ['p01', 'p13', 'p15']
    p05 :
    Approvals   : ['p01', 'p04', 'p06', 'p07', 'p08', 'p11', 'p15', 'p16', 'p18']
    Disapprovals: ['p13', 'p19']
    ...
    ...

As the size of the potential maximal matchings with a pairing problem of order 20 exceeds 650 million instances, computing the overall fairest pairing solution becomes intractable and we are unable to check if we reached or not this optimal pairing solution. A Monte Carlo simulation with 1000 random intragroup pairing problem of order 8, applying an approval probability of 50% and a disapproval probability of 20%, shows however in :numref:`intraGroupQuality8` the apparent operational efficiency of our hill climbing heuristic, at least for small orders.  

.. Figure:: intraGroupQuality.png
    :alt: Quality of fairness enhanced intragroup pairing solutions
    :name: intraGroupQuality8
    :width: 500 px
    :align: center

    Quality of fairness enhanced intragroup pairing solutions of order 8

Only 43 failures to reach the optimal average correlation were counted among the 1000 computations (4.3%) with a maximal difference in between of +0.250.

A similar simulation with more constrained random intragroup pairing problems of order 10, applying an approval and disapproval probability of only 30%, gives a failure rate of 19.1% to attain the optimal fairest pairing solution (see :numref:`intraGroupQuality10`).

.. Figure:: intraGroupQuality10.png
    :alt: Quality of fairness enhanced intragroup pairing solutions
    :name: intraGroupQuality10
    :width: 500 px
    :align: center

    Quality of fairness enhanced intragroup pairing solutions of order 10

Choosing, as in the intergroup pairing case, a more efficient initial matching for the fairness enhancing procedure becomes essential. For this purpose we may rely again on the best determined *Copeland* matching obtained with the pairwise *Copeland* scores computed on the complete intragroup graph. When we add indeed, for a pair {*pi*, *pj*} both the *Copeland* ranking score of partner *pj* from the perspective of Person *pi* to the corresponding *Copeland* ranking score of partner *pi* from the perspective of Person *pj* we may obtain a complete positively valued graph object. In this graph we can, with a greedy ranked pairs rule, construct a best determined perfect matching which we may use as efficient initial start for the fairness enhancing heuristic (see below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 11-12,14

   >>> from pairings import BestCopelandIntraGroupMatching
   >>> cop = BestCopelandIntraGroupMatching(vpG1)
   >>> cop.showPairing(cop.matching)
    Matched pairs
    {'p02', 'p15'}, {'p04', 'p03'}, {'p08', 'p05'}, {'p09', 'p20'}
    {'p11', 'p06'}, {'p12', 'p16'}, {'p14', 'p13'}, {'p17', 'p10'}
    {'p18', 'p07'}, {'p19', 'p01'}
   >>> fem2 = FairnessEnhancedIntraGroupMatching(vpG1,
   ...                  initialMatching=cop.matching,Comments=True)
    *---- Initial matching ----*
    [['p02', 'p15'], ['p04', 'p03'], ['p08', 'p05'], ['p09', 'p20'],
     ['p11', 'p06'], ['p12', 'p16'], ['p14', 'p13'], ['p17', 'p10'],
     ['p18', 'p07'], ['p19', 'p01']]
    Enhancing iteration :  1
    Enhancing iteration :  2
    ===>>> Best fairness enhanced matching
    Matched pairs
    {'p02', 'p04'}, {'p08', 'p05'}, {'p09', 'p20'},
    {'p11', 'p06'}, {'p12', 'p16'}, {'p14', 'p13'},
    {'p15', 'p03'}, {'p17', 'p10'}, {'p18', 'p07'},
    {'p19', 'p01'}
    Average correlation: +0.872
    Total run time: 0.193 sec.

With the best determined *Copeland* matching we actually reach in two partner swappings a fairer pairing solution (+0.872) than the fairest one obtained with the default left and right initial matchings (+0.851). This is however not always the case. In order to check this issue, we ran a Monte Carlo experiment with 1000 random intragroup pairing problems of order 30 where approval and disapproval probabilities were set to 20%. Summary statistics of the results are shown in the Table below.

  ===============  ========  ========  =======  ======  =======
    Variables        Mean     Median     S.D.     Min     Max
  ===============  ========  ========  =======  ======  =======
    Correlation      +0.823    +0.825   0.044   +0.682   +0.948
   Std deviation      0.361     0.362   0.051    0.186    0.575
    Iterations        23.69    23.000   3.818    14.00    36.00
     Run time         3.990     3.910   0.636    2.340    6.930
  ===============  ========  ========  =======  ======  =======

These statistics were obtained by trying both the left and right initial matchings as well as the best determined *Copeland* matching as starting point for the fairness enhancing procedure and keeping eventually the best average correlation result. The overall ordinal correlation hence obtained is convincingly high with a mean of +0.823, coupled with a reasonable mean standard deviation of 0.361 over the 30 personal correlations. Run times depend essentially on the number of enhancing iterations. On average, about 24 partner swappings were sufficient for computing all three variants in less than 4 seconds. In slightly more than two third only of the random pairing problems (69.4%), starting the fairness enhancing procedure from the best determined *Copeland* matching leads indeed to the best overall ordinal correlation with the individual pairing preferences.

When enhancing thus the fairness solely by starting from the best determined *Copeland* matching, we may solve with the :py:class:`~pairings.FairnessEnhancedIntraGroupMatching` solver in on average about 30 seconds an intragroup pairing problem of order 100 with random bipolar approval voting profiles and approval and disapproval probabilities of 10%. The average overall ordinal correlation we may obtain is about +0.800.

Mind however that the higher the order of the pairing problem, the more likely gets the fact that we actually may miss the overall fairest pairing solution. Eventually, a good expertise in metaheuristics is needed in order to effectively solve big intragroup pairing problems (*Avis aux amateurs*).

.. seealso:: :ref:`The case study on matching classmates into partner pairs <RoommatesMatching-Tutorial-label>`

Back to :ref:`Content Table <Tutorial-label>`

-----------------------


.. _Case-Studies-label:

Evaluation and decision case studies
====================================

This part of the tutorails presents three decision making case studies, followed by a set of homework and exam questions.

.. contents:: 
	:depth: 1
	:local:

.. _Alice-Tutorial-label:

Alice's best choice: A *selection* case study [19]_
---------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

.. only:: html
   
   .. sidebar:: Alice D.

      .. image:: AliceF.png
         :width: 150 px
         :align: center

   Alice D. , 19 years old German student finishing her secondary studies in Köln (Germany), desires to undertake foreign languages studies [DUS-2001]_. She will probably receive her 'Abitur' with satisfactory and/or good marks and  wants to start her further studies thereafter.

   She would not mind staying in Köln, yet is ready to move elsewhere if necessary. The length of the higher studies do concern her, as she wants to earn her life as soon as possible.  Her parents however agree to financially support her study fees as well as her living costs during her studies.

.. only:: latex

   |linkAlice| Alice D. , 19 years old German student finishing her secondary studies in Köln (Germany), desires to undertake foreign languages studies [DUS-2001]_. She will probably receive her 'Abitur' with satisfactory and/or good marks and  wants to start her further studies thereafter.

   She would not mind staying in Köln, yet is ready to move elsewhere if necessary. The length of the higher studies do concern her, as she wants to earn her life as soon as possible.  Her parents however agree to financially support her study fees, as well as, her living costs during her studies.

   .. |linkAlice| image:: AliceFo.png
                   :width: 100px

The decision problem
````````````````````

Alice has already identified 10 **potential study programs**.

.. table:: Alice's potential study programs
   :name: studProgs
	  
   ======= ============================ =============================== =============
    ID      Diploma                      Institution                      City
   ======= ============================ =============================== =============
    T-UD    Qualified translator (T)     University (UD)                 Düsseldorf
    T-FHK   Qualified translator (T)     Higher Technical School (FHK)   Köln
    T-FHM   Qualified translator (T)     Higher Technical School (FHM)   München
    I-FHK   Graduate interpreter (I)     Higher Technical School (FHK)   Köln
    T-USB   Qualified translator (T)     University (USB)                Saarbrücken
    I-USB   Graduate interpreter (I)     University (USB)                Saarbrücken
    T-UHB   Qualified translator (T)     University (UHB)                Heidelberg
    I-UHB   Graduate interpreter (I)     University (UHB)                Heidelberg
    S-HKK   Specialized secretary (S)    Chamber of Commerce (HKK)       Köln
    C-HKK   Foreign correspondent (C)    Chamber of Commerce (HKK)       Köln
   ======= ============================ =============================== =============

In :numref:`studProgs` we notice that Alice considers three *Graduate Interpreter* studies (8 or 9 Semesters), respectively in Köln, in Saarbrücken or in Heidelberg; and five *Qualified translator* studies (8 or 9 Semesters), respectively in Köln, in Düsseldorf, in Saarbrücken, in Heidelberg or in Munich. She also considers two short (4 Semesters) study programs at the Chamber of Commerce in Köln. 

Four **decision objectives** of more or less equal importance are guiding Alice's choice:

    #. *maximize* the attractiveness of the study place (GEO),
    #. *maximize* the attractiveness of her further studies (LEA),
    #. *minimize*  her financial dependency on her parents (FIN),
    #. *maximize* her professional perspectives (PRA).

The decision consequences Alice wishes to take into account for evaluating the potential study programs with respect to each one of the four objectives are modelled by the following **coherent family of criteria** [26]_.   

.. table:: Alice's family of performance criteria
   :name: famCrit
	  
   ==== ============ ======================================== =========== ========
    ID   Name         Comment                                  Objective   Weight
   ==== ============ ======================================== =========== ========
    DH   Proximity    Distance in km to her home (min)         GEO         3
    BC   Big City     Number of inhabitants (max)              GEO         3
    \    \            \                                        \           \
    AS   Studies      Attractiveness of the studies (max)      LEA         6
    \    \            \                                        \           \
    SF   Fees         Annual study fees (min)                  FIN         2
    LC   Living       Monthly living costs (min)               FIN         2
    SL   Length       Length of the studies (min)              FIN         2
    \     \            \                                       \           \
    AP   Profession   Attractiveness of the profession (max)   PRA         2
    AI   Income       Annual income after studying (max)       PRA         2
    PR   Prestige     Occupational prestige (max)              PRA         2 
   ==== ============ ======================================== =========== ========

Within each decision objective, the performance criteria are considered to be equisignificant. Hence, the four decision objectives show a same importance weight of 6 (see :numref:`famCrit`).


The performance tableau
```````````````````````

The actual evaluations of Alice's potential study programs are stored in a file named `AliceChoice.py`_ of :py:class:`~perfTabs.PerformanceTableau` format [21]_.

    .. _AliceChoice.py: _static/AliceChoice.py


.. code-block:: pycon
   :name: alicePerfTab
   :linenos:
   :caption: Alice's performance tableau

   >>> from perfTabs import PerformanceTableau
   >>> t = PerformanceTableau('AliceChoice')
   >>> t.showObjectives()
     *------ decision objectives -------"
     GEO: Geographical aspect
       DH Distance to parent's home 3
       BC Number of inhabitants     3
       Total weight: 6 (2 criteria)
     LEA: Learning aspect
       AS Attractiveness of the study program 6
       Total weight: 6.00 (1 criteria)
     FIN: Financial aspect
       SF Annual registration fees 2
       LC Monthly living costs     2
       SL Study time               2
       Total weight: 6.00 (3 criteria)
     PRA: Professional aspect
       AP Attractiveness of the profession          2
       AI Annual professional income after studying 2
       OP Occupational Prestige                     2
       Total weight: 6.00 (3 criteria)

Details of the performance criteria may be consulted in a browser view (see :numref:`aliceCriteria` below).

   >>> t.showHTMLCriteria()

.. figure:: aliceCriteria.png
   :name: aliceCriteria
   :width: 750 px
   :align: center

   Alice's performance criteria	   
   
It is worthwhile noticing in :numref:`aliceCriteria` above that, on her subjective attractiveness scale of the study programs (criterion *AS*), Alice considers a performance difference of 7 points to be *considerable* and triggering, the case given, a *polarisation* of the outranking situation. Notice also the proportional *indifference* (1%) and *preference* (5%) discrimination thresholds shown on criterion *BC*-number of inhabitants.

In the following *heatmap view*, we may now consult Alice's performance evaluations.

   >>> t.showHTMLPerformanceHeatmap(\
   ...       colorLevels=5,Correlations=True,ndigits=0)

.. figure:: aliceHeatmap.png
   :name: aliceHeatmap
   :width: 650 px
   :align: center

   Heatmap of Alice's performance tableau	   

Alice is subjectively evaluating the *Attractiveness* of the studies (criterion *AS*) on an ordinal scale from 0 (weak) to 10 (excellent). Similarly, she is subjectively evaluating the *Attractiveness* of the respective professions (criterion *AP*) on a three level ordinal scale from 0 (*weak*), 1 (*fair*) to 2 (*good*). Considering the *Occupational Prestige* (criterion *OP*), she looked up the SIOPS [20]_. All the other evaluation data she found on the internet (see :numref:`aliceHeatmap`).

Notice by the way that evaluations on performance criteria to be *minimized*, like *Distance to Home* (criterion *DH*) or *Study time* (criterion *SL*), are registered as *negative* values, so that smaller measures are, in this case, preferred to larger ones.

Her ten potential study programs are ordered with the *NetFlows* ranking rule applied to the corresponding bipolar-valued outranking digraph [23]_. *Graduate interpreter* studies in Köln (*I-FHK*) or Saarbrücken (*I-USB*), followed by *Qualified Translator* studies in Köln (*T-FHK*) appear to be Alice's most preferred alternatives. The least attractive study programs for her appear to be studies at the Chamber of Commerce of Köln (*C-HKK*, *S-HKK*).

It is finally interesting to observe in :numref:`aliceHeatmap` (third row) that the *most significant* performance criteria, appear to be for Alice, on the one side, the *Attractiveness* of the study program (criterion *AS*, tau = +0.72) followed by the *Attractiveness* of the future profession (criterion *AP*, tau = +0.62). On the other side, *Study times* (criterion *SL*, tau = -0.24), *Big city* (criterion *BC*, tau = -0.07) as well as *Monthly living costs* (criterion *LC*, tau = -0.04) appear to be for her  *not so* significant [27]_.


Building a best choice recommendation
`````````````````````````````````````

Let us now have a look at the resulting pairwise outranking situations.

.. code-block:: pycon
   :name: aliceOutranking
   :linenos:
   :caption: Alice's outranking digraph
   :emphasize-lines: 9-10,13

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> dg = BipolarOutrankingDigraph(t) 
   >>> dg
    *------- Object instance description ------*
    Instance class      : BipolarOutrankingDigraph
    Instance name       : rel_AliceChoice
    # Actions           : 10
    # Criteria          : 9
    Size                : 67
    Determinateness (%) : 73.91
    Valuation domain    : [-1.00;1.00]
   >>> dg.computeSymmetryDegree(Comments=True)
    Symmetry degree of graph <rel_AliceChoice> : 0.49

From Alice's performance tableau we obtain 67 positively validated pairwise outranking situations in the digraph *dg*, supported by a 74% majority of criteria significance (see :numref:`aliceOutranking` Line 9-10).

Due to the poorly discriminating performance evaluations, nearly half of these outranking situations (see Line 13) are *symmetric* and reveal actually *more or less indifference* situations between the potential study programs. This is well illustrated in the **relation map** of the outranking digraph (see :numref:`aliceRelationMap`).

    >>> dg.showHTMLRelationMap(
    ...           tableTitle='Outranking relation map',
    ...           rankingRule='Copeland')

.. figure:: aliceRelationMap.png
   :name: aliceRelationMap
   :width: 550 px
   :align: center

   'Copeland'-ranked outranking relation map	   

We have mentioned that Alice considers a performance difference of 7 points on the *Attractiveness of studies* criterion *AS* to be considerable which triggers, the case given, a potential polarisation of the outranking characteristics. In :numref:`aliceRelationMap` above, these polarisations appear in the last column and last row. We may inspect the occurrence of such polarisations as follows.

.. code-block:: pycon
   :name: aliceVetos
   :linenos:
   :caption: Polarised outranking situations
   :emphasize-lines: 1,8,13,18,25,30,35

   >>> dg.showPolarisations()
    *----  Negative polarisations ----*
    number of negative polarisations : 3 
    1: r(S-HKK >= I-FHK) = -0.17
    criterion: AS
    Considerable performance difference : -7.00
    Veto discrimination threshold       : -7.00
    Polarisation: r(S-HKK >= I-FHK) = -0.17 ==> -1.00
    2: r(S-HKK >= I-USB) = -0.17
    criterion: AS
    Considerable performance difference : -7.00
    Veto discrimination threshold       : -7.00
    Polarisation: r(S-HKK >= I-USB) = -0.17 ==> -1.00
    3: r(S-HKK >= I-UHB) = -0.17
    criterion: AS
    Considerable performance difference : -7.00
    Veto discrimination threshold       : -7.00
    Polarisation: r(S-HKK >= I-UHB) = -0.17 ==> -1.00
    *----  Positive polarisations ----*
    number of positive polarisations: 3 
    1: r(I-FHK >= S-HKK) = 0.83
    criterion: AS
    Considerable performance difference : 7.00
    Counter-veto threshold              : 7.00
    Polarisation: r(I-FHK >= S-HKK) = 0.83 ==> +1.00
    2: r(I-USB >= S-HKK) = 0.17
    criterion: AS
    Considerable performance difference : 7.00
    Counter-veto threshold              : 7.00
    Polarisation: r(I-USB >= S-HKK) = 0.17 ==> +1.00
    3: r(I-UHB >= S-HKK) = 0.17
    criterion: AS
    Considerable performance difference : 7.00
    Counter-veto threshold              : 7.00
    Polarisation: r(I-UHB >= S-HKK) = 0.17 ==> +1.00

In :numref:`aliceVetos`, we see that *considerable performance differences* concerning the *Attractiveness of the studies* (*AS* criterion) are indeed observed between the *Specialised Secretary* study programm offered in Köln and the *Graduate Interpreter* study programs offered in Köln, Saarbrücken and Heidelberg. They polarise, hence, three *more or less invalid* outranking situations to *certainly invalid* (Lines 8, 13, 18) and corresponding three *more or less valid* converse outranking situations to *certainly valid* ones (Lines 25, 30, 35).

We may furthermore notice in :numref:`aliceRelationMap`, that the four first-ranked study programs, *I-FHK*, *I-USB*, *I-UHB* and *T-FHK*,  are in fact *Condorcet* winners (see :numref:`aliceBestChoice` Lines 5-9), i.e. they are all four *indifferent* one of the other **and** they positively *outrank* all other alternatives, a result confirmed below by our Rubis best choice recommendation (Lines 22 and 28-29).
   
.. code-block:: pycon
   :name: aliceBestChoice
   :linenos:
   :caption: Alice's best choice recommendation
   :emphasize-lines: 6-9,18,22,28-29

   >>> dg.showChoiceRecommendation('CondorcetWinners',version='weak',
   ...                             cwFusionType='conjunctive')
    First and last choice recommendations
    -------------------------------------
     First choice (weak conjunctive Condorcet winners)
      'I-FHK': +0.75 (87.50%)
      'T-FHK': +0.17 (58.34%)
      'I-USB': +0.17 (58.34%)
      'I-UHB': +0.17 (58.34%)
    -------------------------------------
     Last choice (weak conjunctive Condorcet losers)
      'C-HKK': +0.17 (58.34%)
      'S-HKK': +0.17 (58.34%)
    -------------------------------------
     Criteria significance majority in brakets
     Execution time: 0.014 sec.
    ******************************************
   >>> dg.showChoiceRecommendation('Rubis')
    Rubis first choice recommendations  
    Credibility domain: [-1.00,1.00]
    === >> potential first choice(s)
    choice              : ['I-FHK','I-UHB','I-USB','T-FHK']
     independence        : 0.17
     dominance           : 0.08
     absorbency          : -0.83
     covering (%)        : 62.50
     determinateness (%) : 68.75
     most credible action(s) = {'I-FHK': 0.75,'T-FHK': 0.17,
                                'I-USB': 0.17,'I-UHB': 0.17}
    === >> potential last choice(s) 
    choice              : ['C-HKK', 'S-HKK']
     independence        : 0.50
     dominance           : -0.83
     absorbency          : 0.17
     covered (%)         : 100.00
     determinateness (%) : 58.33
     most credible action(s) = {'S-HKK': 0.17,'C-HKK': 0.17}

Notice in Lines 5 and 27 above that the most credible best choice among the four first-ranked study programs eventually becomes the *Graduate Interpreter* study program at the *Technical High School* in *Köln* supported by a :math:`(0.75 + 1)/2.0 \,=\,87.50\%` (18/24) majority of global criteria significance [24]_.

In the relation map, shown in :numref:`aliceRelationMap` above, we finally see in the left corner that the *asymmetrical* part of the outranking relation, i.e. the corresponding *strict* outranking relation, is actually *transitive* (see Lines 3-6 in :numref:`transitivePart`). We can hence make usage of the :py:meth:`~transitiveDigraphs.TransitiveDigraph.showTransitiveDigraph` method from the :py:class:`transitiveDigraphs.TransitiveDigraph` to illustrate our previous first choice recommendations.

.. code-block:: pycon
   :name: transitivePart
   :caption: The asymmetrical outranking is transitive 
   :linenos:
   :emphasize-lines: 1,6,10-13

   >>> cdg = ~(-dg)  # codual == strict outranking digraph
   >>> cdg.computeTransitivityDegree(Comments=True)
    Transitivity degree of digraph <converse-dual-rel_AliceChoice>:
     #triples x>y>z: 14, #closed: 14, #open: 0
     (#closed/#triples) =  1.000
    Decimal('1')
   >>> from transitiveDigraphs import TransitiveDigraph
   >>> TransitiveDigraph.showTransitiveDigraph(cdg)
    Ranking by Choosing and Rejecting
     1st ranked ['I-FHK', 'I-UHB', 'I-USB', 'T-FHK']
       2nd ranked ['T-FHM', 'T-UD', 'T-UHB', 'T-USB']
       2nd last ranked ['T-FHM', 'T-UD', 'T-UHB', 'T-USB'])
     1st last ranked ['C-HKK', 'S-HKK'])
   >>> TransitiveDigraph.exportGraphViz(cdg,
   ...                 'strictOutranking')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to strictOutranking.dot
      0 subgraph { rank=same ; I_FHK; I_UHB; I_USB; T_FHK; }
      1 subgraph { rank=same; T_UHB; T_USB; T_UD; T_FHM; }
      2 subgraph { rank=same; S_HKK; C_HKK; }
    dot -Grankdir=TB -Tpng strictOutranking.dot -o strictOutranking.png

.. figure:: strictOutranking.png
   :name: strictOutranking1
   :width: 350 px
   :align: center

   The strict outranking relation	   

In :numref:`transitivePart` and in :numref:`strictOutranking1` we find actually confirmed  that all the *Graduate Interpreter* studies come first, followed by the *Qualified Translator* studies. Last come the *Köln Chamber of Commerce*'s specialized studies. This confirms again the high significance Alice attaches to the *attractiveness* of her further studies and of her future profession (see criteria *AS* and *AP* in :numref:`aliceHeatmap`).

Let us now, for instance, check the pairwise outranking situations observed between the *Graduate Interpreter* studies in *Köln* and the  *Graduate Interpreter* studies in *Saabrücken* (see *I-FHK* and *I-USB* in :numref:`aliceHeatmap`).

   >>> dg.showHTMLPairwiseOutrankings('I-FHK','I-USB')

.. figure:: pairwiseComparison.png
   :name: pairwiseComparison
   :width: 450 px
   :align: center

   Comparing the first and second best-ranked study programs	   

The *Köln* alternative is performing **at least as well as** the *Saarbrücken* alternative on all the performance criteria, except the *Annual income* (of significance 2/24). Conversely, the *Saarbrücken* alternative is clearly **outperformed** from the *geographical* (0/6) as well as from the *financial* perspective (2/6) (see :numref:`aliceCriteria`).

In a similar way, we may compute a *partial ranking* of all the potential study programs with the help of the :py:class:`~transitiveDigraphs.PartialBachetRankingDigraph` class (see :numref:`aliceRankingByChoosing` Line 2 below), which computes a :ref:`partial transitive ranking consensus <Partial-Ranking-Tutorial-label>` of the five best qualified :ref:`Bachet rankings <Bachet-Tutorial-label>`. Such partial transitive digraphs may be shown by **recursively extracting** :ref:`initial and terminal kernels <Bipolar-Valued-Kernels-Tutorial-label>` [BIS-1999]_.

.. code-block:: pycon
   :name: aliceRankingByChoosing
   :linenos:
   :caption: Partial ranking from a Bachet rankings consensus
   :emphasize-lines: 2,4-8,11-13,18,21,23

   >>> from transitiveDigraphs import PartialBachetRankingDigraph
   >>> pbr = PartialBachetRanking(dg,randomized=100,maxNbrOfRankings=5,seed=1)
   >>> pbr.bachetRankings
    [(+0.715,['I-FHK','I-USB','T-FHK','I-UHB','T-UD', 'T-USB','T-UHB','T-FHM','C-HKK','S-HKK']),
     (+0.700,['I-FHK','I-USB','T-FHK','T-UD', 'T-USB','I-UHB','T-UHB','T-FHM','C-HKK','S-HKK']),
     (+0.698,['I-FHK','I-UHB','I-USB','T-FHK','T-UD', 'T-USB','T-UHB','T-FHM','C-HKK','S-HKK']),
     (+0.692,['I-FHK','I-USB','I-UHB','T-FHK','T-UD', 'T-USB','T-UHB','T-FHM','S-HKK','C-HKK']),
     (+0.684,['I-FHK','I-USB','T-FHK','T-USB','I-UHB','T-UD', 'T-UHB','T-FHM','C-HKK','S-HKK'])]
   >>> pbr.showTransitiveDigraph()
    Ranking by Choosing and Rejecting
     1st ranked ['I-FHK']
       2nd ranked ['I-UHB', 'I-USB']
         3rd ranked ['T-FHK']
           4th ranked ['T-UD', 'T-USB']
           4th last ranked ['T-UD', 'T-USB'])
         3rd last ranked ['T-UHB'])
       2nd last ranked ['T-FHM'])
     1st last ranked ['C-HKK', 'S-HKK'])
   >>> dg.showCorrelation(dg.computeOrdinalCorrelation(pbr))
    Correlation indexes:
     Crisp ordinal correlation  : +0.799
     Epistemic determination    :  0.405
     Bipolar-valued equivalence : +0.323

In :numref:`aliceRankingByChoosing`, we find confirmed that the *Köln Interpreter* studies appear always first-ranked (Lines 4-8) and all the *Interpreter* studies are preferrred to the *Translator* studies (Lines 11-12). The *Köln Translater* studies are the preferred ones of all the *Translater* studies (Line 13). The *Foreign Correspondent* and the *Specialised Secretary* studies both appear last-ranked (Line 18). Notice by the way the high ordinal correlations of each one of the five *Bachet* rankings with the digraph *dg* (Lines 4-8). Their ranking consensus is hence also highly correlated with the given outranking digraph *dg* (+0.80) and supported by a criteria significance majority of 66% (Lines 21-23).

.. code-block:: pycon
   :linenos:

   >>> pbr.exportGraphViz('AlliceBestChoice')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to AlliceBestChoice.dot
     dot -Grankdir=TB -Tpng AlliceBestChoice.dot -o AlliceBestChoice.png

.. figure:: AliceBestChoice.png
   :name: alicePartialRanking
   :width: 150 px
   :align: center

   Partial ranking of the study programs	   

In :numref:`alicePartialRanking` we find the corresponding drawing of the partial ranking of the ten further study alternatives. We may notice there that the *Heidelberg* Interpreter studies do not compare well with the studies in *Saarbrücken*, *Düsseldorf* or *Köln*. 

Yet, how *robust* are our findings with respect to potential settings of the decision objectives' importance and the performance criteria significance ?
		
Robustness analysis
```````````````````
Alice considers her four decision objectives of *more or less* equal importance. Here we have, however, allocated *strictly equal* importance weights with *strictly* equi-significant criteria per objective. How robust is our previous best choice recommendation when, now, we would consider the importance of the objectives and, hence, the significance of the respective performance criteria to be *more or less uncertain* ?

To answer this question, we will consider the respective criteria significance weights *wj* to be **triangular random variables** in the range 0 to *2wj* with *mode* = *wj*. We may compute a corresponding **90%-confident outranking digraph** with the help of the :py:class:`~outrankingDigraphs.ConfidentBipolarOutrankingDigraph` constructor [22]_.

.. code-block:: pycon
   :name: aliceConfidentDigraph
   :linenos:
   :caption: The 90% confident outranking digraph
   :emphasize-lines: 11,15-16

   >>> from outrankingDigraphs import\
   ...         ConfidentBipolarOutrankingDigraph
   >>> cdg = ConfidentBipolarOutrankingDigraph(t,
   ...         distribution='triangular',confidence=90.0)
   >>> cdg
    *------- Object instance description ------*
    Instance class         : ConfidentBipolarOutrankingDigraph
    Instance name          : rel_AliceChoice_CLT
    # Actions              : 10
    # Criteria             : 9
    Size                   : 44
    Valuation domain       : [-1.00;1.00]
    Uncertainty model      : triangular(a=0,b=2w) 
    Likelihood domain      : [-1.0;+1.0] 
    Confidence level       : 90.0% 
    Confident credibility  : > abs(0.167) (58.3%) 
    Determinateness (%)    : 68.19

Of the original 67 valid outranking situations, we retain 44 outranking situations as being 90%-*confident* (see :numref:`aliceConfidentDigraph` Line 11). The corresponding 90%-*confident* **qualified majority** of criteria significance amounts to 14/24 = 58.3% (Line 15).  

Concerning now a 90%-*confident* best choice recommendation, we are lucky (see :numref:`aliceConfidentBestChoice` below). 

.. code-block:: pycon
   :name: aliceConfidentBestChoice
   :linenos:
   :caption: The 90% confident best choice recommendation
   :emphasize-lines: 2, 9-10,16-18

   >>> cdg.computeCondorcetWinners()
    ['I-FHK']
   >>> cdg.showChoiceRecommendation('Rubis')
    ***********************
    First choice recommendation(s) (BCR)
     (in decreasing order of determinateness)   
     Credibility domain: [-1.00,1.00]
     === >> potential first choice(s)
     choice              : ['I-FHK','I-UHB','I-USB',
                            'T-FHK','T-FHM']
      independence        : 0.00
      dominance           : 0.42
      absorbency          : 0.00
      covering (%)        : 20.00
      determinateness (%) : 61.25
      - most credible action(s) = { 'I-FHK': 0.75}
     === >> potential last choice(s) 
     choice              : ['C-HKK', 'I-UHB', 'I-USB', 'S-HKK',
                            'T-FHK', 'T-UD', 'T-UHB', 'T-USB']
      independence        : 0.00
      dominance           : -0.83
      absorbency          : 0.42
      covered (%)         : 31.25
      determinateness (%) : 50.00
      - most credible action(s) = { }

The *Graduate Interpreter* studies in Köln remain indeed a 90%-confident *Condorcet* winner (Line 2). Hence, the same study program also remains our 90%-confident most credible best choice supported by a continual 18/24 (87.5%) majority of the global criteria significance (see Lines 9-10 and 16-18).

When previously comparing the two best-ranked study programs (see :numref:`pairwiseComparison`), we have observed that *I-FHK* actually positively outranks *I-USB* on all four decision objectives. When admitting equi-significant criteria significance weights per objective, this outranking situation is hence valid independently of the importance weights Alice may allocate to each one of her decision objectives. 

We may compute these **unopposed** outranking situations [25]_ with help of the :py:class:`~outrankingDigraphs.UnOpposedBipolarOutrankingDigraph` constructor.

.. code-block:: pycon
   :name: aliceUnopposedOutrankings
   :linenos:
   :caption: Computing the unopposed outranking situations
   :emphasize-lines: 10,14

   >>> from outrankingDigraphs import UnOpposedBipolarOutrankingDigraph
   >>> uop = UnOpposedBipolarOutrankingDigraph(t)
   >>> uop
    *------- Object instance description ------*
     Instance class       : UnOpposedBipolarOutrankingDigraph
     Instance name        : AliceChoice_unopposed_outrankings
     # Actions            : 10
     # Criteria           : 9
     Size                 : 28
     Oppositeness (%)    : 58.21
     Determinateness (%)  : 62.94
     Valuation domain     : [-1.00;1.00]
   >>> uop.isTransitive()
    True

We keep 28 out the 67 standard outranking situations, which leads to an **oppositeness degree** of (1.0 - 28/67) = 58.21% (:numref:`aliceUnopposedOutrankings` Line 10). Remarkable furthermore is that this unopposed outranking digraph *uop* is actually *transitive*, i.e. modelling a *partial ranking* of the study programs (Line 14).

We may hence use the :py:meth:`~transitiveDigraphs.TransitiveDigraph.exportGraphViz` method of the :py:class:`~transitiveDigraphs.TransitiveDigraph` class for drawing the corresponding partial ranking.

.. code-block:: pycon
   :linenos:

   >>> from transitiveDigraphs import TransitiveDigraph
   >>> TransitiveDigraph.exportGraphViz(uop,ArrowHeads=True,
   ...           fileName='choice_unopposed')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to choice_unopposed.dot
     dot -Grankdir=TB -Tpng choice_unopposed.dot -o choice_unopposed.png

.. figure:: AliceChoice_unopposed.png
   :name: AliceChoice_unopposed
   :width: 200 px
   :align: center

   Unopposed partial ranking of the potential study programs

Again, when *equi-signficant* performance criteria are assumed per decision objective, we observe in :numref:`AliceChoice_unopposed` that *I-FHK* remains the stable best choice, *independently* of the actual importance weights that Alice may wish to allocate to her four decision objectives. A result that gets confirmed with an iterated weak Condorcet winners and losers extraction.

.. code-block:: pycon
   :linenos:

   >>> uop.showChoiceRecommendation('IteratedCondorcetWinners',
   ...                              version='weak',cwFusionType='average')
    ******************************************
    Iterated average weak Condorcet winners and losers
    ------------------------------------------
     1rst-choice: 'I-FHK' (+0.84)
       2nd-choice: 'T-FHK' (+0.56)
       2nd-choice: 'I-USB' (+0.48)
         3rd-choice: 'T-UD' (+0.50)
           indeterminate: 'I-UHB' (+0.00)
         3rd-reject: 'T-USB' (+0.50)
       2nd-reject: 'C-HKK' (+0.14)
       2nd-reject: 'T-UHB' (+0.81)
     1rst-reject: 'S-HKK' (+0.30)
     1rst-reject: 'T-FHM' (+0.49)
    -----------------------------------------
    Criteria significance majority in brakets
    Execution time: 0.028 sec.
    *****************************************

In view of her performance tableau in :numref:`aliceHeatmap`, *Graduate Interpreter* studies at the *Technical High School Köln*, thus, represent definitely **Alice's very best choice** and *Qualified Translator* at the *Technical High School München* the very last choice. 

.. seealso::

   - The study of a *real decision aid case* about choosing a best poster in a scientific conference [BIS-2015]_.
   - The tutorial on :ref:`Computing a best choice recommendation <Rubis-Tutorial-label>`.
   - :ref:`A new efficient choice recommender algorithm <Bipolar-Valued-Condorcet-Winners>`

Back to :ref:`Content Table <Tutorial-label>`

-------------

.. _THERanking-Tutorial-label:

The best academic *Computer Science* Depts: a *ranking* case study
------------------------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

In this tutorial, we are studying a ranking decision problem based on published data from the *Times Higher Education* (THE) *World University Rankings* 2016 by *Computer Science* (CS) subject [36]_. Several hundred academic CS Departments, from all over the world, were ranked that year following an overall numerical score based on the weighted average of five performance criteria: *Teaching* (the learning environment, 30%), *Research* (volume, income and reputation, 30%), *Citations* (research influence, 27.5%), *International outlook* (staff, students, and research, 7.5%), and *Industry income* (innovation, 5%).

To illustrate our *Digraph3* programming resources, we shall first have a look into the THE ranking data with short Python scripts. In a second Section, we shall relax the commensurability hypothesis of the ranking criteria and show how to similarly rank with multiple incommensurable performance criteria of ordinal significance. A third Section is finally devoted to introduce quality measures for qualifying ranking results.

The THE performance tableau
```````````````````````````

For our tutorial purpose, an extract of the published THE University rankings 2016 by computer science subject data, concerning the 75 first-ranked academic Institutions, is stored in a file named `the_cs_2016.py <_static/the_cs_2016.py>`_ of :py:class:`~perfTabs.PerformanceTableau` format [37]_.

.. code-block:: pycon
   :name: thecsPerfTab
   :linenos:
   :caption: The 2016 THE World University Ranking by CS subject

   >>> from perfTabs import PerformanceTableau
   >>> t = PerformanceTableau('the_cs_2016')
   >>> t
    *------- PerformanceTableau instance description ------*
     Instance class     : PerformanceTableau
     Instance name      : the_cs_2016
     # Actions          : 75
     # Objectives       : 5
     # Criteria         : 5
     NaN proportion (%) : 0.0
     Attributes         : ['name', 'description', 'actions',
                           'objectives', 'criteria',
			   'weightPreorder', 'NA', 'evaluation']

Potential *decision actions*, in our case here, are the 75 THE best-ranked *CS Departments*, all of them located at world renowned Institutions, like *California Institute of Technology*, *Swiss Federal Institute of Technology Zurich*, *Technical University München*, *University of Oxford* or the *National University of Singapore* (see :numref:`thecsActions` below). 

Instead of using prefigured *Digraph3* **show** methods, readily available for inspecting *PerformanceTableau* instances, we will illustrate below how to write small Python scripts for printing out its content.   

.. code-block:: pycon
   :name: thecsActions
   :caption: Printing the potential decision actions 	  
   :linenos:

   >>> for x in t.actions:
   ...     print('%s:\t%s (%s)' %\
   ...        (x,t.actions[x]['name'],t.actions[x]['comment']) )
   
    albt:	University of Alberta (CA)
    anu:	Australian National University (AU)
    ariz:	Arizona State University (US)
    bju:	Beijing University (CN)
    bro:	Brown University (US)
    calt:	California Institute of Technology (US)
    cbu:	Columbia University (US)
    chku:	Chinese University of Hong Kong (HK)
    cihk:	City University of Hong Kong (HK)
    cir:	University of California at Irvine (US)
    cmel:	Carnegie Mellon University (US)
    cou:	Cornell University (US)
    csb:	University of California at Santa Barbara (US)
    csd:	University Of California at San Diego (US)
    dut:	Delft University of Technology (NL)
    eind:	Eindhoven University of Technology (NL)
    ens:	Superior Normal School at Paris (FR)
    epfl:	Swiss Federal Institute of Technology Lausanne (CH)
    epfr:	Polytechnic school of Paris (FR)
    ethz:	Swiss Federal Institute of Technology Zurich (CH)
    frei:	University of Freiburg (DE)
    git:	Georgia Institute of Technology (US)
    glas:	University of Glasgow (UK)
    hels:	University of Helsinki (FI)
    hkpu:	Hong Kong Polytechnic University (CN)
    hkst:	Hong Kong University of Science and Technology (HK)
    hku:	Hong Kong University (HK)
    humb:	Berlin Humboldt University (DE)
    icl:	Imperial College London (UK)
    indis:	Indian Institute of Science (IN)
    itmo:	ITMO University (RU)
    kcl:	King's College London (UK)
    kist:	Korea Advances Institute of Science and Technology (KR)
    kit:	Karlsruhe Institute of Technology (DE)
    kth:	KTH Royal Institute of Technology (SE)
    kuj:	Kyoto University (JP)
    kul:	Catholic University Leuven (BE)
    lms:	Lomonosov Moscow State University (RU)
    man:	University of Manchester (UK)
    mcp:	University of Maryland College Park (US)
    mel:	University of Melbourne (AU)
    mil:	Polytechnic University of Milan (IT)
    mit:	Massachusetts Institute of Technology (US)
    naji:	Nanjing University (CN)
    ntu:	Nanyang Technological University of Singapore (SG)
    ntw:	National Taiwan University (TW)
    nyu:	New York University (US)
    oxf:	University of Oxford (UK)
    pud:	Purdue University (US)
    qut:	Queensland University of Technology (AU)
    rcu:	Rice University (US)
    rwth:	RWTH Aachen University (DE)
    shJi:	Shanghai Jiao Tong University (CN)
    sing:	National University of Singapore (SG)
    sou:	University of Southhampton (UK)
    stut:	University of Stuttgart (DE)
    tech:	Technion - Israel Institute of Technology (IL)
    tlavu:	Tel Aviv University (IR)
    tsu:	Tsinghua University (CN)
    tub:	Technical University of Berlin (DE)
    tud:	Technical University of Darmstadt (DE)
    tum:	Technical University of München (DE)
    ucl:	University College London (UK)
    ued:	University of Edinburgh (UK)
    uiu:	University of Illinois at Urbana-Champagne (US)
    unlu:	University of Luxembourg (LU)
    unsw:	University of New South Wales (AU)
    unt:	University of Toronto (CA)
    uta:	University of Texas at Austin (US)
    utj:	University of Tokyo (JP)
    utw:	University of Twente (NL)
    uwa:	University of Waterloo (CA)
    wash:	University of Washington (US)
    wtu:	Vienna University of Technology (AUS)
    zhej:	Zhejiang University (CN)

The THE authors base their ranking decisions on five objectives.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 8,12,14,16,18

   >>> for obj in t.objectives:
   ...     print('%s: %s (%.1f%%),\n\t%s' \
   ...          %  (obj,t.objectives[obj]['name'],
   ...              t.objectives[obj]['weight'],
   ...              t.objectives[obj]['comment'])
   ...          )
   
    Teaching: Best learning environment (30.0%),
	    Reputation survey; Staff-to-student ration;
	    Doctorate-to-student ratio,
	    Doctorate-to-academic-staff ratio, Institutional income.
    Research: Highest volume and repustation (30.0%),
	    Reputation survey; Research income; Research productivity
    Citations: Highest research influence (27.5%),
	    Impact.
    International outlook: Most international staff, students and research (7.5%),
	    Proportions of international students; of international staff;
	    international collaborations.
    Industry income: Best knowledge transfer (5.0%),
	    Volume.

With a cumulated importance of 87% (see above), *Teaching*, *Research* and *Citations* represent clearly the **major** ranking objectives. *International outlook* and *Industry income* are considered of **minor** importance (12.5%).

THE does, unfortunately, not publish the detail of their performance assessments for grading CS Depts with respect to each one of the five ranking objectives [39]_. The THE 2016 ranking publication reveals solely a compound assessment on a single *performance criteria* per ranking objective. The five retained performance criteria may be printed out as follows.

.. code-block:: pycon
   :linenos:

   >>> for g in t.criteria:
   ...     print('%s:\t%s, %s (%.1f%%)' \
   ...	      % (g,t.criteria[g]['name'],t.criteria[g]['comment'],
   ...	         t.criteria[g]['weight']) )
   
    gtch:	Teaching, The learning environment (30.0%)
    gres:	Research, Volume, income and reputation (30.0%)
    gcit:	Citations, Research influence (27.5%)
    gint:	International outlook, In staff, students and research (7.5%)
    gind:	Industry income, knowledge transfer (5.0%)

The largest part (87.5%) of criteria significance is, hence canonically, allocated to the major ranking criteria: *Teaching* (30%), *Research* (30%) and *Citations* (27.5%). The small remaining part (12.5%) goes to *International outlook* (7.5%) and *Industry income* (5%).

In order to render commensurable these performance criteria, the THE authors replace, per criterion, the actual performance grade obtained by each University with the corresponding **quantile** observed in the *cumulative distribution* of the performance grades obtained by all the surveyed institutions [40]_. The THE ranking is eventually determined by an **overall score** per University which corresponds to the **weighted average** of these five criteria quantiles (see :numref:`thecsScores` below).       

.. code-block:: pycon
   :name: thecsScores
   :caption: Computing the THE overall scores	  
   :linenos:

   >>> theScores = []
   >>> for x in t.actions:
   ...	   xscore = Decimal('0')
   ...	   for g in t.criteria:
   ...	       xscore += t.evaluation[g][x] *\
   ...			  (t.criteria[g]['weight']/Decimal('100'))
   ...	   theScores.append((xscore,x))

In :numref:`printingScores` Lines 15-16 below, we may thus notice that, in the 2016 edition of the *THE World University rankings* by CS subject, the *Swiss Federal Institute of Technology Zürich* is first-ranked with an overall score of 92.9; followed by the *California Institute of Technology* (overall score: 92.4) [38]_.

.. code-block:: pycon
   :name: printingScores
   :caption: Printing the ranked performance table	  
   :linenos:
   :emphasize-lines: 16-17

   >>> theScores.sort(reverse = True)
   >>> print('##  Univ \tgtch  gres  gcit  gint  gind  overall')
   >>> print('-------------------------------------------------') 
   >>> i = 1
   >>> for it in theScores:
   ...	   x = it[1]
   ...	   xScore = it[0]
   ...	   print('%2d: %s' % (i,x), end=' \t')
   ...	   for g in t.criteria:
   ...	       print('%.1f ' % (t.evaluation[g][x]),end=' ')
   ...	   print(' %.1f' % xScore)
   ...	   i += 1
   
    ##  Univ 	gtch  gres  gcit  gint  gind  overall
    -------------------------------------------------
     1: ethz 	89.2  97.3  97.1  93.6  64.1   92.9
     2: calt 	91.5  96.0  99.8  59.1  85.9   92.4
     3: oxf 	94.0  92.0  98.8  93.6  44.3   92.2
     4: mit 	87.3  95.4  99.4  73.9  87.5   92.1
     5: git 	87.2  99.7  91.3  63.0  79.5   89.9
     6: cmel 	88.1  92.3  99.4  58.9  71.1   89.4
     7: icl 	90.1  87.5  95.1  94.3  49.9   89.0
     8: epfl 	86.3  91.6  94.8  97.2  42.7   88.9
     9: tum 	87.6  95.1  87.9  52.9  95.1   87.7
    10: sing 	89.9  91.3  83.0  95.3  50.6   86.9
    11: cou 	81.6  94.1  99.7  55.7  45.7   86.6
    12: ucl 	85.5  90.3  87.6  94.7  42.4   86.1
    13: wash 	84.4  88.7  99.3  57.4  41.2   85.6
    14: hkst 	74.3  92.0  96.2  84.4  55.8   85.5
    15: ntu 	76.6  87.7  90.4  92.9  86.9   85.5
    16: ued 	85.7  85.3  89.7  95.0  38.8   85.0
    17: unt 	79.9  84.4  99.6  77.6  38.4   84.4
    18: uiu 	85.0  83.1  99.2  51.4  42.2   83.7
    19: mcp 	79.7  89.3  94.6  29.8  51.7   81.5
    20: cbu 	81.2  78.5  94.7  66.9  45.7   81.3
    21: tsu 	88.1  90.2  76.7  27.1  85.9   80.9
    22: csd 	75.2  81.6  99.8  39.7  59.8   80.5
    23: uwa 	75.3  82.6  91.3  72.9  41.5   80.0
    24: nyu 	71.1  77.4  99.4  78.0  39.8   79.7
    25: uta 	72.6  85.3  99.6  31.6  49.7   79.6
    26: kit 	73.8  85.5  84.4  41.3  76.8   77.9
    27: bju 	83.0  85.3  70.1  30.7  99.4   77.0
    28: csb 	65.6  70.9  94.8  72.9  74.9   76.2
    29: rwth 	77.8  85.0  70.8  43.7  89.4   76.1
    30: hku 	77.0  73.0  77.0  96.8  39.5   75.4
    31: pud 	76.9  84.8  70.8  58.1  56.7   75.2
    32: kist 	79.4  88.2  64.2  31.6  92.8   74.9
    33: kcl 	45.5  94.6  86.3  95.1  38.3   74.8
    34: chku 	64.1  69.3  94.7  75.6  49.9   74.2
    35: epfr 	81.7  60.6  78.1  85.3  62.9   73.7
    36: dut 	64.1  78.3  76.3  69.8  90.1   73.4
    37: tub 	66.2  82.4  71.0  55.4  99.9   73.3
    38: utj 	92.0  91.7  48.7  25.8  49.6   72.9
    39: cir 	68.8  64.6  93.0  65.1  40.4   72.5
    40: ntw 	81.5  79.8  66.6  25.5  67.6   72.0
    41: anu 	47.2  73.0  92.2  90.0  48.1   70.6
    42: rcu 	64.1  53.8  99.4  63.7  46.1   69.8
    43: mel 	56.1  70.2  83.7  83.3  50.4   69.7
    44: lms 	81.5  68.1  61.0  31.1  87.8   68.4
    45: ens 	71.8  40.9  98.7  69.6  43.5   68.3
    46: wtu 	61.8  73.5  73.7  51.9  62.2   67.9
    47: tech 	54.9  71.0  85.1  51.7  40.1   67.1
    48: bro 	58.5  54.9  96.8  52.3  38.6   66.5
    49: man 	63.5  71.9  62.9  84.1  42.1   66.3
    50: zhej 	73.5  70.4  60.7  22.6  75.7   65.3
    51: frei 	54.2  51.6  89.5  49.7  99.9   65.1
    52: unsw 	60.2  58.2  70.5  87.0  44.3   63.6
    53: kuj 	75.4  72.8  49.5  28.3  51.4   62.8
    54: sou 	48.2  60.7  75.5  87.4  43.2   62.1
    55: shJi 	66.9  68.3  62.4  22.8  38.5   61.4
    56: itmo 	58.0  32.0  98.7  39.2  68.7   60.5
    57: kul 	35.2  55.8  92.0  46.0  88.3   60.5
    58: glas 	35.2  52.5  91.2  85.8  39.2   59.8
    59: utw 	38.2  52.8  87.0  69.0  60.0   59.4
    60: stut 	54.2  60.6  61.1  36.3  97.8   58.9
    61: naji 	51.4  76.9  48.8  39.7  74.4   58.6
    62: tud 	46.6  53.6  75.9  53.7  66.5   58.3
    63: unlu 	35.2  44.2  87.4  99.7  54.1   58.0
    64: qut 	45.5  42.6  82.8  75.2  63.0   58.0
    65: hkpu 	46.8  36.5  91.4  73.2  41.5   57.7
    66: albt 	39.2  53.3  69.9  91.9  75.4   57.6
    67: mil 	46.4  64.3  69.2  44.1  38.5   57.5
    68: hels 	48.8  49.6  80.4  50.6  39.5   57.4
    69: cihk 	42.4  44.9  80.1  76.2  67.9   57.3
    70: tlavu 	34.1  57.2  89.0  45.3  38.6   57.2
    71: indis 	56.9  76.1  49.3  20.1  41.5   57.0
    72: ariz 	28.4  61.8  84.3  59.3  42.0   56.8
    73: kth 	44.8  42.0  83.6  71.6  39.2   56.4
    74: humb 	48.4  31.3  94.7  41.5  45.5   55.3
    75: eind 	32.4  48.4  81.5  72.2  45.8   54.4

It is important to notice that a ranking by weighted average scores requires *commensurable ranking criteria* of *precise decimal significance* and on wich a *precise decimal performance grading* is given. It is very unlikely that the THE 2016 performance assessments indeed verify these conditions. This tutorial shows how to relax these methodological requirements -precise commensurable criteria and numerical assessments- by following instead an epistemic bipolar-valued logic based ranking methodology.

Ranking with multiple incommensurable criteria of ordinal significance
``````````````````````````````````````````````````````````````````````

Let us, first, have a critical look at the THE performance criteria.

    >>> t.showHTMLCriteria(Sorted=False)

.. Figure:: the_cs_2016Criteria.png
    :name: thecsCriteria
    :width: 500pt
    :align: center

    The THE ranking criteria

Considering a very likely imprecision of the performance grading procedure, followed by some potential violation of uniform distributed quantile classes, we assume here that a performance quantile difference of up to **abs(2.5)%** is **insignificant**, whereas a difference of **abs(5)%** warrants a **clearly better**, resp. **clearly less good**, performance. With quantiles 94%, resp. 87.3%, *Oxford*'s CS teaching environment, for instance, is thus clearly better evaluated than that of the *MIT* (see :numref:`thecsScores` Lines 27-28). We shall furthermore assume that a **considerable** performance quantile difference of **abs(60)%**, observed on the three major ranking criteria: *Teaching*, *Research* and *Citations*, will trigger a **veto**, respectively a **counter-veto** against a *pairwise outranking*, respectively a *pairwise outranked* situation [BIS-2013]_.

The effect of these performance discrimination thresholds on the preference modelling may be inspected as follows.

.. code-block:: pycon
   :name: thecsDiscriminationThresholds
   :caption: Inspecting the performance discrimination thresholds	  
   :linenos:

   >>> t.showCriteria()
    *----  criteria -----*
    gtch 'Teaching'
      Scale = (Decimal('0.00'), Decimal('100.00'))
      Weight = 0.300 
      Threshold ind : 2.50 + 0.00x ;   percentile:  8.07
      Threshold pref : 5.00 + 0.00x ;  percentile: 15.75
      Threshold veto : 60.00 + 0.00x ; percentile: 99.75
    gres 'Research'
      Scale = (Decimal('0.00'), Decimal('100.00'))
      Weight = 0.300 
      Threshold ind : 2.50 + 0.00x ;   percentile:  7.86
      Threshold pref : 5.00 + 0.00x ;  percentile: 16.14
      Threshold veto : 60.00 + 0.00x ; percentile: 99.21
    gcit 'Citations'
      Scale = (Decimal('0.00'), Decimal('100.00'))
      Weight = 0.275 
      Threshold ind : 2.50 + 0.00x ;   percentile:  11.82
      Threshold pref : 5.00 + 0.00x ;  percentile:  22.99
      Threshold veto : 60.00 + 0.00x ; percentile: 100.00
    gint 'International outlook'
      Scale = (Decimal('0.00'), Decimal('100.00'))
      Weight = 0.075 
      Threshold ind : 2.50 + 0.00x ;  percentile:  6.45
      Threshold pref : 5.00 + 0.00x ; percentile: 11.75
    gind 'Industry income'
      Scale = (Decimal('0.00'), Decimal('100.00'))
      Weight = 0.050 
      Threshold ind : 2.50 + 0.00x ;  percentile: 11.82
      Threshold pref : 5.00 + 0.00x ; percentile: 21.51

Between 6% and 12% of the observed quantile differences are, thus, considered to be *insignificant*. Similarly, between 77% and 88% are considered to be *significant*. Less than 1% correspond to *considerable* quantile differences on both the *Teaching* and *Research* criteria; actually triggering an epistemic *polarisation* effect [BIS-2013]_.

Beside the likely imprecise performance discrimination, the **precise decimal** significance weights, as allocated by the THE authors to the five ranking criteria (see :numref:`thecsCriteria` Column *Weight*) are, as well, quite **questionable**. Significance weights may carry usually hidden strategies for rendering the performance evaluations commensurable in view of a numerical computation of the overall ranking scores. The eventual ranking result is thus as much depending on the precise values of the given criteria significance weights as, vice versa, the given precise significance weights are depending on the subjectively expected and accepted ranking results [42]_. We will therefore drop such precise weights and, instead, only require a corresponding criteria significance preorder: *gtch* = *gres* > *gcit* > *gint* > *gind*. *Teaching environment* and *Research volume and reputation* are equally considered most important, followed by *Research influence*. Than comes *International outlook in staff, students and research* and, least important finally, *Industry income and innovation*.

Both these working hypotheses: performance *discrimitation* thresholds and solely *ordinal* criteria significance, give us way to a ranking methodology based on **robust pairwise outranking** situations [BIS-2004b]_:

    - We say that CS Dept *x* **robustly outranks** CS Dept *y* when *x* positively outranks *y* with **all** significance weight vectors that are **compatible** with the *significance preorder*: *gtch* = *gres* > *gcit* > *gint* > *gind*;
    - We say that CS Dept *x* is **robustly outranked** by CS Dept *y* when *x* is positively outranked by *y* with **all** significance weight vectors that are **compatible** with the *significance preorder*: *gtch* = *gres* > *gcit* > *gint* > *gind*;
    - Otherwise, CS Depts *x* and *y* are considered to be **incomparable**.

A corresponding digraph constructor is provided by the :py:class:`~outrankingDigraphs.RobustOutrankingDigraph` class.

.. code-block:: pycon
   :name: robustthecsOutranking
   :caption: Computing the robust outranking digraph	  
   :linenos:
   :emphasize-lines: 8,13,18,22

   >>> from outrankingDigraphs import RobustOutrankingDigraph		     
   >>> rdg = RobustOutrankingDigraph(t)
   >>> rdg
    *------- Object instance description ------*
    Instance class       : RobustOutrankingDigraph
    Instance name        : robust_the_cs_2016
    # Actions            : 75
    # Criteria           : 5
    Size                 : 2993
    Determinateness (%)  : 78.16
    Valuation domain     : [-1.00;1.00]
   >>> rdg.computeIncomparabilityDegree(Comments=True)
    Incomparability degree (%) of digraph <robust_the_cs_2016>:
     #links x<->y y: 2775, #incomparable: 102, #comparable: 2673
     (#incomparable/#links) =  0.037
   >>> rdg.computeTransitivityDegree(Comments=True)
    Transitivity degree of digraph <robust_the_cs_2016>:
     #triples x>y>z: 405150, #closed: 218489, #open: 186661
     (#closed/#triples) =  0.539
   >>> rdg.computeSymmetryDegree(Comments=True)
    Symmetry degree (%) of digraph <robust_the_cs_2016>:
     #arcs x>y: 2673, #symmetric: 320, #asymmetric: 2353
     (#symmetric/#arcs) =  0.12

In the resulting digraph instance *rdg* (see :numref:`robustthecsOutranking` Line 8), we observe 2993 such **robust pairwise outranking** situations validated with a mean significance of 78% (Line 9). Unfortunately, in our case here, they do not deliver any complete linear ranking relation. The robust outranking digraph *rdg* contains in fact 102 incomparability situations (3.7%, Line 13); nearly half of its transitive closure is missing (46.1%, Line 18) and 12% of the positive outranking situations correspond in fact to symmetric *indifference* situations (Line 22).

Worse even, the digraph *rdg* admits furthermore a high number of outranking circuits.

.. code-block:: pycon
   :name: robustCircuits
   :caption: Inspecting outranking circuits	  
   :linenos:
   :emphasize-lines: 5,12

   >>> rdg.computeChordlessCircuits()
   >>> rdg.showChordlessCircuits()
    *---- Chordless circuits ----*
    145 circuits.
      1:  ['albt', 'unlu', 'ariz', 'hels'] , credibility : 0.300
      2:  ['albt', 'tlavu', 'hels'] , credibility : 0.150
      3:  ['anu', 'man', 'itmo'] , credibility : 0.250
      4:  ['anu', 'zhej', 'rcu'] , credibility : 0.250
    ...
    ...
     82:  ['csb', 'epfr', 'rwth'] , credibility : 0.250
     83:  ['csb', 'epfr', 'pud', 'nyu'] , credibility : 0.250
     84:  ['csd', 'kcl', 'kist'] , credibility : 0.250
    ...
    ...
    142:  ['kul', 'qut', 'mil'] , credibility : 0.250
    143:  ['lms', 'rcu', 'tech'] , credibility : 0.300
    144:  ['mil', 'stut', 'qut'] , credibility : 0.300
    145:  ['mil', 'stut', 'tud'] , credibility : 0.300

Among the 145 detected robust outranking circuits reported in :numref:`robustCircuits`, we notice, for instance, two outranking circuits of length 4 (see circuits #1 and #83). Let us explore below the bipolar-valued robust outranking characteristics :math:`r(x \succsim y)` of the first circuit.

.. code-block:: pycon
   :name: robustDenotation
   :caption: Showing the relation table with stability denotation	  
   :linenos:

   >>> rdg.showRelationTable(actionsSubset= ['albt','unlu','ariz','hels'],
   ...                       Sorted=False)
   
    * ---- Relation Table -----
     r/(stab)|  'albt' 'unlu' 'ariz' 'hels'   
        -----|------------------------------------------------------------
      'albt' |  +1.00  +0.30  +0.00  +0.00  
             |   (+4)   (+2)   (-1)   (-1)  
      'unlu' |  +0.00  +1.00  +0.40  +0.00  
             |   (+0)   (+4)   (+2)   (-1)  
      'ariz' |  +0.00  -0.12  +1.00  +0.40  
             |   (+1)   (-2)   (+4)   (+2)  
      'hels' |  +0.45  +0.00  -0.03  +1.00  
             |   (+2)   (+1)   (-2)   (+4)  
    Valuation domain: [-1.0; 1.0]
    Stability denotation semantics:
     +4|-4 : unanimous outranking | outranked situation;
     +2|-2 : outranking | outranked situation validated
	     with all potential significance weights that are
	     compatible with the given significance preorder;
     +1|-1 : validated outranking | outranked situation with
	     the given significance weights;
       0   : indeterminate relational situation.

In :numref:`robustDenotation`, we may notice that the robust outranking circuit ['albt', 'unlu', 'ariz', 'hels']  will reappear with all potential criteria significance weight vectors that are compatible with given preorder: *gtch* = *gres* > *gcit* > *gint* > *gind*. Notice also the (+1|-1) marked outranking situations, like the one between 'albt' and 'ariz'. The statement that '*Arizona State University* strictly  outranks *University of Alberta*' is in fact valid with the precise THE weight vector, but not with all potential weight vectors compatible with the given significance preorder. All these outranking situations are hence put into **doubt** (:math:`r(x \succsim y) = 0.00`) and the corresponding CS Depts, like *University of Alberta* and *Arizona State University*, become **incomparable** in a *robust outranking* sense.  

Showing many incomparabilities and indifferences; not being transitive and containing many robust outranking circuits; all these relational characteristics, make that no ranking algorithm, applied to digraph *rdg*, does exist that would produce a *unique* optimal linear ranking result. Methodologically, we are only left with *ranking heuristics*. In the previous tutorial on :ref:`ranking with multiple criteria <Ranking-Tutorial-label>` we have seen now several potential heuristic ranking rules that may be applied to rank from a pairwise outranking digraph; yet, delivering all potentially more or less diverging results. Considering the order of digraph *rdg* (75) and the largely unequal THE criteria significance weights, we rather opt, in this tutorial, for the :ref:`NetFlows ranking rule <NetFlows-Ranking-label>` [41]_. Its complexity in :math:`O(n^2)` is indeed quite tractable and, by avoiding potential *tyranny of short majority* effects, the *NetFlows* rule specifically takes the ranking criteria significance into a more fairly balanced account.

The *NetFlows* ranking result of the CS Depts may be computed explicitly as follows. 

.. code-block:: pycon
   :name: robustNetFlowsRanking
   :caption: Computing the robust *NetFlows* ranking	  
   :linenos:

   >>> nfRanking = rdg.computeNetFlowsRanking()
   >>> nfRanking
    ['ethz', 'calt', 'mit',  'oxf',   'cmel', 'git',  'epfl',
     'icl',  'cou',  'tum',  'wash',  'sing', 'hkst', 'ucl',
     'uiu',  'unt',  'ued',  'ntu',   'mcp',  'csd',  'cbu',
     'uta',  'tsu',  'nyu',  'uwa',   'csb',  'kit',  'utj',
     'bju',  'kcl',  'chku', 'kist',  'rwth', 'pud',  'epfr',
     'hku',  'rcu',  'cir',  'dut',   'ens',  'ntw',  'anu',
     'tub',  'mel',  'lms',  'bro',   'frei', 'wtu',  'tech',
     'itmo', 'zhej', 'man',  'kuj',   'kul',  'unsw', 'glas',
     'utw',  'unlu', 'naji', 'sou',   'hkpu', 'qut',  'humb',
     'shJi', 'stut', 'tud',  'tlavu', 'cihk', 'albt', 'indis',
     'ariz', 'kth',  'hels', 'eind',  'mil']

We actually obtain a very similar ranking result as the one obtained with the THE overall scores. The same group of seven Depts: *ethz*, *calt*, *mit*, *oxf*, *cmel*, *git* and *epfl*, is top-ranked. And a same group of Depts: *tlavu*, *cihk*, *indis*, *ariz*, *kth*, *'hels*, *eind*, and *mil* appears at the end of the list.

We may print out the difference between the *overall scores* based THE ranking and our *NetFlows* ranking with the following short Python script, where we make use of an ordered Python dictionary with *net flow scores*, stored in the *rdg.netFlowsRankingDict* attribute by the previous computation.

.. code-block:: pycon
   :name: printRobustNetFlowsRanking
   :caption: Comparing the robust *NetFlows* ranking with the THE ranking  
   :linenos:
   :emphasize-lines: 20-21,53,80

   >>> # rdg.netFlowsRankingDict: ordered dictionary with net flow
   >>> # scores stored in rdg by the computeNetFlowsRanking() method
   >>> # theScores = [(xScore_1,x_1), (xScore_2,x_2),... ]
   >>> # is sorted in decreasing order of xscores_i
   >>> print(\
   ...  ' NetFlows ranking   gtch  gres  gcit  gint  gind   THE ranking')
   
   >>> for i in range(75):
   ...     x = nfRanking[i]
   ...     xScore = rdg.netFlowsRankingDict[x]['netFlow']
   ...     thexScore,thex = theScores[i]
   ...     print('%2d: %s (%.2f) ' % (i+1,x,xScore), end=' \t')
   ...     for g in rdg.criteria:
   ...         print('%.1f ' % (t.evaluation[g][x]),end=' ')
   ...     print(' %s (%.2f)' % (thex,thexScore) )
   
     NetFlows ranking   gtch  gres  gcit  gint  gind   THE ranking
     1: ethz (116.95)  	89.2  97.3  97.1  93.6  64.1   ethz (92.88)
     2: calt (116.15)  	91.5  96.0  99.8  59.1  85.9   calt (92.42)
     3: mit (112.72)  	87.3  95.4  99.4  73.9  87.5   oxf (92.20)
     4: oxf (112.00)  	94.0  92.0  98.8  93.6  44.3   mit (92.06)
     5: cmel (101.60)  	88.1  92.3  99.4  58.9  71.1   git (89.88)
     6: git (93.40)  	87.2  99.7  91.3  63.0  79.5   cmel (89.43)
     7: epfl (90.88)  	86.3  91.6  94.8  97.2  42.7   icl (89.00)
     8: icl (90.62)  	90.1  87.5  95.1  94.3  49.9   epfl (88.86)
     9: cou (84.60)  	81.6  94.1  99.7  55.7  45.7   tum (87.70)
    10: tum (80.42)  	87.6  95.1  87.9  52.9  95.1   sing (86.86)
    11: wash (76.28)  	84.4  88.7  99.3  57.4  41.2   cou (86.59)
    12: sing (73.05)  	89.9  91.3  83.0  95.3  50.6   ucl (86.05)
    13: hkst (71.05)  	74.3  92.0  96.2  84.4  55.8   wash (85.60)
    14: ucl (66.78)  	85.5  90.3  87.6  94.7  42.4   hkst (85.47)
    15: uiu (64.80)  	85.0  83.1  99.2  51.4  42.2   ntu (85.46)
    16: unt (62.65)  	79.9  84.4  99.6  77.6  38.4   ued (85.03)
    17: ued (58.67)  	85.7  85.3  89.7  95.0  38.8   unt (84.42)
    18: ntu (57.88)  	76.6  87.7  90.4  92.9  86.9   uiu (83.67)
    19: mcp (54.08)  	79.7  89.3  94.6  29.8  51.7   mcp (81.53)
    20: csd (46.62)  	75.2  81.6  99.8  39.7  59.8   cbu (81.25)
    21: cbu (44.27)  	81.2  78.5  94.7  66.9  45.7   tsu (80.91)
    22: uta (43.27)  	72.6  85.3  99.6  31.6  49.7   csd (80.45)
    23: tsu (42.42)  	88.1  90.2  76.7  27.1  85.9   uwa (80.02)
    24: nyu (35.30)  	71.1  77.4  99.4  78.0  39.8   nyu (79.72)
    25: uwa (28.88)  	75.3  82.6  91.3  72.9  41.5   uta (79.61)
    26: csb (18.18)  	65.6  70.9  94.8  72.9  74.9   kit (77.94)
    27: kit (16.32)  	73.8  85.5  84.4  41.3  76.8   bju (77.04)
    28: utj (15.95)  	92.0  91.7  48.7  25.8  49.6   csb (76.23)
    29: bju (15.45)  	83.0  85.3  70.1  30.7  99.4   rwth (76.06)
    30: kcl (11.95)  	45.5  94.6  86.3  95.1  38.3   hku (75.41)
    31: chku (9.43)  	64.1  69.3  94.7  75.6  49.9   pud (75.17)
    32: kist (7.30)  	79.4  88.2  64.2  31.6  92.8   kist (74.94)
    33: rwth (5.00)  	77.8  85.0  70.8  43.7  89.4   kcl (74.81)
    34: pud (2.40)  	76.9  84.8  70.8  58.1  56.7   chku (74.23)
    35: epfr (-1.70)  	81.7  60.6  78.1  85.3  62.9   epfr (73.71)
    36: hku (-3.83)  	77.0  73.0  77.0  96.8  39.5   dut (73.44)
    37: rcu (-6.38)  	64.1  53.8  99.4  63.7  46.1   tub (73.25)
    38: cir (-8.20)  	68.8  64.6  93.0  65.1  40.4   utj (72.92)
    39: dut (-8.85)  	64.1  78.3  76.3  69.8  90.1   cir (72.50)
    40: ens (-8.97)  	71.8  40.9  98.7  69.6  43.5   ntw (72.00)
    41: ntw (-11.15)  	81.5  79.8  66.6  25.5  67.6   anu (70.57)
    42: anu (-11.50)  	47.2  73.0  92.2  90.0  48.1   rcu (69.79)
    43: tub (-12.20)  	66.2  82.4  71.0  55.4  99.9   mel (69.67)
    44: mel (-23.98)  	56.1  70.2  83.7  83.3  50.4   lms (68.38)
    45: lms (-25.43)  	81.5  68.1  61.0  31.1  87.8   ens (68.35)
    46: bro (-27.18)  	58.5  54.9  96.8  52.3  38.6   wtu (67.86)
    47: frei (-34.42)  	54.2  51.6  89.5  49.7  99.9   tech (67.06)
    48: wtu (-35.05)  	61.8  73.5  73.7  51.9  62.2   bro (66.49)
    49: tech (-37.95)  	54.9  71.0  85.1  51.7  40.1   man (66.33)
    50: itmo (-38.50)  	58.0  32.0  98.7  39.2  68.7   zhej (65.34)
    51: zhej (-43.70)  	73.5  70.4  60.7  22.6  75.7   frei (65.08)
    52: man (-44.83)  	63.5  71.9  62.9  84.1  42.1   unsw (63.65)
    53: kuj (-47.40)  	75.4  72.8  49.5  28.3  51.4   kuj (62.77)
    54: kul (-49.98)  	35.2  55.8  92.0  46.0  88.3   sou (62.15)
    55: unsw (-54.88)  	60.2  58.2  70.5  87.0  44.3   shJi (61.35)
    56: glas (-56.98)  	35.2  52.5  91.2  85.8  39.2   itmo (60.52)
    57: utw (-59.27)  	38.2  52.8  87.0  69.0  60.0   kul (60.47)
    58: unlu (-60.08)  	35.2  44.2  87.4  99.7  54.1   glas (59.78)
    59: naji (-60.52)  	51.4  76.9  48.8  39.7  74.4   utw (59.40)
    60: sou (-60.83)  	48.2  60.7  75.5  87.4  43.2   stut (58.85)
    61: hkpu (-62.05)  	46.8  36.5  91.4  73.2  41.5   naji (58.61)
    62: qut (-66.17)  	45.5  42.6  82.8  75.2  63.0   tud (58.28)
    63: humb (-68.10)  	48.4  31.3  94.7  41.5  45.5   unlu (58.04)
    64: shJi (-69.72)  	66.9  68.3  62.4  22.8  38.5   qut (57.99)
    65: stut (-69.90)  	54.2  60.6  61.1  36.3  97.8   hkpu (57.69)
    66: tud (-70.83)  	46.6  53.6  75.9  53.7  66.5   albt (57.63)
    67: tlavu (-71.50)  34.1  57.2  89.0  45.3  38.6   mil (57.47)
    68: cihk (-72.20)  	42.4  44.9  80.1  76.2  67.9   hels (57.40)
    69: albt (-72.33)  	39.2  53.3  69.9  91.9  75.4   cihk (57.33)
    70: indis (-72.53)  56.9  76.1  49.3  20.1  41.5   tlavu (57.19)
    71: ariz (-75.10)  	28.4  61.8  84.3  59.3  42.0   indis (57.04)
    72: kth (-77.10)  	44.8  42.0  83.6  71.6  39.2   ariz (56.79)
    73: hels (-79.55)  	48.8  49.6  80.4  50.6  39.5   kth (56.36)
    74: eind (-82.85)  	32.4  48.4  81.5  72.2  45.8   humb (55.34)
    75: mil (-83.67)  	46.4  64.3  69.2  44.1  38.5   eind (54.36)

The first inversion we observe in :numref:`printRobustNetFlowsRanking` (Lines 20-21) concerns *Oxford University* and the *MIT*, switching positions 3 and 4. Most inversions are similarly short and concern only switching very close positions in either way. There are some slightly more important inversions concerning, for instance, the *Hong Kong University* CS Dept, ranked into position 30 in the THE ranking and here in the position 36 (Line 53). The opposite situation may also happen; the *Berlin Humboldt University* CS Dept, occupying the 74th position in the THE ranking, advances in the *NetFlows* ranking to position 63 (Line 80).

In our bipolar-valued epistemic framework, the *NetFlows* score of any CS Dept *x* (see :numref:`printRobustNetFlowsRanking`) corresponds to the criteria significance support for the logical statement (*x* is *first*-ranked). Formally 

   r(*x* is *first*-ranked) :math:`= \; \sum_{y \neq x} r\big((x \succsim y) \,+\, (y \not\succsim x)\big) \;=\; \sum_{y \neq x} \big(r(x \succsim y) - r(y \succsim x)\big)`

Using the robust outranking characteristics of digraph *rdg*, we may thus explicitly compute, for instance, *ETH Zürich*'s score, denoted *nfx* below.

.. code-block:: pycon	  
   :linenos:

   >>> x = 'ethz'
   >>> nfx = Decimal('0')
   >>> for y in rdg.actions:
   ...     if x != y:
   ...         nfx += (rdg.relation[x][y] - rdg.relation[y][x])
   
.. code-block:: pycon	  
   :linenos:
   
   >>> print(x, nfx)
    ethz 116.950

In :numref:`printRobustNetFlowsRanking` (Line 18), we may now verify that *ETH Zürich* obtains indeed the highest *NetFlows* score, and gives, hence the **most credible** *first*-ranked CS Dept of the 75 potential candidates.

How may we now convince the reader, that our pairwise outranking based ranking result here appears more objective and trustworthy, than the classic value theory based THE ranking by overall scores?  

How to judge the quality of a ranking result?
`````````````````````````````````````````````

In a multiple criteria based ranking problem, inspecting pairwise marginal performance differences may give objectivity to global preferential statements. That a CS Dept *x* convincingly outranks Dept *y* may thus conveniently be checked. The *ETH Zürich* CS Dept is, for instance, first ranked before *Caltech*'s Dept in both previous rankings. Lest us check the preferential reasons.

.. code-block:: pycon
   :name: pairwiseComparisons
   :caption: Comparing pairwise criteria performances	  
   :linenos:
   :emphasize-lines: 9,16

   >>> rdg.showPairwiseOutrankings('ethz','calt')
    *------------  pairwise comparisons ----*
    Valuation in range: -100.00 to +100.00
    Comparing actions : (ethz, calt)
    crit. wght.  g(x)  g(y)    diff  	| ind   pref    r() 	| 
    -------------------------------  	 ------------------------
    gcit   27.50  97.10  99.80  -2.70 	| 2.50  5.00   +0.00 	| 
    gind   5.00  64.10  85.90  -21.80 	| 2.50  5.00   -5.00 	| 
    gint   7.50  93.60  59.10  +34.50 	| 2.50  5.00   +7.50 	| 
    gres   30.00  97.30  96.00  +1.30 	| 2.50  5.00   +30.00 	| 
    gtch   30.00  89.20  91.50  -2.30 	| 2.50  5.00   +30.00 	| 
                                            r(x >= y): +62.50
    crit. wght.  g(y)  g(x)    diff  	| ind   pref    r() 	|
    -------------------------------  	 ------------------------
    gcit   27.50  99.80  97.10  +2.70 	| 2.50  5.00   +27.50 	| 
    gind   5.00  85.90  64.10  +21.80 	| 2.50  5.00    +5.00 	| 
    gint   7.50  59.10  93.60  -34.50 	| 2.50  5.00    -7.50 	| 
    gres   30.00  96.00  97.30  -1.30 	| 2.50  5.00   +30.00 	| 
    gtch   30.00  91.50  89.20  +2.30 	| 2.50  5.00   +30.00 	| 
                                            r(y >= x): +85.00

A significant positive performance difference (+34.50), concerning the *International outlook* criterion (of 7,5% significance), may be observed in favour of the *ETH Zürich* Dept (Line 9 above). Similarly, a significant positive performance difference (+21.80), concerning the *Industry income* criterion (of 5% significance), may be observed, this time, in favour of the *Caltech* Dept. The former, larger positive, performance difference, observed on a more significant criterion, gives so far a first convincing argument of 12.5% significance for putting *ETH Zürich* first, before *Caltech*. Yet, the slightly positive performance difference (+2.70) between *Caltech* and *ETH Zürich* on the *Citations* criterion (of 27.5% significance) confirms an *at least as good as* situation in favour of the *Caltech* Dept.

The inverse negative performance difference (-2.70), however, is neither *significant* (< -5.00), nor insignificant (> -2.50), and does hence **neither confirm nor infirm** a *not at least as good as* situation in disfavour of *ETH Zürich*. We observe here a convincing argument of 27.5% significance for putting *Caltech* first, before *ETH Zürich*.

Notice finally, that, on the *Teaching* and *Research* criteria of total significance 60%, both Depts do, with performance differences < abs(2.50), one as well as the other. As these two major performance criteria necessarily support together always the highest significance with the imposed significance weight preorder: *gtch* = *gres* > *gcit* > *gint* > *gind*, both outranking situations get in fact globally confirmed at stability level *+2* (see the advanced topic :ref:`on stable outrankings with multiple criteria of ordinal significance <Stable-Outranking-Tutorial-label>`).

We may well illustrate all such *stable outranking* situations with a browser view of the corresponding robust relation map using our *NetFlows* ranking.

   >>> rdg.showHTMLRelationMap(tableTitle='Robust Outranking Map',
   ...                         rankingRule='NetFlows')

.. figure:: the_cs_RelationMap.png
	   :name: theRelationMap
	   :width: 600 px
	   :align: center

	   Relation map of the robust outranking relation

In :numref:`theRelationMap`, **dark green**, resp. **light green** marked positions show *certainly*, resp. *positively* valid **outranking** situations, whereas **dark red**, resp. **light red** marked positions show *certainly*, respectively *positively* valid **outranked** situations. In the left upper corner we may verify that the five top-ranked Depts (['ethz', 'calt', 'oxf', 'mit', 'cmel']) are indeed mutually outranking each other and thus are to be considered all *indifferent*. They are even robust *Condorcet* winners, i.e positively outranking all other Depts. We may by the way notice that no certainly valid outranking (dark green) and no certainly valid outranked situations (dark red) appear **below**, resp. **above** the principal diagonal; none of these are hence violated by our *netFlows* ranking.

The non reflexive **white** positions in the relation map, mark outranking or outranked situations that are **not robust** with respect to the given significance weight preorder. They are, hence, put into doubt and set to the *indeterminate* characteristic value **0**.

By measuring the **ordinal correlation** with the underlying pairwise *global* and *marginal* robust outranking situations, the **quality** of the robust *netFlows* ranking result may be formally evaluated [27]_.  

.. code-block:: pycon
   :name: robustNetFlowsRankingQuality
   :caption: Measuring the quality of the *NetFlows* ranking result	  
   :linenos:

   >>> corrnf = rdg.computeRankingCorrelation(nfRanking)
   >>> rdg.showCorrelation(corrnf)   
    Correlation indexes:
     Crisp ordinal correlation  : +0.901
     Epistemic determination    :  0.563
     Bipolar-valued equivalence : +0.507

In :numref:`robustNetFlowsRankingQuality` (Line 4), we may notice that the *NetFlows* ranking result is indeed highly ordinally correlated (+0.901, in *Kendall*'s index *tau* sense) with the pairwise global robust outranking relation. Their bipolar-valued *relational equivalence*  value (+0.51, Line 6) indicates a more than 75% criteria significance support.

We may as well check how the *netFlows* ranking rule is actually balancing the five ranking criteria.

.. code-block:: pycon	  
   :linenos:

   >>> rdg.showRankingConsensusQuality(nfRanking)
    Criterion (weight): correlation
    -------------------------------
      gtch (0.300): +0.660
      gres (0.300): +0.638
      gcit (0.275): +0.370
      gint (0.075): +0.155
      gind (0.050): +0.101
     Summary:
     Weighted mean marginal correlation (a): +0.508
     Standard deviation (b)                : +0.187
     Ranking fairness (a)-(b)              : +0.321

The correlations with the marginal performance criterion rankings are nearly respecting the given significance weights preorder: *gtch* ~ *gres* > *gcit* > *gint* > *gind* (see above Lines 4-8). The mean *marginal correlation* is quite high (+0.51). Coupled with a low standard deviation (0.187), we obtain a rather fairly balanced ranking result (Lines 10-12). 

We may also inspect the mutual correlation indexes observed between the marginal criterion robust outranking relations. 

.. code-block:: pycon	  
   :linenos:

   >>> rdg.showCriteriaCorrelationTable()
    Criteria ordinal correlation index
	 |  gcit    gind    gint    gres    gtch   
    -----|------------------------------------------
    gcit | +1.00   -0.11   +0.24   +0.13   +0.17   
    gind |         +1.00   -0.18   +0.15   +0.15   
    gint |                 +1.00   +0.04   -0.00   
    gres |                         +1.00   +0.67   
    gtch |                                 +1.00   

Slightly contradictory (-0.11) appear the *Citations* and *Industrial income* criteria (Line 5 Column 3). Due perhaps to potential confidentiality clauses, it seams not always possible to publish industrially relevant research results in highly ranked journals. However, criteria *Citations* and *International outlook* show a slightly positive correlation (+0.24, Column 4), whereas the *International outlook* criterion shows no apparent correlation with both the major *Teaching* and *Research* criteria. The latter are however highly correlated (+0.67. Line 9 Column 6).

A *Principal Component Analysis* may well illustrate the previous findings.

   >>> rdg.export3DplotOfCriteriaCorrelation(graphType='png')

.. Figure:: the_cs_3Dcorrelation.png
    :name: thecs3Dcorrelation
    :width: 400pt
    :align: center

    3D PCA plot of the pairwise criteria correlation table

In :numref:`thecs3Dcorrelation` (factors 1 and 2 plot) we may notice, first, that more than 80% of the total variance of the previous correlation table is explained by the apparent opposition between the marginal outrankings of criteria: *Teaching*, *Research* & *Industry income* on the left side, and the marginal outrankings of criteria: *Citations* & *international outlook* on the right side. Notice also in the left lower corner the nearly identical positions of the marginal outrankings of the major *Teaching* & *Research* criteria. In the factors 2 and 3 plot, about 30% of the total variance is captured by the opposition between the marginal outrankings of the *Teaching* & *Research* criteria and the marginal outrankings of the *Industrial income* criterion. Finally, in the factors 1 and 3 plot, nearly 15% of the total variance is explained by the opposition between the marginal outrankings of the *International outlook* criterion and the marginal outrankings of the *Citations* criterion.

It may, finally, be interesting to assess, similarly, the ordinal correlation of the THE overall scores based ranking with respect to our robust outranking situations.

.. code-block:: pycon
   :name: theRankingQuality
   :caption: Computing the ordinal quality of the THE ranking	  
   :linenos:

   >>> # theScores = [(xScore_1,x_1), (xScore_2,x_2),... ]
   >>> # is sorted in decreasing order of xscores
   >>> theRanking = [item[1] for item in theScores]
   >>> corrthe = rdg.computeRankingCorrelation(theRanking)
   >>> rdg.showCorrelation(corrthe)
    Correlation indexes:
     Crisp ordinal correlation  : +0.907
     Epistemic determination    :  0.563
     Bipolar-valued equivalence : +0.511
   >>> rdg.showRankingConsensusQuality(theRanking)
    Criterion (weight): correlation
    -------------------------------
     gtch (0.300): +0.683
     gres (0.300): +0.670
     gcit (0.275): +0.319
     gint (0.075): +0.161
     gind (0.050): +0.106
    Summary:
     Weighted mean marginal correlation (a): +0.511
     Standard deviation (b)                : +0.210
     Ranking fairness (a)-(b)              : +0.302

The THE ranking result is similarly correlated (+0.907, Line 7) with the pairwise global robust outranking relation. By its overall weighted scoring rule, the THE ranking induces marginal criterion correlations that are naturally compatible with the given significance weight preorder (Lines 13-17). Notice that the mean marginal correlation is of a similar value (+0.51, Line 19) as the *netFlows* ranking's. Yet, its standard deviation is higher, which leads to a slightly less fair balancing of the three major ranking criteria.

To conclude, let us emphasize, that, without any commensurability hypothesis and by taking, furthermore, into account, first, the always present more or less imprecision of any performance grading and, secondly, solely ordinal criteria significance weights, we may obtain here with our robust outranking approach a very similar ranking result with more or less a same, when not better, preference modelling quality. A convincing heatmap view of the 25 first-ranked Institutions may be generated in the default system browser with following command.

.. code-block:: pycon
   :linenos:

   >>> rdg.showHTMLPerformanceHeatmap(
   ...       WithActionNames=True,
   ...       outrankingModel='this',
   ...       rankingRule='NetFlows',
   ...       ndigits=1,
   ...       Correlations=True,
   ...       fromIndex=0,toIndex=25)

.. Figure:: theHeatmap.png
    :width: 600pt
    :align: center

    Extract of a heatmap browser view on the *NetFlows* ranking result

As an exercise, the reader is invited to try out other robust outranking based ranking heuristics. Notice also that we have not challenged in this tutorial the THE provided criteria significance preorder. It would be very interesting to consider the five ranking objectives as equally important and, consequently, consider the ranking criteria to be equisignificant. Curious to see the ranking results under such settings.

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _RatingUniversities-Tutorial-label:

The best students, where do they study? A *rating* case study
-------------------------------------------------------------

.. contents:: 
	:depth: 2
	:local:

In 2004, the German magazine *Der Spiegel*, with the help of *McKinsey & Company* and *AOL*, conducted an extensive online survey, assessing the apparent quality of German University students [28]_. More than 80,000 students, by participating, were questioned on their 'Abitur' and university exams' marks, time of studies and age, grants, awards and publications, IT proficiency, linguistic skills, practical work experience, foreign mobility and civil engagement. Each student received in return a *quality score* through a specific weighing of the collected data which depended on the subject the student is mainly studying. [29]_.

The eventually published results by the *Spiegel* magazine concerned nearly 50,000 students, enroled in one of fifteen popular academic subjects, like *German Studies*, *Life Sciences*, *Psychology*, *Law*  or *CS*. Publishing only those subject-University combinations, where at least 18 students had correctly filled in the questionnaire, left 41 German Universities where, for at least eight out of the fifteen subjects, an average enrolment quality score could be determined [29]_.

Based on this published data [28]_, we would like to present and discuss in this tutorial, how to **rate** the apparent global *enrolment quality* of these 41 higher education institutions with the help of our *Digraph3* software ressources.

The performance tableau
```````````````````````

Published data of the 2004 *Spiegel* student survey is stored, for our evaluation purpose here, in a file named `studentenSpiegel04.py <_static/studentenSpiegel04.py>`_ of :py:class:`~perfTabs.PerformanceTableau` format [32]_.

.. code-block:: pycon
   :name: stSpPerfTab
   :linenos:
   :caption: The 2004 Spiegel students survey data

   >>> from perfTabs import PerformanceTableau
   >>> t = PerformanceTableau('studentenSpiegel04')
   >>> t
    *------- PerformanceTableau instance description ------*
     Instance class    : PerformanceTableau
     Instance name     : studentenSpiegel04
     # Actions         : 41 (Universities)
     # Criteria        : 15 (academic subjects)
     NA proportion (%) : 27.3
     Attributes        : ['name', 'actions', 'objectives',
                          'criteria', 'weightPreorder',
			  'evaluation']
   >>> t.showHTMLPerformanceHeatmap(ndigits=1,
   ...                              rankingRule=None)


.. Figure:: ratingData.png
   :name: qualityScores
   :width: 600px
   :alt: Average quality scores of German University Students

   Average quality of enroled students per academic subject

In :numref:`qualityScores`, the fifteen popular academic subjects are grouped into topical '*Faculties*': - *Humanities*; - *Law, Economics & Management*; - *Life Sciences & Medicine*; - *Natural Sciences & Mathematics*; and - *Technology*. All fifteen subjects are considered *equally significant* for our evaluation problem (see Row 2). The recorded average enrolment quality scores appear coloured along a 7-tiling scheme per subject (see last Row).

We may by the way notice that *TU Dresden* is the only Institution showing enrolment quality scores in all the fifteen academic subjects. Whereas, on the one side, *TU München* and *Kaiserslautern* are only valuated in *Sciences* and *Technology* subjects. On the other side, *Mannheim*, is only valuated in *Humanities* and *Law, Economics & Management* studies. Most of the 41 Universities are not valuated in *Engineering* studies. We are, hence, facing a large part (27.3%) of irreducible missing data (see :numref:`stSpPerfTab` Line 9 and the advanced topic on :ref:`coping with missing data <CopingMissing-Data-label>`).

Details of the enrolment quality criteria (the academic subjects) may be consulted in a browser view (see :numref:`spiegelCriteria` below).

   >>> t.showHTMLCriteria()

.. figure:: spiegelCriteria.png
   :name: spiegelCriteria
   :width: 750 px
   :align: center

   Details of the rating criteria

The evaluation of the individual quality score for a participating student actually depends on his or her mainly enroled subject [29]_. The apparent quality measurement scales thus largely differ indeed from subject to subject (see :numref:`spiegelCriteria`), like *Law Studies* (35.0 - 65-0) and *Politology* (50.0 - 70.0). The recorded average enrolment quality scores, hence, are in fact **incommensurable** between the subjects.

To take furthermore into account a potential and very likely *imprecision* of the individual quality scores' computation, we shall assume that, for all subjects, an average enrolment quality score difference of **0.1** is **insignificant**, wheras a difference of **0.5** is sufficient to *positively* attest a **better** enrolment quality.

The apparent *incommensurability* and very likely *imprecision* of the recorded average enrolment quality scores, renders **meaningless** any global averaging over the subjects per University of the enrolment quality. We shall therefore, similarly to the methodological approach of the *Spiegel* authors [29]_, proceed with an **order statistics** based *rating-by-ranking* approach (see tutorial on :ref:`rating with learned quantile norms <LearnedRating-Tutorial-label>`).

Rating-by-ranking with lower-closed quantile limits
```````````````````````````````````````````````````

The Spiegel authors opted indeed for a simple 3-tiling of the Universities per valuated academic subject, followed by an average *Borda* scores based global ranking [29]_. Here, our **epistemic logic** based **outranking approach**, allows us, with adequate choices of *indifference* (0.1) and *preference* (0.5) discrimination thresholds, to estimate **lower-closed 9-tiles** of the enrolment quality scores per subject and rank conjointly, with the help of the *Copeland* ranking rule [34]_ applied to a corresponding *bipolar-valued outranking* digraph, the 41 Universities **and** the lower limits of the estimated 9-tiles limits.

We need therefore to, first, estimate, with the help of the :py:class:`~performanceQuantiles.PerformanceQuantiles` constructor, the lowerclosed  9-tiling of the average enrolment quality scores per academic subject.

.. code-block:: pycon
   :name: performanceQuantiles
   :linenos:
   :caption: Computing 9-tiles of the enrolment quality scores per subject

   >>> from performanceQuantiles import PerformanceQuantiles
   >>> pq = PerformanceQuantiles(t,numberOfBins=9,LowerClosed=True)
   >>> pq
    *------- PerformanceQuantiles instance description ------*
     Instance class   : PerformanceQuantiles
     Instance name    : 9-tiled_performances
     # Criteria       : 15
     # Quantiles      : 9 (LowerClosed)
     # History sizes  : {'germ': 39, 'pol': 34, 'psy': 34, 'soc': 32,
                         'law': 32, 'eco': 21, 'mgt': 34,
			 'bio': 34, 'med': 28,
			 'phys': 37, 'chem': 35, 'math': 27,
			 'info': 33, 'elec': 14, 'mec': 13, }

The *history sizes*, reported in :numref:`performanceQuantiles` above, indicate the number of Universities valuated in each one of the popular fifteen subjects. *German Studies*, for instance, are valuated for 39 out of 41 Universities, whereas *Electrical* and *Mechanical Engineering* are only valuated for 14, respectively 13 Institutions. None of the fifteen subjects are valuated in all the 41 Universities [30]_. 

We may inspect the resulting 9-tiling limits in a browser view.

   >>> pq.showHTMLLimitingQuantiles(Transposed=True,Sorted=False,
   ...	   ndigits=1,title='9-tiled quality score limits')

.. figure:: score9Limits.png
   :name: score9Limits
   :width: 350 px
   :align: center

   9-tiling quality score limits per academic subject

In :numref:`score9Limits`, we see confirmed again the **incommensurability** between the subjects, we noticed already in the apparent enrolment quality scoring , especially between *Law Studies* (39.1 - 51.1) and *Politology* (50.5 - 65.9). Universities valuated in *Law studies* but not in *Politology*, like the University of *Bielefeld*, would see their enrolment quality *unfairly weakened* when simply averaging the enrolment quality scores over valuated subjects.

We add, now, these 9-tiling quality score limits to the enrolment quality records of the 41 Universities and rank all these records conjointly together with the help of the :py:class:`~sortingDigraphs.LearnedQuantilesRatingDigraph` constructor and by using the :ref:`Copeland ranking rule <Copeland-Ranking-label>`.

   >>> from sortingDigraphs import LearnedQuantilesRatingDigraph
   >>> lqr = LearnedQuantilesRatingDigraph(pq,t,
   ...                                     rankingRule='Copeland')

The resulting ranking of the 41 Universities including the lower-closed 9-tiling score limits may be nicely illustrated  with the help of a corresponding heatmap view (see :numref:`ninetiledHeatmap`). 

   >>> lqr.showHTMLRatingHeatmap(colorLevels=7,Correlations=True,
   ...             ndigits=1,rankingRule='Copeland')

.. figure:: nineTilingResult.png
   :name: ninetiledHeatmap
   :width: 650 px
   :align: center

   Heatmap view of the 9-tiles rating-by-ranking result

The *ordinal correlation* (+0.967) [35]_ of the *Copeland ranking* with the underlying bipolar-valued outranking digraph is very high (see :numref:`ninetiledHeatmap` Row 1). Most correlated subjects with this *rating-by-ranking* result appear to be *German Studies* (+0.51), *Chemistry* (+0.48), *Management* (+0.47) and *Physics* (+0.46). Both *Electrical* (+0.07) and *Mechanical Engineering* (+0.05) are the less correlated subjects (see Row 3).

From the actual ranking position of the lower 9-tiling limits, we may now immediately deduce the 9-tile enrolment quality equivalence classes. No University reaches the highest 9-tile (:math:`[0.89 - [`). In the lowest 9-tile (:math:`[0.00- 0.11]`) we find the University *Duisburg*. The complete rating result may be easily printed out as follows.

.. code-block:: pycon
   :name: quantilesRating
   :linenos:
   :caption: Rating the Universities into enrolment quality 9-tiles 

   >>> lqr.showQuantilesRating()
    *-------- Quantiles rating result ---------
     [0.89 - 1.00] []
     [0.78 - 0.89[ ['tum', 'frei', 'kons', 'leip', 'mu', 'hei']
     [0.67 - 0.78[ ['stu', 'berh']
     [0.56 - 0.67[ ['aug', 'mnh', 'tueb', 'mnst', 'jena',
                    'reg', 'saar']
     [0.44 - 0.56[ ['wrzb', 'dres', 'ksl', 'marb', 'berf',
                    'chem', 'koel', 'erl', 'tri']
     [0.33 - 0.44[ ['goet', 'main', 'bon', 'brem']
     [0.22 - 0.33[ ['fran', 'ham', 'kiel', 'aach',
                    'bertu', 'brau', 'darm']
     [0.11 - 0.22[ ['gie', 'dsd', 'bie', 'boc', 'han']
     [0.00 - 0.11[ ['duis']

Following Universities: *TU München*, *Freiburg*, *Konstanz*, *Leipzig*, *München* as well as  *Heidelberg*, appear best rated in the eigth 9-tile (:math:`[0.78 - 0.89[`, see :numref:`quantilesRating` Line 4). Lowest-rated in the first 9-tile, as mentioned before, appears University *Duisburg* (Line 14). Midfield, the fifth 9-tile (:math:`[0.44 - 0.56[`), consists of the Universities *Würzburg*, *TU Dresden*, *Kaiserslautern*, *Marburg*, *FU Berlin*, *Chemnitz*, *Köln* , *Erlangen-Nürnberg* and *Trier* (Lines 8-9).

A corresponding *graphviz* drawing may well illustrate all these enrolment quality equivalence classes.

   >>> lqr.exportRatingByRankingGraphViz(fileName='ratingResult',
   ...				 graphSize='12,12')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to ratingResult.dot
     dot -Grankdir=TB -Tpdf dot -o ratingResult.png

.. figure:: ratingResult.png
   :name: ratingResult
   :width: 500 px
   :align: center

   Drawing of the 9-tiles rating-by-ranking result

We have noticed in the tutorial on :ref:`ranking with multiple criteria <Ranking-Tutorial-label>`, that there is not a single optimal rule for ranking from a given outranking digraph. The *Copeland* rule, for instance, has the advantage of being *Condorcet* consistent, i.e. when the outranking digraph models in fact a linear ranking, this ranking will necessarily be the result of the *Copeland* rule. When this is not the case, and especially when the outranking digraph shows many circuits, all potential ranking rules may give very divergent ranking results, and hence also substantially divergent rating-by-ranking results.

.. only:: html

    .. sidebar:: Fusion of two rating results

	.. figure:: fusionResult.png
	   :name: fusionResult
	   :width: 150 px
	   :align: center

	   Fused Copeland and NetFlows ratings

    It is, hence, interesting, to verify if the :ref:`epistemic fusion <Epistemic-Fusion-label>` of the *rating-by-ranking* results, one may obtain when applying two different ranking rules, like the *Copeland* and the :ref:`NetFlows ranking rule <NetFlows-Ranking-label>`, does actually confirm our rating-by-ranking result shown in :numref:`ratingResult` above. For this purpose we make usage of the :py:class:`~transitiveDigraphs.RankingsFusionDigraph` constructor (see :numref:`rankingsFusion` Line 9).

    .. code-block:: pycon
       :name: rankingsFusion
       :linenos:
       :caption: Epistemic fusion of Copeland and Netflows rating-by-ranking results 

       >>> lqr = LearnedQuantilesRatingDigraph(\
       ...                pq,t,rankingRule='Copeland')

       >>> lqr1 = LearnedQuantilesRatingDigraph(\
       ...                pq,t,rankingRule='NetFlows')

       >>> from transitiveDigraphs import\
       ...                RankingsFusionDigraph

       >>> rankings = [lqr.actionsRanking, \
       ...                lqr1.actionsRanking]

       >>> rf = RankingsFusionDigraph(lqr,rankings)
       >>> rf.exportGraphViz(fileName='fusionResult',
       ...                      WithRatingDecoration=True,
       ...                      graphSize='30,30')
        *---- exporting a dot file for GraphViz tools ---------*
         Exporting to fusionResult.dot
         dot -Grankdir=TB -Tpng fusionResult.dot -o fusionResult.png
	
    In :numref:`fusionResult` we notice that many Universities appear now rated into several adjacent 9-tiles. The previously best-rated Universities: *TU München*, *Freiburg*, *München*, *Leipzig*, as well as  *Heidelberg*, for instance, appear now sorted into the *seventh* **and** *eigth* 9-tile (:math:`[o.67 - 0.89]`), whereas *Konstanz* is now, even **more imprecisely**, rated into the *sixth*, the *seventh* and the *eight* 9-tile. 

How *confident*, hence, is our precise *Copeland* *rating-by-ranking* result? To investigate this question, let us now inspect the **outranking digraph** on which we actually apply the *Copeland* ranking rule.
   
Inspecting the bipolar-valued outranking digraph
````````````````````````````````````````````````

We say that University *x* **outranks** (resp. **is outranked by**) University *y* in enrolment quality when there exists a **majority** (resp. only a **minority**) of valuated subjects showing an **at least as good as** average enrolment quality score.

To compute these outranking situations, we use the :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` constructor.

.. code-block:: pycon
   :name: outrankings
   :linenos:
   :caption: Inspecting the bipolar-valued outranking digraph

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> dg = BipolarOutrankingDigraph(t) 
   >>> dg
    *------- Object instance description ------*
     Instance class       : BipolarOutrankingDigraph
     Instance name        : rel_studentenSpiegel04
     # Actions            : 41 (Universities)
     # Criteria           : 15 (subjects)
     Size                 : 828 (outranking situations)
     Determinateness (%)  : 63.67
     Valuation domain     : [-1.00;1.00]
   >>> dg.computeTransitivityDegree(Comments=True)
    Transitivity degree of digraph <rel_studentenSpiegel04>:
     #triples x>y>z: 57837, #closed: 30714, #open: 27123
     (#closed/#triples) =  0.531
   >>> dg.computeSymmetryDegree(Comments=True)
    Symmetry degree of digraph <rel_studentenSpiegel04>:
     #arcs x>y: 793, #symmetric: 35, #asymmetric: 758
     #symmetric/#arcs =  0.044

The bipolar-valued outranking digraph *dg* (see :numref:`stSpPerfTab` Line 2), obtained with the given performance tableau *t*, shows 828 positively validated pairwise outranking situations (Line 9). Unfortunately, the transitivity of digraph *dg* is far from being satisfied: nearly half of the transitive closure is missing (Line 15). Despite the rather large *preference discrimination* threshold (0.5) we have assumed (see :numref:`spiegelCriteria`), there does not occur many indifference situations (Line 19).

We may furthermore check if there exists any *cyclic* outranking situations.
    
.. code-block:: pycon
   :name: chordlessCircuits
   :linenos:
   :caption: Enumerating chordless outranking circuits

   >>> dg.computeChordlessCircuits()
   >>> dg.showChordlessCircuits()
    *---- Chordless circuits ----*
     93 circuits.
      1:  ['aach', 'bie', 'darm', 'brau'] , credibility : 0.067
      2:  ['aach', 'bertu', 'brau'] , credibility : 0.200
      3:  ['aach', 'bertu', 'brem'] , credibility : 0.067
      4:  ['aach', 'bertu', 'ham'] , credibility : 0.200
      5:  ['aug', 'tri', 'marb'] , credibility : 0.067
      6:  ['aug', 'jena', 'marb'] , credibility : 0.067
      7:  ['aug', 'jena', 'koel'] , credibility : 0.067
     ...
     ...
     29:  ['berh', 'kons', 'mu'] , credibility : 0.133
     ...
     ...
     88:  ['main', 'mnh', 'marb'] , credibility : 0.067
     89:  ['marb', 'saar', 'wrzb'] , credibility : 0.067
     90:  ['marb', 'saar', 'reg'] , credibility : 0.067
     91:  ['marb', 'saar', 'mnst'] , credibility : 0.133
     92:  ['marb', 'saar', 'tri'] , credibility : 0.067
     93:  ['mnh', 'mu', 'stu'] , credibility : 0.133

Here we observe indeed 93 such outranking circuits, like: *Berlin Humboldt* > *Konstanz* > *München* > *Berlin Humboldt* supported by a (0.133 + 1.0)/2 = 56.7% majority of subjects [31]_ (see :numref:`chordlessCircuits` circuit 29 above). In the *Copeland* ranking result shown in :numref:`ninetiledHeatmap`, these Universities appear positioned respectively at ranks 10, 4 and 6. In the *NetFlows* ranking result they would appear respectively at ranks 10, 6 and 5, thus inverting the positions of *Konstanz* and *München*. The occurrence in digraph *dg* of so many outranking circuits makes thus *doubtful* any *forced* linear ranking, independently of the specific ranking rule we might have applied.

To effectively check the quality of our *Copeland* *rating-by-ranking* result, we shall now compute a direct **sorting into 9-tiles** of the enrolment quality scores, without using any outranking digraph based ranking rule.

Rating by quantiles sorting
```````````````````````````

In our case here, the Universities represent the decision actions: *where to study*. We say now that University *x* is sorted into the lower-closed 9-tile *q* when the performance record of *x* **positively outranks the lower limit** record of 9-tile *q* and *x* **does not positively outrank the upper limit** record of 9-tile *q*. 

.. code-block:: pycon
   :name: nineTilesSorting
   :linenos:
   :caption: Lower-closed 9-tiles sorting of the 41 Universities 

   >>> lqr.showActionsSortingResult()
    Quantiles sorting result per decision action
    [0.33 - 0.44[: aach with credibility: 0.13 = min(0.13,0.27)
    [0.56 - 0.89[: aug with credibility: 0.13 = min(0.13,0.27)
    [0.44 - 0.67[: berf with credibility: 0.13 = min(0.13,0.20)
    [0.78 - 0.89[: berh with credibility: 0.13 = min(0.13,0.33)
    [0.22 - 0.44[: bertu with credibility: 0.20 = min(0.33,0.20)
    [0.11 - 0.22[: bie with credibility: 0.20 = min(0.33,0.20)
    [0.22 - 0.33[: boc with credibility: 0.07 = min(0.07,0.07)
    [0.44 - 0.56[: bon with credibility: 0.13 = min(0.20,0.13)
    [0.33 - 0.44[: brau with credibility: 0.07 = min(0.07,0.27)
    [0.33 - 0.44[: brem with credibility: 0.07 = min(0.07,0.07)
    [0.44 - 0.56[: chem with credibility: 0.07 = min(0.13,0.07)
    [0.22 - 0.56[: darm with credibility: 0.13 = min(0.13,0.13)
    [0.56 - 0.67[: dres with credibility: 0.27 = min(0.27,0.47)
    [0.22 - 0.33[: dsd with credibility: 0.07 = min(0.07,0.07)
    [0.00 - 0.11[: duis with credibility: 0.33 = min(0.73,0.33)
    [0.44 - 0.56[: erl with credibility: 0.13 = min(0.27,0.13)
    [0.22 - 0.44[: fran with credibility: 0.13 = min(0.13,0.33)
    [0.78 - <[: frei with credibility: 0.53 = min(0.53,1.00)
    [0.22 - 0.33[: gie with credibility: 0.13 = min(0.13,0.20)
    [0.33 - 0.44[: goet with credibility: 0.07 = min(0.47,0.07)
    [0.22 - 0.33[: ham with credibility: 0.07 = min(0.33,0.07)
    [0.11 - 0.22[: han with credibility: 0.20 = min(0.33,0.20)
    [0.78 - 0.89[: hei with credibility: 0.13 = min(0.13,0.27)
    [0.56 - 0.67[: jena with credibility: 0.07 = min(0.13,0.07)
    [0.33 - 0.44[: kiel with credibility: 0.20 = min(0.20,0.47)
    [0.44 - 0.56[: koel with credibility: 0.07 = min(0.27,0.07)
    [0.78 - <[: kons with credibility: 0.20 = min(0.20,1.00)
    [0.56 - 0.89[: ksl with credibility: 0.13 = min(0.13,0.40)
    [0.78 - 0.89[: leip with credibility: 0.07 = min(0.20,0.07)
    [0.44 - 0.56[: main with credibility: 0.07 = min(0.07,0.13)
    [0.56 - 0.67[: marb with credibility: 0.07 = min(0.07,0.07)
    [0.56 - 0.89[: mnh with credibility: 0.20 = min(0.20,0.27)
    [0.56 - 0.67[: mnst with credibility: 0.07 = min(0.20,0.07)
    [0.78 - 0.89[: mu with credibility: 0.13 = min(0.13,0.47)
    [0.56 - 0.67[: reg with credibility: 0.20 = min(0.20,0.27)
    [0.56 - 0.78[: saar with credibility: 0.13 = min(0.13,0.20)
    [0.78 - 0.89[: stu with credibility: 0.07 = min(0.13,0.07)
    [0.44 - 0.56[: tri with credibility: 0.07 = min(0.13,0.07)
    [0.67 - 0.78[: tueb with credibility: 0.13 = min(0.13,0.20)
    [0.89 - <[: tum with credibility: 0.13 = min(0.13,1.00)
    [0.56 - 0.67[: wrzb with credibility: 0.07 = min(0.20,0.07)

In the 9-tiles sorting result, shown in :numref:`nineTilesSorting`, we notice for instance in Lines 3-4 that the *RWTH Aachen* is precisely rated into the 4th 9-tile (:math:`[0.33 - 0.44[`), whereas the University *Augsburg* is less precisely rated conjointly into the *6th*, the *7th* and the *8th* 9-tile (:math:`[0.56 - 0.89[`). In Line 42, *TU München* appears best rated into the unique highest 9-tile (:math:`[0.89 - <[`). All three rating results are supported by a (0.07 + 1.0)/2 = 53.5% majority of valuated subjects [31]_. With the support of a 76.5% majority of valuated subjects (Line 20), the apparent most confident rating result is the one of University *Freiburg* (see also :numref:`qualityScores` and :numref:`ninetiledHeatmap`). 

We shall now lexicographically sort these individual rating results per University, by *average* rated 9-tile limits and *highest-rated* upper 9-tile limit, into ordered, but not necessarily disjoint, enrolment quality quantiles.

>>> lqr.showHTMLQuantilesSorting(strategy='average')

.. figure:: nineTilingOrdering.png
   :name: nineTilingOrdering
   :width: 400 px
   :align: center

   The ranked 9-tiles rating-by-sorting result

In :numref:`nineTilingOrdering` we may notice that the Universities: *Augsburg*, *Kaiserslautern*, *Mannheim* and *Tübingen* for instance, show in fact the same average rated 9-tiles score of 0.725; yet, the rated upper 9-tile limit of *Tuebingen* is only 0.78, whereas the one of the other Universities reaches 0.89. Hence, *Tuebingen* is ranked below *Augsburg*, *Kaiserslautern* and *Mannheim* . 

With a special *graphviz* drawing of the :py:class:`~sortingDigraphs.LearnedQuantilesRatingDigraph` instance *lqr*, we may, without requiring any specific ordering strategy, as well illustrate our 9-tiles *rating-by-sorting* result.

   >>> lqr.exportRatingBySortingGraphViz(\
   ...           'nineTilingDrawing',graphSize='12,12')
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to nineTilingDrawing.dot
     dot -Grankdir=TB -Tpng nineTilingDrawing.dot -o nineTilingDrawing.png

.. figure:: nineTilingDrawing.png
   :name: nineTilingDrawing
   :width: 650 px
   :align: center

   Graphviz drawing of the 9-tiles sorting digraph

In :numref:`nineTilingDrawing` we actually see the *skeleton* (transitive closure removed) of a **partial order**, where an oriented arc is drawn between Universities *x* and *y* when their 9-tiles sorting results are **disjoint** and the one of *x* is **higher rated** than the one of *y*. The rating for *TU München* (see :numref:`nineTilesSorting` Lines 45), for instance, is disjoint and higher rated than the one of the Universities *Freiburg* and *Konstanz* (Lines 23, 32). And, both the ratings of *Feiburg* and *Konstanz* are, however, not disjoint from the one, for instance, of the Universty of *Stuttgart* (Line 42). 

The partial ranking, shown in :numref:`nineTilingDrawing`, is in fact **independent** of any ordering strategy: - *average*, - *optimistic* or - *pessimistic*, of overlapping 9-tiles sorting results, and confirms that the same Universities as with the previous *rating-by-ranking* approach, namely *TU München*, *Freiburg*, *Konstanz*, *Stuttgart*, *Berlin Humboldt*, *Heidelberg* and *Leipzig* appear top-rated. Similarly, the Universities of *Duisburg*, *Bielefeld*, *Hanover*, *Bochum*, *Giessen*, *Düsseldorf* and *Hamburg* give the lowest-rated group. The midfield here is again consisting of more or less the same Universities as the one observed in the previous *rating-by-ranking* approach (see :numref:`ratingResult`).

To conclude
```````````

In the end, both the *Copeland* *rating-by-ranking*, as well as the *rating-by-sorting* approach give luckily, in our case study here, very similar results. The first approach, with its *forced* linear ranking, determines on the one hand, *precise* enrolment quality equivalence classes; a result, depending potentially a lot on the actually applied ranking rule. The *rating-by-sorting* approach, on the other hand, only determines for each University a less precise but *prudent* rating of its individual enrolment quality, furthermore supported by a known majority of performance criteria significance; a somehow *fairer* and *robuster* result, but, much less evident for easily comparing the apparent enrolment quality among Universities. Contradictorily, or sparsely valuated Universities, for instance, will appear trivially rated into a large midfield of adjacent 9-tiles.

Let us conclude by saying that we prefer this latter *rating-by-sorting* approach; perhaps impreciser, due the case given, to missing and contradictory performance data; yet, well grounded in a powerful bipolar-valued logical and espistemic framework (see the :ref:`advanced topics of the Digraph3 documentation <Advanced-Topics-label>`).

Back to :ref:`Content Table <Tutorial-label>`   

--------------

.. _RoommatesMatching-Tutorial-label:


Classmates matching: An *intragroup pairing* case study
-------------------------------------------------------


.. contents:: 
	:depth: 2
	:local:

A classmates matching problem
`````````````````````````````
A class of ten university students has to be matched into partner pairs for a class activity. The students submitted the following approval-disapproval pairing preferences.

   ============  ============  ===============
    Student               Pairing           
   ------------  -----------------------------
    Ids           Approvals     Disapprovals  
   ============  ============  ===============
    A (Alice)     C, F, I       B, G         
    B (Bob)       D, E, G       H, I, J      
    C (Carol))    A, F          B, G, I, J   
    D (Dan)       H             A, B, C      
    E (Edward)    B, D, F, H    A, C, G, I, J 
    F (Felix)     C, H, I       B, J         
    G (Gaby)      E, H          A, C, D      
    H (Henry)     D, F          B, E         
    I (Isabel)    A, C, G, J    B, D, E,F, H 
    J (Jane)      D, G          B, C, E      
   ============  ============  =============== 

The given pairing preferences are gathered in a :py:class:`~votingProfiles.BipolarApprovalVotingProfile` object stored under the name *classmates.py* in the *examples* directory of the *Digraph3* resources.

.. code-block:: pycon
   :name: classmates1
   :linenos:
   :caption: Example of intragroup pairing preferences
   :emphasize-lines: 7,13,10,16,25,18,28,32

   >>> from votingProfiles import BipolarApprovalVotingProfile
   >>> bavp = BipolarApprovalVotingProfile('classmates')
   >>> bavp.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    A :
    Approvals   : ['C', 'F', 'I']
    Disapprovals: ['B', 'G']
    B :
    Approvals   : ['D', 'E', 'G']
    Disapprovals: ['H', 'I', 'J']
    C :
    Approvals   : ['A', 'F']
    Disapprovals: ['B', 'G', 'I', 'J']
    D :
    Approvals   : ['H']
    Disapprovals: ['A', 'B', 'C']
    E :
    Approvals   : ['B', 'D', 'F', 'H']
    Disapprovals: ['A', 'C', 'G', 'I', 'J']
    F :
    Approvals   : ['C', 'H', 'I']
    Disapprovals: ['B', 'J']
    G :
    Approvals   : ['E', 'H']
    Disapprovals: ['A', 'C', 'D']
    H :
    Approvals   : ['D', 'F']
    Disapprovals: ['B', 'E']
    I :
    Approvals   : ['A', 'C', 'G', 'J']
    Disapprovals: ['B', 'D', 'E', 'F', 'H']
    J :
    Approvals   : ['D', 'G']
    Disapprovals: ['B', 'C', 'E']

In :numref:`classmates1` we may notice that pairing *Alice* with *Carol* and *Bob* with *Edward* is evident as they both approve their reciprocal matches. *Gaby* however wants to be paired with *Edward* or *Henry*. Yet, both do not approve her as potential partner. Notice also that *Edward* wishes to be paired only with male partners and *Isabel* only with female ones. What is now a pairing solution which takes the fairest account of these individual approval and disapproval pairing preferences.  

Computing a fair pairing solution
`````````````````````````````````
.. epigraph::
     "**Fairness**: *impartial and just treatment or behaviour without favouritism or discrimination*" -- Oxford Languages

The :py:mod:`pairings` module provides the :py:class:`~pairings.FairestIntraGroupPairing` constructor for computing by brute force over all 9!! = 945 potential matchings the best ordinally correlated pairing solution with respect to the previously given *bavp* pairing approvals and disapprovals (see :ref:`tutorial on computing fair intragroup pairings <Fair-IntraGroup-Pairings-label>`).

.. code-block:: pycon
   :name: classmates2
   :linenos:
   :caption: Solving the intragroup pairing problem
   :emphasize-lines: 15,23-27,30-39,41

   >>> from pairings import FairestIntraGroupPairing
   >>> fp = FairestIntraGroupPairing(bavp,orderLimit=10)
   >>> fp
    *------- IntraGroupPairing instance description ------*
     Instance class    : FairestIntraGroupPairing
     Instance name     : IntraGroupPairing
     Group size        : 10
     Nbr of matchings  : 945
     Attributes        : ['name', 'persons', 'order', 'vpA',
                          'nbrOfMatchings', 'pairings', 'matching',
			  'avgCorr', 'stdCorr', 'groupScores',
			  'runTimes', 'vertices', 'valuationDomain',
			  'edges', 'gamma']
     ----  Constructor run times (in sec.) ----
      Total time           : 4.04574
      Data input           : 0.00001
      Maximal matchings    : 0.10362
      Pairing correlations : 3.94153
      Sorting Fitness      : 0.00052
      Storing results      : 0.00006
   >>> fp.showMatchingFairness()
    Matched pairs
     {'A', 'I'}
     {'B', 'E'}
     {'C', 'F'}
     {'G', 'J'}
     {'H', 'D'}
    ----
    Individual correlations:
     'A': +1.000
     'B': +1.000
     'C': +1.000
     'D': +1.000
     'E': +1.000
     'F': +1.000
     'G': +0.200
     'H': +1.000
     'I': +1.000
     'J': +1.000
    -----
     Average correlation : +0.920
     Standard deviation  :  0.253

Looking in :numref:`classmates2` at the fairest pairing solution, we are lucky here as the pairing result is highly correlated with the pairing preferences of the ten classmates (+0.920, see Line 41). All students, except *Gaby*, are in fact paired with an approved partner and no student is paired with a disapproved partner. We may illustrate in :numref:`fairestIntraGroupPairing2` the resulting fairest intragroup pairing solution with a graphviz drawing.

   >>> fp.exportGraphViz('fairestIntraGroupPairing2')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to fairestIntraGroupPairing2.dot
    fdp -Tpng fairestIntraGroupPairing2.dot -o fairestIntraGroupPairing2.png

.. Figure:: fairestIntraGroupPairing2.png
    :alt: Fairest Pairing Drawing
    :name: fairestIntraGroupPairing2
    :width: 250 px
    :align: center

    Fairest intragroup pairing solution

Notice that with such a tiny group, the brute force solving approach --testing all 945 potential matchings-- takes only about four seconds (see Line 15 in :numref:`classmates2`). We may nevertheless try to reduce this solving runtime figure by using a smart fairness enhancing solver.

Using a fairness enhancing solver
`````````````````````````````````

The :py:class:`~pairings.FairnessEnhancedIntraGroupMatching` constructor, provided by the :py:mod:`pairings` module, may indeed reduce significantly the brute force solving run time, an essential feature when having to match larger groups of persons or items into pairs.

.. code-block:: pycon
   :name: classmates3
   :linenos:
   :caption: Fairness enhanced solving of the matching problem
   :emphasize-lines: 5,11,17-21,23

   >>> from pairings import FairnessEnhancedIntraGroupMatching
   >>> fep = FairnessEnhancedIntraGroupMatching(bavp,Comments=True)
    ===>>> Enhancing left initial matching
     Initial left matching
     [['A', 'B'], ['C', 'D'], ['E', 'F'], ['G', 'H'], ['I', 'J']]
     Fairness enhanced left matching
     [['A', 'C'], ['B', 'G'], ['E', 'D'], ['F', 'H'], ['I', 'J']]
      correlation: 0.790
    ===>>> Enhancing right initial matching
     Initial right matching
     [['J', 'A'], ['I', 'B'], ['H', 'C'], ['G', 'D'], ['F', 'E']]
     Fairness enhanced right matching
     [['A', 'I'], ['C', 'F'], ['E', 'B'], ['G', 'J'], ['D', 'H']]
     correlation: 0.920
    ===>>> Best fairness enhanced matching
     Matched pairs
      {'A', 'I'}
      {'C', 'F'}
      {'D', 'H'}
      {'E', 'B'}
      {'G', 'J'}
     Average correlation: +0.920
     Total run time: 0.188 sec.

In :numref:`classmates3` above we may notice that the fairness enhancing procedure  starts by default from two initial matchings, a right one and a left one (see Lines 5 and 11). Starting from each initial matching, the solver tries to swap either the two exterior persons *p1* <-> *p4* and/or the interior persons *p2* <-> *p3* of two potential student pairs [[*p1,p2*], [*p3,p4*]] in order to enhance the fairness of the so far obtained pairing solution. Starting from the right initial matching, we recover here the same optimal fairest pairing result as before in a solving run time of less than one fifth of a second (see Line 23).

Guiding the choice of the initial matching
``````````````````````````````````````````

Instead of starting now from the default initial right and left matchings, we may also start in :numref:`classmates4` below the fairness enhancing search from a best *Copeland* matching, i.e. an initial matching where each student is paired with a partner who shows the highest possible matching fitness score with respect to the given individual student's pairing preferences. 

.. code-block:: pycon
   :name: classmates4
   :linenos:
   :caption: Matching fitness scores
   :emphasize-lines: 6-14,18,19

   >>> from pairings import BestCopelandIntraGroupMatching
   >>> bcm = BestCopelandIntraGroupMatching(bavp)
   >>> bcm.showMatchingFitnessScores()
         | 'B' 'C' 'D' 'E' 'F' 'G' 'H' 'I' 'J'	 
    -----|------------------------------------
     'A' | -16 +30 -16 -12 +12 -30  -2 +26  +0	 
     'B' |     -12  +0 +26 -16 +16 -30 -24 -28	 
     'C' |  	   -10	-6 +30 -26  +4	+0 -26	 
     'D' |  	       +16  +2 -10 +34  -6 +20	 
     'E' |  	 	   +10	+6  -4 -20 -24	 
     'F' |  	 	 	+0 +30	+4 -14	 
     'G' |  	 	 	   +16 +14 +18	 
     'H' |  	 	 	       -10  +2	 
     'I' |  	 	 	 	   +14
     Valuation domain: [-34, 34]
   >>> bcm.showMatchingWithFitnessScores()
    Matched pairs
    {'D', 'H'}(34), {'A', 'C'}(30), {'B', 'E'}(26),{'G', 'J'}(18),
    {'F', 'I'}(4)

The pairwise matching fitness scores shown above in Lines 6-14 result from the sum of the *Copeland* ranking scores of the respective potential partners of both the paired persons. The fitness figures confirm for instance that the best matching fitness score of 34 is shown for pairing *Dan* and *Henry* (Line 9) followed by the best matching fitness score of 30 for pairing *Alice* is *Carol* (Line 6). A best matching fitness score of +26 than appears for pairing *Bob with *Edward* (Line 7). *Gaby* and *Jane* show a best matching fitness score of +18 (Line 12). Finally we are only left with *Felix* and *Isabel*. *Felix* approves *Isabel* but *Isabel* does only approve female partners; their reciprocal matching fitness score is eventually only +4 (Lines 11). In Lines 18-19 above is shown the resulting best fitting *Copeland* matching [66]_.

Starting from this initial matching, we may now reach indeed the fairest possible pairing solution within one fairness enhancing step by exchanging *Alice* with *Felix*. 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3,6,23

   >>> fec = FairnessEnhancedIntraGroupMatching(bavp,
   ...          initialMatching=bcm.matching)
   >>> fec.showMatchingFairness()
    Matched pairs
     {'B', 'E'}
     {'C', 'F'}
     {'D', 'H'}
     {'I', 'A'}
     {'J', 'G'}
    ----
    Individual correlations:
     'A': +1.000
     'B': +1.000
     'C': +1.000
     'D': +1.000
     'E': +1.000
     'F': +1.000
     'G': +0.200
     'H': +1.000
     'I': +1.000
     'J': +1.000
    -----
     Average correlation : +0.920
     Standard deviation  :  0.253
     Total run time      :  0.075 sec.

Total solver run time is now reduced to less than a 13th of a second (0.075, see Line 23 above). The initial brute force solving run time of about 4.0 seconds is thus eventually divided by more than :math:`4.0/0.075 \approx 53` (see :numref:`classmates2` Line 16). With a polynomial run time for computing a best *Copeland* initial matching, intragroup pairing problems of larger group sizes become so effectively solvable.

.. seealso:: :ref:`The tutorial on computing fair intragroup pairings <Fair-IntraGroup-Pairings-label>`.

Back to :ref:`Content Table <Tutorial-label>`   

--------------

.. _InternshipsMatching-Tutorial-label:


Fairest internship matching: An *intergroup pairing* case study
---------------------------------------------------------------


.. contents:: 
	:depth: 2
	:local:

A graduate internship matching problem
``````````````````````````````````````
A class of ten graduate students in their final medical science study year has to be matched with a set of ten internships offered by different organizations. The students submitted their individual preferences concerning the offered internships in the format of the following linear votings.

   =========  ====================================================
    Student    Matching          
   ---------  ----------------------------------------------------
    Ids        Preferences   
   =========  ====================================================
    's01'      [i07, i09, i10, i08, i06, i04, i01, i05, i02, i03]
    's02'      [i05, i09, i03, i07, i06, i10, i01, i08, i02, i04]
    's03'      [i08, i09, i07, i10, i06, i01, i03, i02, i04, i05]
    's04'      [i08, i03, i09, i02, i05, i01, i06, i10, i04, i07]
    's05'      [i03, i01, i05, i10, i07, i08, i02, i06, i04, i09]
    's06'      [i04, i10, i05, i01, i03, i06, i08, i02, i09, i07]
    's07'      [i01, i02, i06, i08, i05, i10, i03, i04, i07, i09]
    's08'      [i07, i09, i03, i05, i04, i06, i02, i08, i01, i10]
    's09'      [i03, i02, i08, i07, i05, i04, i01, i10, i09, i06]
    's10'      [i02, i10, i05, i07, i03, i09, i04, i01, i08, i06]
   =========  ====================================================
   
Students *s01* and *s08*, for instance, both mostly prefer internship *i07*, whereas students *s03* and *s04* both mostly prefer internship *i08*.

The organizations offering the internship opportunities submitted likewise their reciprocal preferences in the format of the following linear votings.

   ============  ====================================================
    Internship    Matching          
   ------------  ----------------------------------------------------
    Ids           Preferences   
   ============  ====================================================
    'i01'         [s06, s10, s04, s05, s07, s08, s03, s09, s02, s01]
    'i02'         [s09, s02, s05, s08, s07, s06, s04, s03, s01, s10]
    'i03'         [s06, s10, s02, s04, s03, s08, s07, s01, s05, s09]
    'i04'         [s04, s08, s01, s10, s06, s02, s05, s03, s09, s07]
    'i05'         [s01, s10, s04, s02, s08, s07, s05, s09, s03, s06]
    'i06'         [s01, s05, s07, s08, s02, s04, s03, s10, s06, s09]
    'i07'         [s01, s02, s06, s07, s05, s10, s03, s08, s04, s09]
    'i08'         [s05, s01, s07, s03, s02, s09, s04, s10, s06, s08]
    'i09'         [s06, s01, s02, s04, s09, s07, s03, s08, s05, s10]
    'i10'         [s02, s07, s04, s03, s01, s05, s10, s06, s09, s08]
   ============  ====================================================

The organizations offering for instance internships *i05*, *i06* and *i07* mostly prefer the same student *s01*, whereas the organizations offering internships *i01*, *i03* and *i09* mostly prefer student *s06*. These matching preferences are stored in the format of two reciprocal :py:class:`~votingProfiles.LinearVotingProfile` objects under the names *lvpStudents.py* and *lvpInternships.py* in the *examples* directory of the Digraph3 resources.

How to compute now a matching of students and internships that takes fair account of these reciprocal matching preferences? A fair pairing solution should show a high average overall correlation index with the given reciprocal linear voting profiles and an as small as possible difference between the average correlations of the students and of the internships matching preferences  

Computing a fair matching
`````````````````````````

Traditionnally, such intergroup pairing problems are solved by using variants of the *deferred acceptance* algorithm like the *Gale-Shapley* or the *Roth-Peranson* algorithms [67]_. The :py:mod:`pairings` module provides for this purpose the :py:class:`~pairings.FairestGaleShapleyMatching` constructor computing both *Gale-Shapley* matchings – the students propose as well as the internships propose – and rendering the fairest solution of both (see tutorial on :ref:`computing fair intergroup pairings <Fair-InterGroup-Pairings-label>`).

.. code-block:: pycon
   :name: internships1
   :linenos:
   :caption: Fairest Gale-Shapley Matching
   :emphasize-lines: 5,7,8

   >>> from votingProfiles import LinearVotingProfile
   >>> lvpS = LinearVotingProfile('lvpStudents')
   >>> lvpI = LinearVotingProfile('lvpInternships')
   >>> from pairings import FairestGaleShapleyMatching
   >>> gsm = FairestGaleShapleyMatching(lvpS,lvpI)
   >>> gsm.showPairing()
    ['s01', 'i07'],['s02', 'i09'],['s03', 'i10'],['s04', 'i03'],['s05', 'i08'],
    ['s06', 'i01'],['s07', 'i06'],['s08', 'i04'],['s09', 'i02'],['s10', 'i05']

In :numref:`internships1` above we may notice that student *s01* is matched with his/her first choice, whereas student *s05* is matched only with his/her fifth choice. We may inspect in :numref:`internships2` below the correlation quality of this fairest *Gale-Shapley* matching with respect to the individal students and internships matching preferences.

.. code-block:: pycon
   :name: internships2
   :linenos:
   :caption: Correlations with individual students and internships matching preferences
   :emphasize-lines: 1,3,4,7,11,13,15,18,20

   >>> gsm.showMatchingFairness()
    Students correlations:
     's01': +1.000, 's02': +0.778, 's03': +0.333
     's04': +0.778, 's05': -0.111, 's06': +0.333
     's07': +0.556, 's08': +0.111, 's09': +0.778
     's10': +0.556
    Students average correlation (a) : 0.511
    Students standard deviation      : 0.344
    -----
    Internshipy correlations:
     'i01': +1.000, 'i02': +1.000, 'i03': +0.333
     'i04': +0.778, 'i05': +0.778, 'i06': +0.556
     'i07': +1.000, 'i08': +1.000, 'i09': +0.556
     'i10': +0.333
    Internships average correlation (b) : 0.733
    Internshipy standard deviation      : 0.273
    -----
    Average correlation    : 0.622
    Standard Deviation     : 0.323
    Unfairness |(a) - (b)| : 0.222

In :numref:`internships2` Line 3 above we see confirmed that student *s01* gets indeed his/her first choice. Notice also in Line 4 that student *s05* is the only one who shows a slightly negative correlation (-0.111). On average the students all together obtain a quite high correlation index of +0.511 (see Line 7).

The internships are however better served, as *i01*, *i02*, *07* and *i08* get their first choices and no internship shows a negative correlation with our fairness enhanced  matching (see Lines 11-14). The average correlation is hence higher (+0.733 see Line 15). The average correlation index considering all students and internships together is also quite high (+0.622), but the difference between the students and the internships average correlations leads to an unfairness index of +0.733 - 0.511 = 0.222. The *Gale-Shapley* pairing solution clearly better serves the internships than the students.

Mind that all *deferred acceptance* algorithms, by returning allways the best stable matching for the proposing side and the worst stable matching for the other side, implement indeed essentially unfair intergroup pairing solvers and are hence not recommended for computing **fair** pairing solutions. Yet, finding an optimal fairest pairing solution in our case here would mean to test the fairness of each one of the *10! = 3628800* potential matching solutions. This brute force approach is not tractable.

Using a fairness enhancing heuristic
````````````````````````````````````

It is recommended to use the :py:class:`pairings.FairnessEnhancedInterGroupMatching` constructor which implements, starting from any initial potential matching, a fairness enhancing heuristic by testing swappings of right hand sides of pairs. If no initial matching is given, the fairness enhancing procedure starts from two initial matchings, a left one that matches *sn* with *in* for *n = 1* to *n = 10*, and a right one matching *sn* with *im* where *n = 1* to *n = 10* and *m = 11 - n*. The fairest pairing solution will eventually be returned (see tutorial on :ref:`computing fair intergroup pairings <Fair-InterGroup-Pairings-label>`).

.. code-block:: pycon
   :name: internships3
   :linenos:
   :caption: Fairness enhanced intergroup matching
   :emphasize-lines: 3,5,6

   >>> from pairings import FairnessEnhancedInterGroupMatching
   >>> fem = FairnessEnhancedInterGroupMatching(lvpS,lvpI,
   ...                                      initialMatching=None)
   >>> fem.showPairing()
    ['s01', 'i07'],['s02', 'i09'],['s03', 'i10'],['s04', 'i03'],['s05', 'i08'],
    ['s06', 'i01'],['s07', 'i06'],['s08', 'i04'],['s09', 'i02'],['s10', 'i05']

In :numref:`internships3` Lines 5-6 we notice that we recover unfortunately the same previous unfair *Gale-Shapley* matching.

In order to try to lower the unfairness of the pairing solution, it appears opportune helping the fairness enhancing heuristic by providing as initial matching a best *Bachet* matching. This matching is assembled via a ranked pairs algorithm based on *Bachet* matching fitness scores from the student as well as from  the internship perspective [68]_. The :py:mod:`pairings` module provides therefore the :py:class:`~pairings.BestBachetInterGroupMatching` class which constructs a complete bipartite graph where the characteristic values of the edges represent such matching fitness scores computed for each individual match (in :numref:`internships4` see Lines 4-15 below).

.. code-block:: pycon
   :name: internships4
   :linenos:
   :caption: Best Bachet initial matching
   :emphasize-lines: 2,4-5,13

   >>> from pairings import BestBachetInterGroupMatching
   >>> bbm = BestBachetInterGroupMatching(lvpS,lvpI)
   >>> bbm.showMatchingWithFitnessScores()
    ['s01', 'i07'] (352820)
    ['s07', 'i06'] (351992)
    ['s03', 'i08'] (346644)
    ['s09', 'i02'] (341116)
    ['s02', 'i09'] (339852)
    ['s08', 'i04'] (320224)
    ['s05', 'i10'] (311312)
    ['s06', 'i01'] (274628)
    ['s04', 'i03'] (265744)
    ['s10', 'i05'] (236004)

In Lines 18-21 above we notice that the pair ['s01', 'i07'] shows the highest matching fitness score of 352820, followed by the pair ['s09', 'i02'] with a fitness score of 351992. The pair ['s10', 'io5'] shows the least matching fitness score of 236004.  

This *bbm.matching* is submitted as initial matching to our fairness enhancing algorithm (see :numref:`internships5` Line 2 below). After four enhancing iterations, the resulting fairest pairing solution is shown in Lines 4-5.

.. code-block:: pycon
   :name: internships5
   :linenos:
   :caption: Best Copeland initial matching
   :emphasize-lines: 2,6,7,10-12,14,18-22,25,27
   
   >>> febbm = FairnessEnhancedInterGroupMatching(lvpS,lvpI,
   ...                        initialMatching=bbm.matching)
   >>> febbm.iterations
    4
   >>> febbm.showPairing()
    ['s01', 'i07'],['s02', 'i09'],['s03', 'i08'],['s04', 'i03'],['s05', 'i10'],
    ['s06', 'i01'],['s07', 'i06'],['s08', 'i04'],['s09', 'i02'],['s10', 'i05']
   >>> febbm.showMatchingFairness()
    Students correlations:
     's01': +1.000, 's02': +0.778, 's03': +1.000
     's04': +0.778, 's05': +0.333, 's06': +0.333
     's07': +0.556, 's08': +0.111, 's09': +0.778
     's10': +0.556
     Students average correlation (a) : 0.622
     Students standard deviation      : 0.297
    -----
    Internshipy correlations:
     'i01': +1.000, 'i02': +1.000, 'i03': +0.333
     'i04': +0.778, 'i05': +0.778, 'i06': +0.556
     'i07': +1.000, 'i08': +0.333, 'i09': +0.556
     'i10': -0.111
    Internships average correlation (b) : 0.622
    Internships standard deviation      : 0.364
    -----
    Average correlation    : 0.622
    Standard Deviation     : 0.323
    Unfairness |(a) - (b)| : 0.000

We get now the same average correlation index of +0.622 for all students and for all internships (see Lines 14 and 24). No unfairness anymore is observed with this pairing solution. Two students get their first choices and three students their second choices. No student gets a negative correlation (see Lines 10-13). Whereas three internships get their first choices and two their second choices. Internship *i10* gets however now a slightly negative correlation index as student *s05* is only its 6th choice (see Lines 18-22).

Contrary to *deferred acceptance* algorithms, our fairness enhancing heuristic does not require complete linear voting profiles for computing a fair pairing result. Partial linear voting profiles or bipolar approval-disapproval voting profiles may be taken more realistically into account.

Using bipolar approval-disapproval voting profiles
``````````````````````````````````````````````````

An interesting experiment consists now in dividing the given complete linear voting profiles *lvpStudents.py* and *lvpInternships.py* into three parts: the three best-ranked options are considered to be approved and the three last-ranked are considered to be disapproved.

The :py:class:`~votingProfiles.LinearVotingProfile` class provides a special :py:class:`~votingProfiles.LinearVotingProfile.save2BipolarApprovalVotingProfile` mathod for extracting from a given complete linear voting profile a corresponding bipolar approval profile with two parameters for controlling the number of approved as well as the number of disapproved candidates. With the :py:class:`votingProfiles.BipolarApprovalVotingProfile` class we can reload these stored bipolar approval voting profiles (see :numref:`internships6` Line 2-4).

.. code-block:: pycon
   :name: internships6
   :linenos:
   :caption: Bipolar approval matching profiles 
   :emphasize-lines: 2-4,8,18-19,30

   >>> lvpS.save2BipolarApprovalVotingProfile(fileName='bapStudents',
   ...                           approvalIndex=2,disapprovalIndex=7)
   >>> from votingProfiles import BipolarApprovalVotingProfile
   >>> bapS = BipolarApprovalVotingProfile('bapStudents')
   >>> bapS.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    's01': Approvals: ['i07','i09','i10'], Disapprovals: ['i05','i02','i03']
    's02': Approvals: ['i05','i09','i03'], Disapprovals: ['i08','i02','i04']
    's03': Approvals: ['i08','i09','i07'], Disapprovals: ['i02','i04','i05']
    's04': Approvals: ['i08','i03','i09'], Disapprovals: ['i10','i04','i07']
    's05': Approvals: ['i03','i01','i05'], Disapprovals: ['i06','i04','i09']
    's06': Approvals: ['i04','i10','i05'], Disapprovals: ['i02','i09','i07']
    's07': Approvals: ['i01','i02','i06'], Disapprovals: ['i04','i07','i09']
    's08': Approvals: ['i07','i09','i03'], Disapprovals: ['i08','i01','i10']
    's09': Approvals: ['i03','i02','i08'], Disapprovals: ['i10','i09','i06']
    's10': Approvals: ['i02','i10','i05'], Disapprovals: ['i01','i08','i06']   
   >>> lvpI.save2BipolarApprovalVotingProfile(fileName='bapInternships',
   ...                           approvalIndex=2,disapprovalIndex=7)
   >>> bapI = BipolarApprovalVotingProfile('bapInternships')
   >>> bapI.showBipolarApprovals()
    Bipolar approval ballots
    ------------------------
    'i01': Approvals: ['s06','s10','s04'], Disapprovals: ['s09','s02','s01']
    'i02': Approvals: ['s09','s02','s05'], Disapprovals: ['s03','s01','s10']
    'i03': Approvals: ['s06','s10','s02'], Disapprovals: ['s01','s05','s09']
    'i04': Approvals: ['s04','s08','s01'], Disapprovals: ['s03','s09','s07']
    'i05': Approvals: ['s01','s10','s04'], Disapprovals: ['s09','s03','s06']
    'i06': Approvals: ['s01','s05','s07'], Disapprovals: ['s10','s06','s09']
    'i07': Approvals: ['s01','s02','s06'], Disapprovals: ['s08','s04','s09']
    'i08': Approvals: ['s05','s01','s07'], Disapprovals: ['s10','s06','s08']
    'i09': Approvals: ['s06','s01','s02'], Disapprovals: ['s08','s05','s10']
    'i10': Approvals: ['s02','s07','s04'], Disapprovals: ['s06','s09','s08']

In Line 8 above, we may notice for instance that student *s01* approves the internships *i07*, *i09* and *i10* and disapproves internships *i05*, *i02* and *i03*. Reciprocally, students *s01*, *s02* and *s06* are approved by internship *i07* whereas students *s08*, *s04* and *s09* are disapproved (see Line 30).

In :numref:`internships7` we can now submit these reciprocal bipolar approval voting profiles *bapS* and *bapI* to the :py:class:`~class:pairings.BestBachetInterGroupMatching` constructor. 

.. code-block:: pycon
   :name: internships7
   :linenos:
   :caption: Resolving the intergroup group pairing problem 
   :emphasize-lines: 3-12,19,26,29,31

   >>> bbm1 = BestBachetInterGroupMatching(bapS,bapI)
   >>> bbm1.showMatchingWithFitnessScores()
    ['s07', 'i06'] (351444)
    ['s09', 'i02'] (335872)
    ['s04', 'i09'] (320406)
    ['s08', 'i04'] (319226)
    ['s03', 'i08'] (318162)
    ['s02', 'i03'] (300400)
    ['s01', 'i07'] (299120)
    ['s10', 'i05'] (274604)
    ['s05', 'i10'] (265408)
    ['s06', 'i01'] (229610)
   >>> bbm1.showMatchingFairness()
    -----
     Students correlations:
      's01': +1.000, 's02': +1.000, 's03': +1.000, 's04': +1.000,
      's05': +0.000, 's06': +0.000, 's07': +1.000, 's08': +0.000,
      's09': +1.000, 's10': +1.000
      Average correlation (a) : 0.700
      Standard deviation      : 0.483
    -----
     Internships correlations:
      'i01': +1.000, 'i02': +1.000, 'i03': +0.000, 'i04': +1.000,
      'i05': +1.000, 'i06': +1.000, 'i07': +1.000, 'i08': +0.000,
      'i09': +0.000, 'i10': +0.000
      Average correlation (b) : 0.700
      Standard deviation      : 0.483
    -----
     Average overall correlation : 0.700
     Standard Deviation          : 0.470
     Unfairness |(a) - (b)|      : 0.000

Above we may notice that our best *Bachet* matching directly assembles an optimal fair pairing solution where both the students and the internships are equally served (see Lines 19,26,29, and 31). Hence, there is no need anymore for running any fairness enhancing heuristic using this optimal initial matching. Seven students and seven internships, each out of ten, get proposed approved matches and no student or internship is proposed any disapproved match.

.. note::

   It is essentially the better matching fitness discriminating power of the *Bachet* ranking scores that judiciously serve our ranked pairs based pairing construction without loosing the *Condorcet* consistency property of the simpler *Copeland* matching fitness scores. See also  :ref:`Applications of bipolar-valued base 3 encoded Bachet numbers <Bachet-Tutorial-label>`.

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _Exercises-label:

Exercises
---------

We propose hereafter some decision problems which may serve as exercises and exam questions in an *Algorithmic Decision Theory* Course. They cover *selection*, *ranking* and *rating* decision problems. The exercises are marked as follows: § (warming up), §§ (home work), §§§ (research work).

.. contents:: 
	:depth: 1
	:local:

Solutions should be supported both by computational Python code using the **Digraph3** programming resources as well as by methodological and algorithmic arguments from the `Algorithmic Decision Theory <adtLectures.html>`_ Lectures.


Who will receive the best student award? (§)
````````````````````````````````````````````

**Data**

Below in :numref:`gradesEx1` you see the actual grades obtained by four students : *Ariana* (A), *Bruce* (B), *Clare* (C) and *Daniel* (D) in five courses: *C1*, *C2*, *C3*, *C4* and *C5* weighted by their respective ECTS points. 

.. table:: Grades obtained by the students
   :name: gradesEx1

   ============  ==== ==== ==== ==== ==== 
    Course        C1   C2   C3   C4   C5
    ECTS          2    3    4    2    4
   ============  ==== ==== ==== ==== ====
    Ariana (A)    11   13    9   15   11
    Bruce (B)     12    9   13   10   13
    Clare (C)      8   11   14   12   14
    Daniel (D)    15   10   12    8   13
   ============  ==== ==== ==== ==== ====

The grades shown in :numref:`gradesEx1` are given on an ordinal performance scale from 0 pts (weakest) to 20 pts (highest). Assume that the grading admits a *preference* threshold of 1 points. No *considerable* performance differences are given. The more **ECTS** points, the more importance a course takes in the curriculum of the students. An award is to be granted to the *best* amongst these four students.

**Questions**

1. Edit a :ref:`PerformanceTableau <New-PerformanceTableau-Tutorial-label>` instance with the data shown above. 

2. Who would you nominate ?

3. Explain and motivate your selection algorithm.

4. Assume that the grading may actually admit an *indifference* threshold of 1 point and a *preference* threshold of 2 points. How stable is your result with respect to the actual preference discrimination power of the grading scale?
   

How to fairly rank movies (§)
`````````````````````````````

**Data**

- File `graffiti03.py <_static/graffiti03.py>`_  contains a performance tableau about the rating of movies to be seen in the city of Luxembourg, February 2003. Its content is shown in :numref:`graffiti03_1` below.

.. code-block:: pycon
   :linenos:

   >>> from perfTabs import PerformanceTableau
   >>> t = PerformanceTableau('graffiti03')
   >>> t.showHTMLPerformanceHeatmap(WithActionNames=True,
   ...                        pageTitle='Graffiti Star wars',
   ...                        rankingRule=None,colorLevels=5,
   ...                        ndigits=0)   

.. Figure:: graffiti03_1.png
   :name: graffiti03_1
   :width: 600 px
   :align: center

   Graffiti magazine's movie ratings from February 2003

The critic's opinions are expressed on a 7-graded scale: -2 (two zeros, *I hate*), -1 (one zero, *I don't like*), 1 (one star, *maybe*), 2 (two stars, *good*), 3 (three stars, *excellent*), 4 (four stars, *not to be missed*), and 5 (five stares, *a master piece*). Notice the many missing data (NA) when a critic had not seen the respective movie. Mind also that the ratings of two movie critics (*jh* and *vt*) are given a higher significance weight.

**Questions**

1. The Graffiti magazine suggest a best rated movie with the help of an average number of stars, ignoring the missing data and any significance weights of the critics. By taking into account missing data and varying significance weights, how may one find the best rated movie without computing any average rating scores ?

2. How would one rank these movies so as to at best respect the weighted rating opinions of each movie critic ?

3. In what ranking position would appear a movie not seen by any movie critic ? Confirm computationally the answer by adding such a fictive, *not at all evaluated*, movie to the given performance tableau instance. 

4. How robust are the preceeding results when the significance weights of the movie critics are considered to be only ordinal grades ?

What is your best choice recommendation? (§)
````````````````````````````````````````````

**Data** [46]_

A person, who wants to by a TV set, retains after a first selection, eight potential TV models. To make up her choice these eight models were evaluated with respect to three decision objectives of *equal importance*: - **Costs** of the set (to be minimized); - **Picture and Sound** quality of the TV (to be maximized): - **Maintenace contract** quality of the provider (to be maximized).

The **Costs** objective is assessed by the price of the TV set (criterion *Pr* to be minimized). *Picture* quality (criterion *Pq*), *Sound* quality (criterion *Sq*) and *Maintenace contract* quality (criterion *Mq*) are each assessed on a four-level qualitative performance scale: -1 (*not good*), 0 (*average*), 1 (*good*) and 2 (*very good*).

The actual evaluation data are gathered in :numref:`performancesEx2` below.    

.. table:: Performance evaluations of the potential TV sets
   :name: performancesEx2

   ==============  ======== ==== ==== ====
    Criteria        Pr (€)   Pq   Sq   Mq
    Significance    2        1    1    2
   ==============  ======== ==== ==== ==== 
    Model T1        -1300    2    2     0
    Model T2        -1200    2    2     1
    Model T3        -1150    2    1     1
    Model T4        -1000    1    1    -1
    Model T5        -950     1    1     0
    Model T6        -950     0    1    -1
    Model T7        -900     1    0    -1
    Model T8        -900     0    0     0
   ==============  ======== ==== ==== ==== 

The *Price* criterion *Pr* supports furthermore an *indifference* threshold of 25.00 € and a *preference* threshold of 75.00 €. No considerable performance differences (*veto* thresholds) are to be considered.

**Questions**

1. Edit a :ref:`PerformanceTableau <New-PerformanceTableau-Tutorial-label>` instance with the data shown above and illustrate its content by best showing *objectives*, *criteria*, *decision alternatives* and *performance table*. If needed, write adequate python code.

2. What is the best TV set to recommend?

3. Illustrate your best choice recommendation with an adequate graphviz drawing.

4. Explain and motivate your selection algorithm.

5. Assume that the qualitative criteria: *Picture* quality (*Pq*), *Sound* quality (*Sq*), and *Maintenace contract* quality (*Mq*), are all three considered to be *equi-significant* and that the significance of the Price criterion (*Pr*) equals the significance of these three quality criteria taken together. How stable is your best choice recommendation with respect to changing these criteria significance weights?
   
What is the best public policy? (§§)
````````````````````````````````````

**Data files**

- File `perfTab_1.py <_static/perfTab_1.py>`_  contains a :ref:`3 Objectives performance tableau <Three-Objectives-Performance-Tableau-label>` with 100 performance records concerning public policies evaluated with respect to an economic, a societal and an environmental public decision objective.

- File `historicalData_1.py <_static/historicalData_1.py>`_ contains a performance tableau of the same kind with 2000 historical performance records. 

**Questions**

1. Illustrate the content of the given *perfTab_1.py* performance tableau by best showing *objectives*, *criteria*, *decision alternatives* and *performance table*. If needed, write adequate python code.

2. Construct the corresponding bipolar-valued outranking digraph. How *confident* and/or *robust* are the apparent outranking situations?

3. What are apparently the 5 best-ranked decision alternatives in your decision problem from the different decision objectives point of views and from a global fair compromise view? Justify your ranking approach from a methodological point of view.
   
4. How would you rate your 100 public policies into relative deciles classes ?

5. Using the given historical records in historicalData_1.py, how would you rate your 100 public policies into absolute deciles classes ? Explain the differencea you may observe between the absolute and the previous relative rating result.  

6. Select among your 100 potential policies a shortlist of up to 15 potential first policies,  all reaching an absolute performance quantile of at least 66.67%.

7. Based on the previous best policies shortlist (see Question 6), what is your eventual best-choice recommendation? Is it perhaps an unopposed best choice by all three objectives?

A fair diploma validation decision (§§§)
````````````````````````````````````````

**Data**

Use the :py:class:`~randomPerfTabs.RandomAcademicPerformanceTableau` constructor from the **Digraph3** Python resources for generating realistic random students performance tableaux concerning a curriculum of nine ECTS weighted Courses. Assume that all the gradings are done on an integer scale from 0 (weakest) to 20 (best). It is known that all grading procedures are inevitably imprecise; therefore we will assume an indifference threshold of 1 point and a preference theshold of 2 points. Thurthermore, a performance difference of more than 12 points is considerable and will trigger an outranking polarisation. To validate eventually their curriculum, the students are required to obtain more or less 10 points in each course. 

**Questions**

1. Design and implement a fair diploma validation decision rule based on the grades obtained in the nine Courses.

2. Run simulation tests with random students performance tableaux for validating your design and implementation.

Back to :ref:`Content Table <Tutorial-label>`

---------------------

.. _BigDigraphs-Tutorial-label:

Working with big outranking digraphs
====================================

This part introduces python resources for tackling large and big outranking digraphs. First we introduce a sparse model of large outranking digraphs (order < 1000). In a second section we show how to use multiprocessing resources for working with multiple threads in parallel (order < 10000). Finally, we introduce multiprocessing C-versions of the main Digraph3 modules for working with very big outranking digraphs (order > 10000).

.. contents:: 
	:depth: 1
	:local:

.. _SparseOutranking-Tutorial-label:

Sparse bipolar-valued outranking digraphs
-----------------------------------------
.. contents:: 
	:depth: 1
	:local:

The :py:class:`~ratingDigraphs.RatinbByRelativeQuantilesDigraph` constructor gives via the rating by relative quantiles a linearly ordered decomposition of the corresponding bipolar-valued outranking digraph (see :numref:`quantilesOrdering`). This decomposition leads us to a new **sparse pre-ranked** outranking digraph model.

The sparse pre-ranked outranking digraph model
``````````````````````````````````````````````

We may notice that a given outranking digraph -the association of a set of decision alternatives and an outranking relation- is, following the methodological requirements of the outranking approach, necessarily associated with a corresponding performance tableau. And, we may use this underlying performance tableau for linearly decomposing the set of potential decision alternatives into **ordered quantiles equivalence classes** by using the quantiles sorting technique seen in the previous Section. 

In the coding example shown in :numref:`PreRankedOutrankingDigraph` below, we generate for instance, first (Lines 2-3), a simple performance tableau of 75 decision alternatives and, secondly (Lines 4), we construct the corresponding :py:class:`~sparseOutrankingDigraphs.PreRankedOutrankingDigraph` instance called *prg*. Notice by the way the *BigData* flag (Line 3) used here for generating a parsimoniously commented performance tableau.

.. code-block:: pycon
   :name: PreRankedOutrankingDigraph
   :caption: Computing a *pre-ranked* sparse outranking digraph 
   :linenos:
   :emphasize-lines: 14,16-18

   >>> from randomPerfTabs import RandomPerformanceTableau
   >>> tp = RandomPerformanceTableau(numberOfActions=75,
   ...                               BigData=True,seed=100)
   >>> from sparseOutrankingDigraphs import \
   ...                         PreRankedOutrankingDigraph
   >>> prg = PreRankedOutrankingDigraph(tp,quantiles=5)
   >>> prg
    *----- Object instance description ------*
     Instance class    : PreRankedOutrankingDigraph
     Instance name     : randomperftab_pr
     # Actions         : 75
     # Criteria        : 7
     Sorting by        : 5-Tiling
     Ordering strategy : average
     # Components      : 9
     Minimal order     : 1
     Maximal order     : 25
     Average order     : 8.3
     fill rate         : 20.432%
     Attributes        : ['actions', 'criteria', 'evaluation', 'NA', 'name',
         'order', 'runTimes', 'dimension', 'sortingParameters',
	 'valuationdomain', 'profiles', 'categories', 'sorting',
	 'decomposition', 'nbrComponents', 'components',
	 'fillRate', 'minimalComponentSize', 'maximalComponentSize', ... ]

The ordering of the 5-tiling result is following the **average** lower and upper quintile limits strategy (see previous section and :numref:`PreRankedOutrankingDigraph` Line 14). We obtain here 9 ordered components of minimal order 1 and maximal order 25. The corresponding **pre-ranked decomposition** may be visualized as follows.

.. code-block:: pycon
   :name: quantilesDecomposition
   :caption: The quantiles decomposition of a pre-ranked outranking digraph 
   :linenos:
   :emphasize-lines: 3,15

   >>> prg.showDecomposition()
    *--- quantiles decomposition in decreasing order---*
     c1. ]0.80-1.00] : [5, 42, 43, 47]
     c2. ]0.60-1.00] : [73]
     c3. ]0.60-0.80] : [1, 4, 13, 14, 22, 32, 34, 35, 40,
                        41, 45, 61, 62, 65, 68, 70, 75]
     c4. ]0.40-0.80] : [2, 54]
     c5. ]0.40-0.60] : [3, 6, 7, 10, 15, 18, 19, 21, 23, 24,
                        27, 30, 36, 37, 48, 51, 52, 56, 58,
			63, 67, 69, 71, 72, 74]
     c6. ]0.20-0.60] : [8, 11, 25, 28, 64, 66]
     c7. ]0.20-0.40] : [12, 16, 17, 20, 26, 31, 33, 38, 39,
                        44, 46, 49, 50, 53, 55]
     c8. ]   <-0.40] : [9, 29, 60]
     c9. ]   <-0.20] : [57, 59]

The highest quintile class (]80%-100%]) contains decision alternatives *5*, *42*, *43* and *47*. Lowest quintile class (]-20%]) gathers alternatives *57* and *59* (see :numref:`quantilesDecomposition` Lines 3 and 15). We may inspect the resulting sparse outranking relation map as follows in a browser view.

   >>> prg.showHTMLRelationMap()

.. figure:: sparse75RelationMap.png
   :name: sparse75RelationMap
   :width: 550 px
   :align: center

   The relation map of a sparse outranking digraph	   

In :numref:`sparse75RelationMap` we easily recognize the 9 linearly ordered quantile equivalence classes. *Green* and *light-green* show positive **outranking** situations, whereas positive **outranked** situations are shown in **red** and **light-red**. Indeterminate situations appear in white. In each one of the 9 quantile equivalence classes we recover in fact the corresponding bipolar-valued outranking *sub-relation*, which leads to an actual **fill-rate** of 20.4% (see :numref:`PreRankedOutrankingDigraph` Line 20).

We may now check how faithful the sparse model represents the complete outranking relation.

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> g = BipolarOutrankingDigraph(tp)
   >>> corr = prg.computeOrdinalCorrelation(g)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.863
     Epistemic determination    :  0.315
     Bipolar-valued equivalence : +0.272
   
The ordinal correlation index between the standard and the sparse outranking relations is quite high (+0.863) and their bipolar-valued equivalence is supported by a mean criteria significance majority of (1.0+0.272)/2 = 64%.

It is worthwhile noticing in :numref:`PreRankedOutrankingDigraph` Line 18 that sparse pre-ranked outranking digraphs do not contain a *relation* attribute. The access to pairwise outranking characteristic values is here provided via a corresponding :py:meth:`~sparseOutrankingDigraph.relation` function.

.. code-block:: python
   :linenos:

   def relation(self,x,y):
       """
       Dynamic construction of the global
       outranking characteristic function r(x,y).
       """
       Min = self.valuationdomain['min']
       Med = self.valuationdomain['med']
       Max = self.valuationdomain['max']
       if x == y:
           return Med
       cx = self.actions[x]['component']
       cy = self.actions[y]['component']
       if cx == cy:
           return self.components[cx]['subGraph'].relation[x][y]
       elif self.components[cx]['rank'] > self.components[cy]['rank']:
           return Min
       else:
           return Max

All reflexive situations are set to the *indeterminate* value. When two decision alternatives belong to a same component -quantile equivalence class- we access the relation attribute of the corresponding outranking sub-digraph. Otherwise we just check the respective ranks of the components.

Ranking pre-ranked sparse outranking digraphs
`````````````````````````````````````````````

Each one of these 9 ordered components may now be locally ranked by using a suitable ranking rule. Best operational results, both in run times and quality, are more or less equally given with the *Copeland* and the *NetFlows* rules. The eventually obtained linear ordering (from the worst to best) is stored in a *prg.boostedOrder* attribute. A reversed linear ranking (from the best to the worst) is stored in a *prg.boostedRanking* attribute.
  
.. code-block:: pycon
   :name: boostedRanking
   :caption: Showing the component wise *Copeland* ranking
   :linenos:

   >>> prg.boostedRanking
    [43, 47, 42, 5, 73, 65, 68, 32, 62, 70, 35, 22, 75, 45, 1,
     61, 41, 34, 4, 13, 40, 14, 2, 54, 63, 37, 56, 71, 69, 36,
     19, 72, 15, 48, 6, 30, 74, 3, 21, 58, 52, 18, 7, 24, 27,
     23, 67, 51, 10, 25, 11, 8, 64, 28, 66, 53, 12, 31, 39, 55,
     20, 46, 49, 16, 44, 26, 38, 33, 17, 50, 29, 60, 9, 59, 57]

Alternative *43* appears *first ranked*, whereas alternative *57* is *last ranked* (see :numref:`boostedRanking` Line 2 and 6). The quality of this ranking result may be assessed by computing its ordinal correlation with the standard outranking relation.  

.. code-block:: pycon
   :linenos:
      
   >>> corr = g.computeRankingCorrelation(prg.boostedRanking)
   >>> g.showCorrelation(corr)
    Correlation indexes:
     Crisp ordinal correlation  : +0.807
     Epistemic determination    :  0.315
     Bipolar-valued equivalence : +0.254

We may also verify below that the *Copeland* ranking obtained from the standard outranking digraph is highly correlated (+0.822) with the one obtained from the sparse outranking digraph.

.. code-block:: pycon
   :linenos:

   >>> from linearOrders import CopelandOrder
   >>> cop = CopelandOrder(g)
   >>> print(cop.computeRankingCorrelation(prg.boostedRanking))
    {'correlation': 0.822, 'determination': 1.0}

Noticing the computational efficiency of the quantiles sorting construction, coupled with the separability property of the quantile class membership characteristics computation, we will make usage of the :py:class:`~sparseOutrankingDigraphs.PreRankedOutrankingDigraph` constructor in the :ref:`cythonized Digraph3 modules <HPC-Tutorial-label>` for HPC ranking big and even huge performance tableaux.

Back to :ref:`Content Table <Tutorial-label>`

-----------

.. _Multiprocessing-Tutorial-label:

Using Digraph3 multiprocessing resources
----------------------------------------

.. contents:: 
	:depth: 1
	:local:

Computing with multiple threads in parallel
```````````````````````````````````````````

Modern desktop and laptop computers usually provide a multithreaded CPU which allows to run several threads in parallel [53]_. In the Digraph3 resources we offer this usage with a *Threading*, a *nbrCores* or *nbrOfCPUs* and a *startMethod* parameter (see below Lines 5-6)  

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 5-6,25
      
   >>> from randomPerfTabs import RandomPerformanceTableau
   >>> t = RandomPerformanceTableau(numberOfActions=500,
   ...                        numberOfCriteria=13,seed=1)
   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> g = BipolarOutrankingDigraph(t,Threading=True,
   ...                              nbrCores=10,startMethod='spawn')
   >>> g
   *------- Object instance description ------*
   Instance class       : BipolarOutrankingDigraph
   Instance name        : rel_randomperftab
   Actions              : 500
   Criteria             : 13
   Size                 : 142091
   Determinateness (%)  : 62.08
   Valuation domain     : [-1.00;1.00]
   Attributes           : ['name', 'actions', 'ndigits', 'valuationdomain',
                           'criteria', 'methodData', 'evaluation', 'NA',
			   'order', 'runTimes', 'startMethod', 'nbrThreads',
			   'relation', 'gamma', 'notGamma']
   ----  Constructor run times (in sec.) ----
   Threads          : 10
   Start method     : spawn
   Total time       : 3.34283
   Data input       : 0.00941
   Compute relation : 3.20870
   Gamma sets       : 0.12471
   
The same computation without threading takes about four times more total run time (see above Line 25 and below Line 20).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 20

   >>> g = BipolarOutrankingDigraph(t,Threading=False,
   ...                nbrCores=10,startMethod='spawn',
   ...                WithConcordanceRelation=False,
   ...                WithVetoCounts=False)
   >>> g
    *------- Object instance description ------*
     Instance class       : BipolarOutrankingDigraph
     Instance name        : rel_randomperftab
     Actions              : 500
     Criteria             : 13
     Size                 : 142091
     Determinateness (%)  : 62.08
     Valuation domain     : [-1.00;1.00]
     Attributes           : ['name', 'actions', 'ndigits', 'valuationdomain',
                             'criteria', 'methodData', 'evaluation', 'NA',
			     'order', 'runTimes', 'nbrThreads', 'startMethod',
			     'relation', 'gamma', 'notGamma']
      ----  Constructor run times (in sec.) ----
      Start method     : None
      Total time       : 12.84823
      Data input       : 0.00941
      Compute relation : 12.73070
      Gamma sets       : 0.10812

These run times were obtained on a common desktop computer equipped with an 11th Gen Intel® Core™ i5-11400 × 12 processor and 16.0 BG of CPU memory.

Using the mpOutrankingDigraphs module
`````````````````````````````````````

A refactored and streamlined multiprocessing :py:mod:`mpOutrankingDigraphs` module for even faster computing bipolar outranking digraphs with up to several hundreds or thousands of decision actions has been added to the Digraph3 resources (see Lines 2-3 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 2-3,16

   >>> from mpOutrankingDigraphs import MPBipolarOutrankingDigraph
   >>> mpg = MPBipolarOutrankingDigraph(t,nbrCores=10,
   ...                Normalized=False,startMethod='spawn')
   >>> mpg
    *------- Object instance description ------*
    Instance class       : MPBipolarOutrankingDigraph
    Instance name        : rel_sharedPerfTab
    Actions              : 500
    Criteria             : 13
    Size                 : 142091
    Determinateness (%)  : 62.08
    Valuation domain     : [-13.00;13.00]
    Attributes           : ['name', 'actions', 'order', 'criteria',
                            'objectives', 'NA', 'evaluation', 'startMethod',
			    'nbrThreads', 'relation',
			    'largePerformanceDifferencesCount',
			    'valuationdomain', 'gamma', 'notGamma',
			    'runTimes']
    ----  Constructor run times (in sec.) ----
    Threads            : 10
    Start method       : 'spawn'
    Total time         : 1.41698
    Data input         : 0.00006
    Compute relation   : 1.27468
    Gamma sets         : 0.14207

Notice also in Line 16 above, that this computation provides the *largePerformanceDifferencesCount* attribute containing the results of the considerable performance differences counts. Setting parameter *WithVetoCounts* to *True* for the :py:class:`”outrankingDigraphs.BipolarOutrankingDigraph` constructor provides the same attribute, but adds about a second to the total run time of 13 seconds.

This attribute allows to print out the relation table with the considerable performance differences counts decoration (see Line 1 below).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 1,7-8,11-12

   >>> mpg.showRelationTable(hasLPDDenotation=True,toIndex=5)
   * ---- Relation Table -----
    r/(lpd)|  'a001'   'a002'   'a003'   'a004'   'a005'   
   --------|---------------------------------------------
    'a001' |  +13.00    -1.00    +1.00    +3.00    -1.00  
           |  (+0,+0)  (+0,+0)  (+0,+0)  (+0,+0)  (+0,+0) 
    'a002' |   +3.00   +13.00    +2.00   +13.00    +4.00  
           |  (+0,+0)  (+0,+0)  (+0,+0)  (+1,+0)  (+0,+0) 
    'a003' |   +1.00    +3.00   +13.00    -1.00    +4.00  
           |  (+0,+0)  (+0,+0)  (+0,+0)  (+0,+0)  (+0,+0) 
    'a004' |   +2.00   -13.00    +4.00   +13.00    +0.00  
           |  (+0,+0)  (+0,-1)  (+0,+0)  (+0,+0)  (+0,-1) 
    'a005' |   +4.00    +0.00    -3.00   +13.00   +13.00  
           |  (+0,+0)  (+0,+0)  (+0,+0)  (+1,+0)  (+0,+0) 
     Valuation domain: [-13.000; 13.000]

In Lines 7-8 above, we may for instance notice a considerably large positive performance difference when comparing alternatives 'a002' and 'a004' which results in a polarised *for certain valid* outranking situation: :math:`r(a_{002} \succsim a_{004}) = +13.00`. The converse situation is observed in Lines 11-12 where we may notice the corresponding considerably large negative performance difference leading this time to a polarised *for certain invalid* outranking situation: :math:`r(a_{004} \succsim a_{002}) = -13.00`.

Setting the Threading parameters
````````````````````````````````

Without specifying the number of cores (*nbrCores=None*) or the threading start method (*startMethod=None*), the :py:meth:`cpu_count` method from the :py:mod:`multiprocessing` module will be used to detect the number of available cores and the threading start method will be set by default to *spawn*.

It is possible to use instead the *forkserver* or the more traditional Posix *fork* start method (default on Linux) [52]_. Mind that the latter method, due to the very architecture of the Python interpreter C code, cannot be safe against specific dead locks leading to  hanging or freezing applications and zombie processes. [51]_

As of Python3.14+, it is possible to run multiple isolated python interpreters in parallel. The :py:class:`~mpOutrankingDigraphs.MPBipolarOutrankingDigraph` constructor provides the '*MultipleInterpreters* = *True*' setting for this purpose. The running interpreter minor version may be checked with '*sys.version_info[1] >= 14*'. 

When writing multiprocessing Digraph3 Python scripts not using the Posix *fork* start method, it is furthermore essential to protect the main program code with a *__name__=='__main__'* test against recursive re-excution (see below).

.. code-block:: python
   :linenos:

   >>> from mpOutrankingDigraphs import MPBipolarOutrankingDigraph
   >>> from randomPerfTabs import RandomPerformanceTableau
   >>> # main program code
   >>> if __name__ == '__main__':
   >>>    import sys
   >>>    t = RandomPerformanceTableau(numberOfActions=1000,
   ...                                numberOfCriteria=13,seed=1)
   >>>    if sys.version_info[1] >= 14:
   >>>       g = MPBipolarOutrankingDigraph(t,
   ...				   nbrCores=10,
   ...				   startMethod='spawn',
   ...				   MultipleInterpreters=True,
   ...				   Comments=True)
   >>>    else:
   >>>       g = MPBipolarOutrankingDigraph(t,
   ...				   nbrCores=10,
   ...				   startMethod='spawn',
   ...				   Comments=True)
   >>>    print(g)

Back to :ref:`Content Table <Tutorial-label>`

-----------

.. _HPC-Tutorial-label:

On ranking big outranking digraphs
----------------------------------

.. contents:: 
	:depth: 1
	:local:

C-compiled Python modules
`````````````````````````

The Digraph3 collection provides cythonized [6]_, i.e. C-compiled and optimised versions of the main Digraph3 modules for tackling multiple criteria decision problems facing very large sets of decision alternatives ( > 10000 ). Such problems appear usually with a combinatorial organisation of the potential decision alternatives, as is frequently the case in bioinformatics for instance. If HPC facilities with nodes supporting numerous cores (> 20) and big RAM (> 50GB) are available, ranking up to several millions of alternatives (see [BIS-2016]_) becomes effectively tractable.

Five cythonized Digraph3 modules, prefixed with the letter *c* and taking a *pyx* extension, are provided with their corresponding setup tools in the *Digraph3/cython* directory, namely

    - *cRandPerfTabs.pyx*
    - *cIntegerOutrankingDigraphs.pyx*
    - *cIntegerSortingDigraphs.pyx*
    - *cSparseIntegerOutrankingDigraphs.pyx*
    - *cQuantilesRankingDigraphs.pyx*

Their automatic compilation and installation (*...Digraph3$ make installPip*), alongside the standard Digraph3 python3 modules, requires the *cython* compiler [6]_ ( *...$ python3 m pip install cython wheel* ) and a C compiler ( *...$ sudo apt install gcc* ). Local *inplace* compilation and installation ( *.../Digraph3/cython$ make* ) is provided with a corresponding *makefile* in the *Digraph3/cython* directory.

Big Data performance tableaux
`````````````````````````````

In order to efficiently type the C variables, the :py:mod:`cRandPerfTabs` module provides the usual random performance tableau models, but, with **integer** action keys, **float** performance evaluations, **integer** criteria weights and **float** discrimination thresholds. And, to limit as much as possible memory occupation of class instances, all the usual verbose comments are dropped from the description of the *actions* and *criteria* dictionaries. 

.. code-block:: pycon
   :linenos:
   
   >>> from cRandPerfTabs import cRandomPerformanceTableau
   >>> t = cRandomPerformanceTableau(numberOfActions=4,numberOfCriteria=2)
   >>> t
       *------- PerformanceTableau instance description ------*
       Instance class   : cRandomPerformanceTableau
       Seed             : None
       Instance name    : cRandomperftab
       # Actions        : 4
       # Criteria       : 2
       Attributes       : ['randomSeed', 'name', 'actions', 'criteria',
			   'evaluation', 'weightPreorder']
   >>> t.actions
       OrderedDict([(1, {'name': '#1'}), (2, {'name': '#2'}),
		     (3, {'name': '#3'}), (4, {'name': '#4'})])
   >>> t.criteria
       OrderedDict([
       ('g1', {'name': 'RandomPerformanceTableau() instance',
	       'comment': 'Arguments: ; weightDistribution=equisignificant;
			    weightScale=(1, 1); commonMode=None',
	       'thresholds': {'ind': (10.0, 0.0),
			       'pref': (20.0, 0.0),
			       'veto': (80.0, 0.0)},
	       'scale': (0.0, 100.0),
	       'weight': 1,
	       'preferenceDirection': 'max'}),
       ('g2', {'name': 'RandomPerformanceTableau() instance',
	       'comment': 'Arguments: ; weightDistribution=equisignificant;
			   weightScale=(1, 1); commonMode=None',
	       'thresholds': {'ind': (10.0, 0.0),
			       'pref': (20.0, 0.0),
			       'veto': (80.0, 0.0)},
	       'scale': (0.0, 100.0),
	       'weight': 1,
	       'preferenceDirection': 'max'})])
   >>> t.evaluation
	{'g1': {1: 35.17, 2: 56.4, 3: 1.94, 4: 5.51},
	 'g2': {1: 95.12, 2: 90.54, 3: 51.84, 4: 15.42}}
   >>> t.showPerformanceTableau()
	Criteria |  'g1'    'g2'   
	Actions  |    1       1    
	---------|---------------
	   '#1'  |  91.18   90.42  
	   '#2'  |  66.82   41.31  
	   '#3'  |  35.76   28.86  
	   '#4'  |   7.78   37.64  

Conversions from the Big Data model to the standard model and vice versa are provided.

.. code-block:: pycon
   :linenos:
   
   >>> t1 = t.convert2Standard()
   >>> t1.convertWeight2Decimal()
   >>> t1.convertEvaluation2Decimal()
   >>> t1
    *------- PerformanceTableau instance description ------*
    Instance class   : PerformanceTableau
    Seed             : None
    Instance name    : std_cRandomperftab
    # Actions        : 4
    # Criteria       : 2
    Attributes       : ['name', 'actions', 'criteria', 'weightPreorder',
                        'evaluation', 'randomSeed']

C-implemented integer-valued outranking digraphs
````````````````````````````````````````````````

The C compiled version of the bipolar-valued digraph models takes integer relation characteristic values.

.. code-block:: pycon
   :linenos:
   
   >>> from cRandPerfTabs import cRandomPerformanceTableau
   >>> t = cRandomPerformanceTableau(numberOfActions=1000,numberOfCriteria=2)
   >>> from cIntegerOutrankingDigraphs import IntegerBipolarOutrankingDigraph
   >>> g = IntegerBipolarOutrankingDigraph(t,Threading=True,nbrCores=4)
   >>> g
      *------- Object instance description ------*
      Instance class   : IntegerBipolarOutrankingDigraph
      Instance name    : rel_cRandomperftab
      Actions          : 1000
      Criteria         : 2
      Size             : 465024
      Determinateness  : 56.877
      Valuation domain : {'min': -2, 'med': 0, 'max': 2,
                          'hasIntegerValuation': True}
      Attributes       : ['name', 'actions', 'criteria', 'totalWeight',
                          'valuationdomain', 'methodData', 'evaluation',
                          'order', 'runTimes', 'startMethod',
			  'nbrThreads', 'relation',
                          'gamma', 'notGamma']
      ----  Constructor run times (in sec.) ----
      Threads          : 4
      Start method     : spawn
      Total time       : 1.19811
      Data input       : 0.00183
      Compute relation : 0.91961
      Gamma sets       : 0.27664
      
On a classic intel-i5-11400x12 equipped PC, the :py:class:`~cIntegerOutrankingDigraphs.IntegerBipolarOutrankingDigraph` constructor takes with four multiprocessing threads about one second for computing a **million** pairwise outranking characteristic values. In a similar multiprocessing setting, the standard :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` class constructor operates about four times slower.

.. code-block:: pycon
   :linenos:

   >>> from outrankingDigraphs import BipolarOutrankingDigraph
   >>> t1 = t.convert2Standard()
   >>> g1 = BipolarOutrankingDigraph(t1,Threading=True,nbrCores=4)
   >>> g1
      *------- Object instance description ------*
      Instance class   : BipolarOutrankingDigraph
      Instance name    : rel_std_cRandomperftab
      Actions          : 1000
      Criteria         : 2
      Size             : 465024
      Determinateness  : 56.817
      Valuation domain : {'min': Decimal('-1.0'),
			  'med': Decimal('0.0'),
			  'max': Decimal('1.0'),
			  'precision': Decimal('0')}
      ----  Constructor run times (in sec.) ----
      Threads          : 4
      Start method     : spawn
      Total time       : 3.81307
      Data input       : 0.00305
      Compute relation : 3.41648
      Gamma sets       : 0.39353

By far, most of the run time is in each case needed for computing the individual pairwise outranking characteristic values. Notice also below the memory occupations of both outranking digraph instances. 

.. code-block:: pycon
   :linenos:

   >>> from digraphsTools import total_size
   >>> total_size(g)
    108662777
   >>> total_size(g1)
    113564067
   >>> total_size(g.relation)/total_size(g)
    0.34
   >>> total_size(g.gamma)/total_size(g)
    0.45

About 109MB for *g* and 114MB for *g1*. The standard *Decimal* valued :py:class:`~outrankingDigraphs.BipolarOutrankingDigraph` instance *g1* thus adds nearly 10% to the memory occupation of the corresponding :py:class:`~cIntegerOutrankingDigraphs.IntegerBipolarOutrankingDigraph` *g* instance (see Line 3 and 5 above). 3/4 of this memory occupation is due to the *g.relation* (34%) and the *g.gamma* (45%) dictionaries. And these ratios quadratically grow with the digraph order. To limit the object sizes for really big outranking digraphs, we need to abandon the complete implementation of adjacency tables and gamma functions.

The sparse outranking digraph implementation
````````````````````````````````````````````

The idea is to first decompose the complete outranking relation into an ordered collection of equivalent quantile performance classes. Let us consider for this illustration a random performance tableau with 100 decision alternatives evaluated on 7 criteria.

.. code-block:: pycon
   :linenos:

   >>> from cRandPerfTabs import cRandomPerformanceTableau
   >>> t = cRandomPerformanceTableau(numberOfActions=100,
   ...                               numberOfCriteria=7,seed=100)

We sort the 100 decision alternatives into overlapping quartile classes and rank with respect to the average quantile limits.

.. code-block:: pycon
   :linenos:

   >>> from cSparseIntegerOutrankingDigraphs import \
   ...      SparseIntegerOutrankingDigraph
   >>> sg = SparseIntegerOutrankingDigraph(t,quantiles=4,
   ...                      OptimalQuantileOrdering=False,
   ...                      Threading=False)
   >>> sg
    *----- Object instance description --------------*
    Instance class    : SparseIntegerOutrankingDigraph
    Instance name     : cRandomperftab_mp
    # Actions         : 100
    # Criteria        : 7
    Sorting by        : 4-Tiling
    Ordering strategy : average
    Ranking rule      : Copeland
    # Components      : 6
    Minimal order     : 1
    Maximal order     : 35
    Average order     : 16.7
    fill rate         : 24.970%
    Attributes        : ['runTimes', 'name', 'actions', 'criteria',
                        'evaluation', 'order', 'dimension',
                        'sortingParameters', 'nbrOfCPUs',
                        'valuationdomain', 'profiles', 'categories',
                        'sorting', 'minimalComponentSize',
                        'decomposition', 'nbrComponents', 'nd',
                        'components', 'fillRate',
                        'maximalComponentSize', 'componentRankingRule',
                        'boostedRanking']
    *----  Constructor run times (in sec.) ----
    Total time        : 0.02336
    QuantilesSorting  : 0.01150
    Preordering       : 0.00047
    Decomposing       : 0.01135
    Ordering          : 0.00001

We obtain in this example here a decomposition into 6 linearly ordered components with a maximal component size of 35 for component *c3*.

.. code-block:: pycon
   :linenos:

   >>> sg.showDecomposition()
    *--- quantiles decomposition in decreasing order---*
    c1. ]0.75-1.00] : [3, 22, 24, 34, 41, 44, 50, 53, 56, 62, 93]
    c2. ]0.50-1.00] : [7, 29, 43, 58, 63, 81, 96]
    c3. ]0.50-0.75] : [1, 2, 5, 8, 10, 11, 20, 21, 25, 28, 30, 33,
		       35, 36, 45, 48, 57, 59, 61, 65, 66, 68, 70,
		       71, 73, 76, 82, 85, 89, 90, 91, 92, 94, 95, 97]
    c4. ]0.25-0.75] : [17, 19, 26, 27, 40, 46, 55, 64, 69, 87, 98, 100]
    c5. ]0.25-0.50] : [4, 6, 9, 12, 13, 14, 15, 16, 18, 23, 31, 32,
		       37, 38, 39, 42, 47, 49, 51, 52, 54, 60, 67, 72,
		       74, 75, 77, 78, 80, 86, 88, 99]
    c6. ]<-0.25] : [79, 83, 84]

A restricted outranking relation is stored for each component with more than one alternative. The resulting global relation map of the first ranked 75 alternatives looks as follows.

   >>> sg.showRelationMap(toIndex=75)

.. figure:: sparseRelationMap.png
   :width: 450 px
   :align: center

   Sparse quartiles-sorting decomposed outranking relation (extract). **Legend**: *outranking* for certain (:math:`\top`); *outranked* for certain (:math:`\bot`); more or less *outranking* (:math:`+`); more or less *outranked* (:math:`-`); *indeterminate* ( ).

With a fill rate of 25%, the memory occupation of this sparse outranking digraph *sg* instance takes now only 769kB, compared to the 1.7MB required by a corresponding standard IntegerBipolarOutrankingDigraph instance.

    >>> print('%.0fkB' % (total_size(sg)/1024) )
    769kB

For sparse outranking digraphs, the adjacency table is implemented as a dynamic :py:func:`~cSparseIntegerOutrankingDigraphs.SparseIntegerOutrankingDigraph.relation` function instead of a double dictionary.

.. code-block:: pycon
   :linenos:

   def relation(self, int x, int y):
      """
      *Parameters*:
	    * x (int action key),
	    * y (int action key).
      Dynamic construction of the global outranking
      characteristic function *r(x S y)*.
      """
      cdef int Min, Med, Max, rx, ry
      Min = self.valuationdomain['min']
      Med = self.valuationdomain['med']
      Max = self.valuationdomain['max']
      if x == y:
          return Med
      else:
          cx = self.actions[x]['component']
	  cy = self.actions[y]['component']
	  rx = self.components[cx]['rank']
	  ry = self.components[cy]['rank']
	  if rx == ry:
	      try:
		  rxpg = self.components[cx]['subGraph'].relation
		  return rxpg[x][y]
	      except AttributeError:
		  componentRanking = self.components[cx]['componentRanking']
		  if componentRanking.index(x) < componentRanking.index(y):
		      return Max
		  else:
		      return Min
          elif rx > ry:
              return Min
          else:
	      return Max


Ranking big sets of decision alternatives
`````````````````````````````````````````

We may now rank the complete set of 100 decision alternatives by locally ranking with the *Copeland* or the *NetFlows* rule, for instance, all these individual components.

.. code-block:: pycon
   :linenos:

   >>> sg.boostedRanking
    [22, 53, 3, 34, 56, 62, 24, 44, 50, 93, 41, 63, 29, 58,
     96, 7, 43, 81, 91, 35, 25, 76, 66, 65, 8, 10, 1, 11, 61,
     30, 48, 45, 68, 5, 89, 57, 59, 85, 82, 73, 33, 94, 70,
     97, 20, 92, 71, 90, 95, 21, 28, 2, 36, 87, 40, 98, 46, 55,
     100, 64, 17, 26, 27, 19, 69, 6, 38, 4, 37, 60, 31, 77, 78,
     47, 99, 18, 12, 80, 54, 88, 39, 9, 72, 86, 42, 13, 23, 67,
     52, 15, 32, 49, 51, 74, 16, 14, 75, 79, 83, 84]

When actually computing linear rankings of a set of alternatives, the local outranking relations are of no practical usage, and we may furthermore reduce the memory occupation of the resulting digraph by

     1. refining the ordering of the quantile classes by taking into account how well an alternative is outranking the lower limit of its quantile class, respectively the upper limit of its quantile class is *not* outranking the alternative;
     2. dropping the local outranking digraphs and keeping for each quantile class only a locally ranked list of alternatives.

We provide therefore the :py:class:`~cSparseIntegerOutrankingDigraphs.cQuantilesRankingDigraph` class.   

.. code-block:: pycon
   :linenos:

   >>> from cSparseIntegerOutrankingDigraphs import \
   ...      cQuantilesRankingDigraph   
   >>> qr = cQuantilesRankingDigraph(t,4)
   >>> qr
    *----- Object instance description --------------*
    Instance class    : cQuantilesRankingDigraph
    Instance name     : cRandomperftab_mp
    # Actions         : 100
    # Criteria        : 7
    Sorting by        : 4-Tiling
    Ordering strategy : optimal
    Ranking rule      : Copeland
    # Components      : 47
    Minimal order     : 1
    Maximal order     : 10
    Average order     : 2.1
    fill rate         : 2.566%
    *----  Constructor run times (in sec.) ----*
    Nbr of threads    : 1
    Total time        : 0.03702
    QuantilesSorting  : 0.01785
    Preordering       : 0.00022
    Decomposing       : 0.01892
    Ordering          : 0.00000
    Attributes       : ['runTimes', 'name', 'actions', 'order',
			'dimension', 'sortingParameters', 'nbrOfCPUs',
			'valuationdomain', 'profiles', 'categories',
			'sorting', 'minimalComponentSize',
			'decomposition', 'nbrComponents', 'nd',
			'components', 'fillRate', 'maximalComponentSize',
			'componentRankingRule', 'boostedRanking']

With this *optimised* quantile ordering strategy, we obtain now 47 performance equivalence classes.

.. code-block:: pycon
   :linenos:

   >>> qr.components
    OrderedDict([
    ('c01', {'rank': 1,
	     'lowQtileLimit': ']0.75',
	     'highQtileLimit': '1.00]',
	     'componentRanking': [53]}),
    ('c02', {'rank': 2,
	     'lowQtileLimit': ']0.75',
	     'highQtileLimit': '1.00]',
	     'componentRanking': [3, 23, 63, 50]}),
    ('c03', {'rank': 3,
	     'lowQtileLimit': ']0.75',
	     'highQtileLimit': '1.00]',
	     'componentRanking': [34, 44, 56, 24, 93, 41]}), 
    ...
    ...
    ...
    ('c45', {'rank': 45,
	     'lowQtileLimit': ']0.25',
	     'highQtileLimit': '0.50]',
	     'componentRanking': [49]}),
    ('c46', {'rank': 46,
	     'lowQtileLimit': ']0.25',
	     'highQtileLimit': '0.50]',
	     'componentRanking': [52, 16, 86]}),
    ('c47', {'rank': 47,
	     'lowQtileLimit': ']<',
	     'highQtileLimit': '0.25]',
	     'componentRanking': [79, 83, 84]})])
   >>> print('%.0fkB' % (total_size(qr)/1024) )
    208kB

We observe an even more considerably less voluminous memory occupation: 208kB compared to the 769kB of the SparseIntegerOutrankingDigraph instance. It is opportune, however, to measure the loss of quality of the resulting *Copeland* ranking when working with sparse outranking digraphs.

.. code-block:: pycon
   :linenos:

   >>> from cIntegerOutrankingDigraphs import \
   ...      IntegerBipolarOutrankingDigraph
   >>> ig = IntegerBipolarOutrankingDigraph(t)
   >>> print('Complete outranking : %+.4f'\
   ...        % (ig.computeOrderCorrelation(ig.computeCopelandOrder())\
   ...           ['correlation']))
   
    Complete outranking : +0.7474
   >>> print('Sparse 4-tiling : %+.4f'\
   ...        % (ig.computeOrderCorrelation(\
   ...           list(reversed(sg.boostedRanking)))['correlation']))
   
    Sparse 4-tiling          : +0.7172
   >>> print('Optimzed sparse 4-tiling: %+.4f'\
   ...         % (ig.computeOrderCorrelation(\
   ...            list(reversed(qr.boostedRanking)))['correlation']))
   
    Optimzed sparse 4-tiling: +0.7051

The best ranking correlation with the pairwise outranking situations (+0.75) is naturally given when we apply the *Copeland* rule to the complete outranking digraph. When we apply the same rule to the sparse 4-tiled outranking digraph, we get a correlation of +0.72, and when applying the *Copeland* rule to the optimised 4-tiled digraph, we still obtain a correlation of +0.71. These results actually depend on the number of quantiles we use as well as on the given model of random performance tableau. In case of Random3ObjectivesPerformanceTableau instances, for instance, we would get in a similar setting a complete outranking correlation of +0.86, a sparse 4-tiling correlation of +0.82, and an optimzed sparse 4-tiling correlation of +0.81.

Back to :ref:`Content Table <Tutorial-label>`

---------------------

.. _HPC-Ranking-Tutorial-label:

HPC-Ranking of Big Sparse Outranking Digraphs
=============================================

Following from the separability property of the *q*-tiles sorting of each action into each *q*-tiles class, the *q*-sorting algorithm may be safely split into as much threads as are multiple processing cores available in parallel. Furthermore, the ranking procedure being local to each diagonal component, these procedures may as well be safely processed in parallel threads on each component restricted outranking digraph. Below some examples on different types of computers.

.. contents:: 
   :depth: 1
   :local:

	
.. _HPC-CommonDesktop-Tutorial-label:

On a common 2023 desktop computer
---------------------------------

On a common 2023 Terra desktop computer [56]_, equipped with a 11th Gen Intel® Core™ i5-11400 × 12 processor, 64.0 GiB of CPU memory and 762.2 GiB storage space, working under Ubuntu 23.10 we may rank a :py:class:`~cRandPerfTabs.cRandom3ObjectivesPerformanceTableau` instance of **five hundred thousand** multicriteria performance records in about 104 seconds with about 48 seconds for the quantiles sorting step and 55 seconds for the local components ranking step (see below Lines 42-).

.. code-block:: bash

   ../Digraph3/cython$ python3.12
   Python 3.12.0 (main, Oct  4 2023, 06:27:34) [GCC 13.2.0] on linux
   >>>
    
.. code-block:: pycon
   :linenos:
   :emphasize-lines: 3, 29-33, 42-

   >>> from cRandPerfTabs import\
   ...       cRandom3ObjectivesPerformanceTableau as cR3ObjPT
   >>> pt = cR3ObjPT(numberOfActions=500000,
   ...              numberOfCriteria=21,
   ...              weightDistribution='equiobjectives',
   ...              commonScale = (0.0,1000.0),
   ...              commonThresholds = [(1.5,0.0),(2.0,0.0),(75.0,0.0)],
   ...              commonMode = ['beta','variable',None],
   ...              missingDataProbability=0.05,
   ...              seed=16)
   >>> import cSparseIntegerOutrankingDigraphs as iBg
   >>> qr = iBg.cQuantilesRankingDigraph(pt,quantiles=7,
   ...                    quantilesOrderingStrategy='optimal',
   ...                    minimalComponentSize=1,
   ...                    componentRankingRule='Copeland',
   ...                    LowerClosed=False,
   ...                    Threading=True,
   ...                    tempDir='/tmp',
   ...                    nbrOfCPUs=12)
   >>> qr
   *----- Object instance description --------------*
    Instance class    : cQuantilesRankingDigraph
    Instance name     : random3ObjectivesPerfTab_mp
    Actions           : 500000
    Criteria          : 21
    Sorting by        : 7-Tiling
    Ordering strategy : optimal
    Ranking rule      : Copeland
    Components        : 146579
    Minimal order     : 1
    Maximal order     : 115
    Average order     : 3.4
    fill rate         : 0.002%
    Attributes        : ['runTimes', 'name', 'actions', 'order',
                         'dimension', 'sortingParameters',
			 'nbrThreads', 'startMethod', 'valuationdomain',
			 'profiles', 'categories', 'sorting',
			 'minimalComponentSize', 'decomposition',
			 'nbrComponents', 'nd', 'components',
			 'fillRate', 'maximalComponentSize',
			 'componentRankingRule', 'boostedRanking']
    ----  Constructor run times (in sec.) ----
    Threads           : 12
    StartMethod       : spawn
    Total time        : 104.48654
    QuantilesSorting  : 48.09243
    Preordering       : 1.26480
    Decomposing       : 55.12919

When ordering the 146579 components resulting from a 7-tiling sorting with the *optimal* quantiles ordering strategy, the order of a local component is limited to a maximal size of 115 actions which results in a total pairwise adjacency table fill rate of 0.002% (see Lines 29-33).

.. _HPC-UNILU-Platform-Tutorial-label:

On the HPC platform of the University of Luxembourg (Spring 2018)
-----------------------------------------------------------------

Bigger performance tableaux may definitely be ranked with a larger *cpu_count()*. We were using therefore in 2018 the HPC Platform of the University of Luxembourg (https://hpc.uni.lu/). The following run times for very big quantiles ranking problems of several millions of multicriteria performance records could be achieved both:

    - on Iris -skylake nodes with 28 cores [7]_, and
    - on the 3TB -bigmem Gaia-183 node with 64 cores [8]_,

by running the cythonized python modules in an Intel compiled virtual Python 3.6.5 environment [GCC Intel(R) 17.0.1 –enable-optimizations c++ gcc 6.3 mode] on *Debian* 8 Linux.

.. figure:: rankingRecords.png
   :width: 350 px
   :align: center

   HPC-UL Ranking Performance Records (Spring 2018)

Example python session on the HPC-UL Iris-126 -skylake node [7]_

.. code-block:: bash
   :linenos:

   (myPy365ICC) [rbisdorff@iris-126 Test]$ python
   Python 3.6.5 (default, May  9 2018, 09:54:28) 
   [GCC Intel(R) C++ gcc 6.3 mode] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 32-43

   >>> from cRandPerfTabs import\
   ...    cRandom3ObjectivesPerformanceTableau as cR3ObjPT

   >>> pt = cR3ObjPT(numberOfActions=1000000,
   ...             numberOfCriteria=21,
   ...             weightDistribution='equiobjectives',
   ...             commonScale = (0.0,1000.0),
   ...             commonThresholds = [(2.5,0.0),(5.0,0.0),(75.0,0.0)],
   ...             commonMode = ['beta','variable',None],
   ...             missingDataProbability=0.05,
   ...             seed=16)

   >>> import cSparseIntegerOutrankingDigraphs as iBg
   >>> qr = iBg.cQuantilesRankingDigraph(pt,quantiles=10,
   ...               quantilesOrderingStrategy='optimal',
   ...               minimalComponentSize=1,
   ...               componentRankingRule='NetFlows',
   ...               LowerClosed=False,
   ...               Threading=True,
   ...               tempDir='/tmp',
   ...               nbrOfCPUs=28)

   >>> qr
    *----- Object instance description --------------*
    Instance class    : cQuantilesRankingDigraph
    Instance name     : random3ObjectivesPerfTab_mp
    # Actions         : 1000000
    # Criteria        : 21
    Sorting by        : 10-Tiling
    Ordering strategy : optimal
    Ranking rule      : NetFlows
    # Components      : 233645
    Minimal order     : 1
    Maximal order     : 153
    Average order     : 4.3
    fill rate         : 0.001%
    *----  Constructor run times (in sec.) ----*
    Nbr of threads    : 28
    Start method      : fork
    Total time        : 177.02770
    QuantilesSorting  : 99.55377
    Preordering       : 5.17954
    Decomposing       : 72.29356

On this 2x14c Intel Xeon Gold 6132 @ 2.6 GHz equipped HPC node with 132GB RAM [7]_, deciles sorting and locally ranking a **million** decision alternatives evaluated on 21 incommensurable criteria, by balancing an economic, an environmental and a societal decision objective, takes us about **3 minutes** (see Lines 37-42 above); with about 1.5 minutes for the deciles sorting and, a bit more than one minute, for the local ranking of the local components. 

The optimised deciles sorting leads to 233645 components (see Lines 32-36 above) with a maximal order of 153. The fill rate of the adjacency table is reduced to 0.001%. Of the potential trillion (10^12) pairwise outrankings, we effectively keep only 10 millions (10^7). This high number of components results from the high number of involved performance criteria (21), leading in fact to a very refined epistemic discrimination of majority outranking margins. 

A non-optimised deciles sorting would instead give at most 110 components with inevitably very big intractable local digraph orders. Proceeding with a more detailed quantiles sorting, for reducing the induced decomposing run times, leads however quickly to intractable quantiles sorting times. A good compromise is given when the quantiles sorting and decomposing steps show somehow equivalent run times; as is the case in our two example sessions: 15 versus 14 seconds and 99.6 versus 77.3 seconds (see Listing before and Lines 41 and 43 above).     

Let us inspect the 21 marginal performances of the five best-ranked alternatives listed below. 

.. code-block:: pycon
   :linenos:

   >>> pt.showPerformanceTableau(
   ...               actionsSubset=qr.boostedRanking[:5],
   ...               Transposed=True)
   
   *----  performance tableau -----*
    criteria | weights |  #773909  #668947  #567308  #578560  #426464
    ---------|-------------------------------------------------------
     'Ec01'  |    42   |   969.81   844.71   917.00     NA     808.35  
     'So02'  |    48   |     NA     891.52   836.43     NA     899.22  
     'En03'  |    56   |   687.10     NA     503.38   873.90     NA  
     'So04'  |    48   |   455.05   845.29   866.16   800.39   956.14  
     'En05'  |    56   |   809.60   846.87   939.46   851.83   950.51  
     'Ec06'  |    42   |   919.62   802.45   717.39   832.44   974.63  
     'Ec07'  |    42   |   889.01   722.09   606.11   902.28   574.08  
     'So08'  |    48   |   862.19   699.38   907.34   571.18   943.34  
     'En09'  |    56   |   857.34   817.44   819.92   674.60   376.70  
     'Ec10'  |    42   |     NA     874.86     NA     847.75   739.94  
     'En11'  |    56   |     NA     824.24   855.76     NA     953.77  
     'Ec12'  |    42   |   802.18   871.06   488.76   841.41   599.17  
     'En13'  |    56   |   827.73   839.70   864.48   720.31   877.23  
     'So14'  |    48   |   943.31   580.69   827.45   815.18   461.04  
     'En15'  |    56   |   794.57   801.44   924.29   938.70   863.72  
     'Ec16'  |    42   |   581.15   599.87   949.84   367.34   859.70  
     'So17'  |    48   |   881.55   856.05     NA     796.10   655.37  
     'Ec18'  |    42   |   863.44   520.24   919.75   865.14   914.32  
     'So19'  |    48   |     NA       NA       NA     790.43   842.85  
     'Ec20'  |    42   |   582.52   831.93   820.92   881.68   864.81  
     'So21'  |    48   |   880.87     NA     628.96   746.67   863.82  

The given ranking problem involves 8 criteria assessing the economic performances, 7 criteria assessing the societal performances and 6 criteria assessing the environmental performances of the decision alternatives. The sum of criteria significance weights (336) is the same for all three decision objectives. The five best-ranked alternatives are, in decreasing order: #773909, #668947, #567308, #578560 and #426464.

Their random performance evaluations were obviously drawn on all criteria with a *good* (+) performance profile, i.e. a Beta(*alpha* = 5.8661, *beta* = 2.62203) law (see the tutorial :ref:`generating random performance tableaux <RandomPerformanceTableau-Tutorial-label>`). 

.. code-block:: pycon
   :linenos:

   >>> for x in qr.boostedRanking[:5]:
   ...     print(pt.actions[x]['name'],
   ...           pt.actions[x]['profile'])
   
    #773909 {'Eco': '+', 'Soc': '+', 'Env': '+'}
    #668947 {'Eco': '+', 'Soc': '+', 'Env': '+'}
    #567308 {'Eco': '+', 'Soc': '+', 'Env': '+'}
    #578560 {'Eco': '+', 'Soc': '+', 'Env': '+'}
    #426464 {'Eco': '+', 'Soc': '+', 'Env': '+'}

We consider now a partial performance tableau *best10*, consisting only, for instance, of the **ten best-ranked alternatives**, with which we may compute a corresponding integer outranking digraph valued in the range (-1008, +1008).  

.. code-block:: pycon
   :linenos:

   >>> from cRandPerfTabs import cPartialPerformanceTableau
   >>> best10 = cPartialPerformanceTableau(pt,qr.boostedRanking[:10])
   >>> from cIntegerOutrankingDigraphs import *   
   >>> g = IntegerBipolarOutrankingDigraph(best10)
   >>> g.valuationdomain
    {'min': -1008, 'med': 0, 'max': 1008, 'hasIntegerValuation': True}
   >>> g.showRelationTable(ReflexiveTerms=False)
    * ---- Relation Table -----
     r(x>y) | #773909 #668947 #567308 #578560 #426464 #298061 #155874 #815552 #279729 #928564
    --------|-----------------------------------------------------------------------------------
    #773909 |    -      +390     +90    +270     -50    +340    +220     +60    +116    +222
    #668947 |    +78     -       +42    +250     -22    +218     +56    +172     +74     +64
    #567308 |    +70    +418     -      +180    +156    +174    +266     +78    +256    +306
    #578560 |     -4     +78     +28     -       -12    +100     -48    +154    -110     -10
    #426464 |   +202    +258    +284    +138     -      +416    +312    +382    +534    +278
    #298061 |    -48     +68    +172     +32     -42      -      +54     +48    +248    +374
    #155874 |    +72    +378    +322    +174    +274    +466     -      +212    +308    +418
    #815552 |    +78    +126    +272    +318     +54    +194    +172     -       -14     +22
    #279729 |   +240    +230    -110    +290     +72    +140    +388     +62     -      +250
    #928564 |    +22    +228     -14    +246     +36     +78     +56    +110    +318     -
    r(x>y) image range := [-1008;+1008]
   >>> g.condorcetWinners()
    [155874, 426464, 567308]
   >>> g.computeChordlessCircuits()
    []
   >>> g.computeTransitivityDegree()
    0.78

Three alternatives -#155874, #426464 and #567308- qualify as *Condorcet* winners, i.e. they each **positively outrank** all the other nine alternatives. No chordless outranking circuits are detected, yet the transitivity of the apparent outranking relation is not given. And, no clear ranking alignment hence appears when inspecting the *strict* outranking digraph (i.e. the codual ~(-*g*) of *g*) shown in :numref:`converse-dual_rel_best10`.
  
.. code-block:: pycon
   :linenos:

   >>> (~(-g)).exportGraphViz()
   *---- exporting a dot file for GraphViz tools ---------*
    Exporting to converse-dual_rel_best10.dot
    dot -Tpng converse-dual_rel_best10.dot -o converse-dual_rel_best10.png

.. figure:: converse-dual_rel_best10.png
   :name: converse-dual_rel_best10
   :width: 400 px
   :align: center

   Validated *strict* outranking situations between the ten best-ranked alternatives

Restricted to these ten best-ranked alternatives, the *Copeland*, the *NetFlows* as well as the *Kemeny* ranking rule will all rank alternative #426464 first and alternative #578560 last. Otherwise the three ranking rules produce in this case more or less different rankings.

.. code-block:: pycon
   :linenos:

   >>> g.computeCopelandRanking()
    [426464, 567308, 155874, 279729, 773909, 928564, 668947, 815552, 298061, 578560]
   >>> g.computeNetFlowsRanking()
    [426464, 155874, 773909, 567308, 815552, 279729, 928564, 298061, 668947, 578560]
   >>> from linearOrders import KemenyOrder
   >>> ke = KemenyOrder(g,orderLimit=10)
   >>> ke.kemenyRanking
    [426464, 773909, 155874, 815552, 567308, 298061, 928564, 279729, 668947, 578560]


.. note::

   It is therefore *important* to always keep in mind that, based on pairwise outranking situations, there **does not exist** any **unique optimal ranking**; especially when we face such big data problems. Changing the number of quantiles, the component ranking rule, the optimised quantile ordering strategy, all this will indeed produce, sometimes even substantially, diverse global ranking results.

.. _HPC-Meluxina-Tutorial-label:

On the MeluXina EuroHPC supercomputer (Summer 2024) [54]_
---------------------------------------------------------

Summer 2024, the author was granted the opportunity to use HPC resources of the MeluXina EuroHPC supercomputer [55]_  (https://www.luxprovide.lu/meluxina/). Special big memory computing nodes on this HPC platform offer a large RAM for particularly demanding workloads. Each such node is composed of 2 AMD Rome CPUs (64 core @ 2.6 GHz, 256HT cores total), has 4 TB of memory (4096 GB) and 1.92 TB of local storage.

Following timings (see :numref:`meluxina`) could be achieved with a specially designed :py:mod:`cQuantilesRankingDigraphs` module [57]_ when q-tiling and ranking multiple incommensurable performance records of 21 criteria assessing three decision objectives, namely economic, environmental and societal aspects ( see the :ref:`tutorial <Three-Objectives-Performance-Tableau-label>` on generating random three-objectives performance tableaux).


.. table:: EuroHPC MeluXina Ranking Performance Records (Summer 2024)
   :name: meluxina

   ============ =========== ===== ========= ========== ========= ========= =========
    digraph      relation     q    nbr of    q-tiling   nbr of    nbr of    tot.run    
    order        size              sorters   time       compon.   rankers   time   
   ============ =========== ===== ========= ========== ========= ========= =========
    1000000      1x10^12      7     100         30"      251468      48       1'07"  
    2000000      4x10^12      9     128       1'06"      313870      64       2'43"   
    3000000      9x10^12      7     128       1'44"      361401      64       4'20"
    4000000      16x10^12     7     128       2'26"      389459     128       5'56"
    5000000      25x10^12     7     128       3'05"      411422      84       8'35"
    6000000      36x10^12     9     128       4'05"      439443     128      12'11"
    7000000      49x10^12     7     128       4'48"      444444     128      15'06"
    8000000      64x10^12     7     192       5'31"      457180     220      15'33"
    9000000      81x10^12     7     192       6'02"      469127     220      18'40"
    10000000     1x10^14      9     220       6'46"      500475     240      23'17"
   ============ =========== ===== ========= ========== ========= ========= =========

One million records could be ranked with 100 sorting and 48 ranking multiprocessing threads in about 67 seconds. The quantiles sorting step is based on 7-tiling. Three million records could be ranked with 128 sorters and 64 rankers in 4 min. and 20 sec. and the quantiles sorting step is here again based on 7-tiling. With 128 sorters and 84 rankers, up to five million records could be 7-tiled and ranked in 8 min. and 35 sec.

Below is shown an example *MeluXina* session for ranking **six million** incommensurable performance records assessing 3 decision objectives concerning economic, environmental and societal aspects on 21 criteria [58]_. The Python 3.12.4 interpreter, compiled with GCC 8.5.0 RH and enabled optimizations, is running in a virtual environment on RH 8.5.0-20 Linux. All the cythonized modules were compiled with Cython-3.0.10 in the same environment. [57]_ 

.. code-block:: bash

   (MyPy3124) [userRB@mel4005 Digraph3]$ python3
   Python 3.12.4 (main, Jul 19 2024, 15:25:25)
   [GCC 8.5.0 20210514 (Red Hat 8.5.0-20)] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>>
    
.. code-block:: pycon
   :linenos:
   :emphasize-lines: 26,28,31,35,45-

   >>> from cRandPerfTabs import\
   ...      cRandom3ObjectivesPerformanceTableau as cR3ObjPT
   >>> pt = cR3ObjPT(numberOfActions=6000000,
   ...              numberOfCriteria=21,
   ...              weightDistribution='equiobjectives',
   ...              commonScale = (0.0,1000.0),
   ...              commonThresholds = [(1.5,0.0),(2.0,0.0),(75.0,0.0)],
   ...              commonMode = ['beta','variable',None],
   ...              missingDataProbability=0.05,
   ...              seed=16)
   >>> import cQuantilesRankingDigraphs as QRD
   >>> qr = QRD.cQuantilesRankingDigraph(pt,quantiles=9,
   ...                    quantilesOrderingStrategy='optimal',
   ...                    minimalComponentSize=1,
   ...                    componentRankingRule='Copeland',
   ...                    LowerClosed=False,
   ...                    Threading=True,
   ...                    nbrOfSorters=128,
   ...                    nbrOfRankers=128,
   ...                    tempDir='/project/scratch/userRB',
   ...                    Comments=False)
   >>> qr
    *----- Object instance description --------------*
    Instance class     : cQuantilesRankingDigraph
    Instance name      : random3ObjectivesPerfTab_mp
    Actions            : 6000000
    Criteria           : 21
    Sorting by         : 9-Tiling
    Ordering strategy  : optimal
    Ranking rule       : Copeland
    Components         : 439443
     Minimal order     : 1
     Maximal order     : 924
     Average order     : 13.7
    fill rate          : 0.001%
    Attributes         : ['runTimes', 'name', 'actions', 'order',
                          'dimension', 'sortingParameters', 'nbrOfSorters',
                          'startMethod', 'valuationdomain', 'profiles',
                          'categories', 'sorting', 'minimalComponentSize',
                          'decomposition', 'nbrComponents', 'nd',
                          'nbrOfRankers', 'components', 'fillRate',
                          'maximalComponentSize', 'componentRankingRule',
                          'boostedRanking']
    ----  Constructor run times (in sec.) ----
    Sorting threads    : 128
    Ranking threads    : 128
    StartMethod        : spawn
    Total time         : 730.49080
    Data input         : 104.95025
    QuantilesSorting   : 245.87293
    Preordering        : 21.06959
    Components ranking : 354.03710

With 128 sorting threads and 128 ranking threads, we need about 12 min., 4 min. for the 9-tiling step and 7 min. for locally ranking each one of the 439443 components. The fill-rate of the resulting sparse outranking digraph is 0.001%.


Back to :ref:`Content Table <Tutorial-label>`

--------------------------------------

.. _Moving-To-Graphs-label:

Moving on to undirected graphs
==============================

This last part of the tutorials introduces Python resources for working with undirected graphs.

.. contents:: 
   :depth: 1
   :local:

------------------------

.. _Graphs-Tutorial-label:

Working with the :py:mod:`graphs` module
----------------------------------------

.. contents:: 
   :depth: 1
   :local:

.. only:: html
	  
   .. seealso:: The technical documentation of the :ref:`graphs module <graphs-label>`.

Structure of a :py:class:`~graphs.Graph` object
```````````````````````````````````````````````

In the :py:mod:`graphs` module, the root :py:class:`~graphs.Graph` class provides a generic **simple graph model**, without loops and multiple links. A given object of this class consists in:

1. the graph **vertices** : a dictionary of vertices with 'name' and 'shortName' attributes,
2. the graph **valuationDomain** , a dictionary with three entries: the minimum (-1, means certainly no link), the median (0, means missing information) and the maximum characteristic value (+1, means certainly a link),
3. the graph **edges** : a dictionary with frozensets of pairs of vertices as entries carrying a characteristic value in the range of the previous valuation domain,
4. and its associated **gamma function** : a dictionary containing the direct neighbors of each vertex, automatically added by the object constructor.

   .. _tutorialGraph.py: _static/tutorialGraph.py

A Python encoded random :py:class:`~graphs.Graph` object is available for downloading here `tutorialGraph.py`_. The file's content is the follwing.

.. code-block:: python
   :linenos:

    # Graph instance saved in Python format
    vertices = {
    'v1': {'shortName': 'v1', 'name': 'random vertex'},
    'v2': {'shortName': 'v2', 'name': 'random vertex'},
    'v3': {'shortName': 'v3', 'name': 'random vertex'},
    'v4': {'shortName': 'v4', 'name': 'random vertex'},
    'v5': {'shortName': 'v5', 'name': 'random vertex'},
    'v6': {'shortName': 'v6', 'name': 'random vertex'},
    'v7': {'shortName': 'v7', 'name': 'random vertex'},
    }
    valuationDomain = {'min':-1,'med':0,'max':1}
    edges = {
    frozenset(['v1','v2']) : -1, 
    frozenset(['v1','v3']) : -1, 
    frozenset(['v1','v4']) : -1, 
    frozenset(['v1','v5']) : 1, 
    frozenset(['v1','v6']) : -1, 
    frozenset(['v1','v7']) : -1, 
    frozenset(['v2','v3']) : 1, 
    frozenset(['v2','v4']) : 1, 
    frozenset(['v2','v5']) : -1, 
    frozenset(['v2','v6']) : 1, 
    frozenset(['v2','v7']) : -1, 
    frozenset(['v3','v4']) : -1, 
    frozenset(['v3','v5']) : -1, 
    frozenset(['v3','v6']) : -1, 
    frozenset(['v3','v7']) : -1, 
    frozenset(['v4','v5']) : 1, 
    frozenset(['v4','v6']) : -1, 
    frozenset(['v4','v7']) : 1, 
    frozenset(['v5','v6']) : 1, 
    frozenset(['v5','v7']) : -1, 
    frozenset(['v6','v7']) : -1, 
    }

The stored graph data can be recalled and plotted with the generic :py:func:`~graphs.Graph.exportGraphViz()` method as follows (see [1]_ ).

.. code-block:: pycon
   :linenos:

   >>> from graphs import Graph
   >>> g = Graph('tutorialGraph')
   >>> g.exportGraphViz()
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutorialGraph.dot
    fdp -Tpng tutorialGraph.dot -o tutorialGraph.png

.. figure:: tutorialGraph.png
   :width: 400 px
   :align: center

   Tutorial graph instance

Properties, like the gamma function and vertex degrees and neighbourhood depths may be shown with a `graphs.Graph.showShort()` method.

.. code-block:: pycon
   :linenos:

   >>> g.showShort()
    *---- short description of the graph ----*
    Name             : 'tutorialGraph'
    Vertices         :  ['v1', 'v2', 'v3', 'v4', 'v5', 'v6', 'v7']
    Valuation domain :  {'min': -1, 'med': 0, 'max': 1}
    Gamma function   : 
    v1 -> ['v5']
    v2 -> ['v6', 'v4', 'v3']
    v3 -> ['v2']
    v4 -> ['v5', 'v2', 'v7']
    v5 -> ['v1', 'v6', 'v4']
    v6 -> ['v2', 'v5']
    v7 -> ['v4']
    degrees      :  [0, 1, 2, 3, 4, 5, 6]
    distribution :  [0, 3, 1, 3, 0, 0, 0]
    nbh depths   :  [0, 1, 2, 3, 4, 5, 6, 'inf.']
    distribution :  [0, 0, 1, 4, 2, 0, 0, 0]

A :py:class:`~graphs.Graph` instance corresponds bijectively to a symmetric :py:class:`~digraphs.Digraph` instance and we may easily convert from one to the other with the :py:func:`~graphs.Graph.graph2Digraph()`, and vice versa with the :py:func:`~digraphs.Digraph.digraph2Graph()` method. Thus, all resources of the :py:class:`~digraphs.Digraph` class, suitable for symmetric digraphs, become readily available, and vice versa.

.. code-block:: pycon
   :linenos:

   >>> dg = g.graph2Digraph()
   >>> dg.showRelationTable(ndigits=0,ReflexiveTerms=False)
    * ---- Relation Table -----
      S  |  'v1'  'v2'  'v3'  'v4'  'v5'  'v6'  'v7'	  
    -----|------------------------------------------
    'v1' |    -    -1    -1    -1     1    -1    -1	 
    'v2' |   -1     -     1     1    -1     1    -1	 
    'v3' |   -1     1     -    -1    -1    -1    -1	 
    'v4' |   -1     1    -1     -     1    -1     1	 
    'v5' |    1    -1    -1     1     -     1    -1	 
    'v6' |   -1     1    -1    -1     1     -    -1	 
    'v7' |   -1    -1    -1     1    -1    -1     -
   >>> g1 = dg.digraph2Graph()
   >>> g1.showShort()
    *---- short description of the graph ----*
    Name             : 'tutorialGraph'
    Vertices         :  ['v1', 'v2', 'v3', 'v4', 'v5', 'v6', 'v7']
    Valuation domain :  {'med': 0, 'min': -1, 'max': 1}
    Gamma function   : 
    v1 -> ['v5']
    v2 -> ['v3', 'v6', 'v4']
    v3 -> ['v2']
    v4 -> ['v5', 'v7', 'v2']
    v5 -> ['v6', 'v1', 'v4']
    v6 -> ['v5', 'v2']
    v7 -> ['v4']
    degrees      :  [0, 1, 2, 3, 4, 5, 6]
    distribution :  [0, 3, 1, 3, 0, 0, 0]
    nbh depths   :  [0, 1, 2, 3, 4, 5, 6, 'inf.']
    distribution :  [0, 0, 1, 4, 2, 0, 0, 0]

q-coloring of a graph
`````````````````````

A 3-coloring of the tutorial graph *g* may for instance be computed and plotted with the :py:class:`~graphs.Q_Coloring` class as follows.

.. code-block:: pycon
   :linenos:

   >>> from graphs import Q_Coloring
   >>> qc = Q_Coloring(g)
    Running a Gibbs Sampler for 42 step !
    The q-coloring with 3 colors is feasible !!
   >>> qc.showConfiguration()
    v5 lightblue
    v3 gold
    v7 gold
    v2 lightblue
    v4 lightcoral
    v1 gold
    v6 lightcoral
   >>> qc.exportGraphViz('tutorial-3-coloring')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutorial-3-coloring.dot
    fdp -Tpng tutorial-3-coloring.dot -o tutorial-3-coloring.png

.. figure:: tutorial-3-coloring.png
   :width: 400 px
   :align: center

   3-Coloring of the tutorial graph

Actually, with the given tutorial graph instance, a 2-coloring is already feasible.

.. code-block:: pycon
   :linenos:

   >>> qc = Q_Coloring(g,colors=['gold','coral'])
    Running a Gibbs Sampler for 42 step !
    The q-coloring with 2 colors is feasible !!
   >>> qc.showConfiguration()
    v5 gold
    v3 coral
    v7 gold
    v2 gold
    v4 coral
    v1 coral
    v6 coral
   >>> qc.exportGraphViz('tutorial-2-coloring')
    Exporting to tutorial-2-coloring.dot
    fdp -Tpng tutorial-2-coloring.dot -o tutorial-2-coloring.png

.. figure:: tutorial-2-coloring.png
   :width: 400 px
   :align: center

   2-coloring of the tutorial graph

MIS and clique enumeration
``````````````````````````

2-colorings define independent sets of vertices that are maximal in cardinality; for short called a **MIS**. Computing such MISs in a given :py:class:`~graphs.Graph` instance may be achieved by the :py:meth:`~graphs.Graph.showMIS` method.

.. code-block:: pycon
   :linenos:

   >>> g = Graph('tutorialGraph')
   >>> g.showMIS()
    *---  Maximal Independent Sets ---*
    ['v2', 'v5', 'v7']
    ['v3', 'v5', 'v7']
    ['v1', 'v2', 'v7']
    ['v1', 'v3', 'v6', 'v7']
    ['v1', 'v3', 'v4', 'v6']
    number of solutions:  5
    cardinality distribution
    card.:  [0, 1, 2, 3, 4, 5, 6, 7]
    freq.:  [0, 0, 0, 3, 2, 0, 0, 0]
    execution time: 0.00032 sec.
    Results in self.misset
   >>> g.misset
    [frozenset({'v7', 'v2', 'v5'}), 
     frozenset({'v3', 'v7', 'v5'}), 
     frozenset({'v1', 'v2', 'v7'}), 
     frozenset({'v1', 'v6', 'v7', 'v3'}), 
     frozenset({'v1', 'v6', 'v4', 'v3'})]

A MIS in the dual of a graph instance *g* (its negation *-g* [14]_), corresponds to a maximal **clique**, i.e. a maximal complete subgraph in *g*. Maximal cliques may be directly enumerated with the :py:meth:`~graphs.Graph.showCliques` method.

.. code-block:: pycon
   :linenos:

   >>> g.showCliques()
    *---  Maximal Cliques ---*
    ['v2', 'v3']
    ['v4', 'v7']
    ['v2', 'v4']
    ['v4', 'v5']
    ['v1', 'v5']
    ['v2', 'v6']
    ['v5', 'v6']
    number of solutions:  7
    cardinality distribution
    card.:  [0, 1, 2, 3, 4, 5, 6, 7]
    freq.:  [0, 0, 7, 0, 0, 0, 0, 0]
    execution time: 0.00049 sec.
    Results in self.cliques
   >>> g.cliques
    [frozenset({'v2', 'v3'}), frozenset({'v4', 'v7'}), 
     frozenset({'v2', 'v4'}), frozenset({'v4', 'v5'}), 
     frozenset({'v1', 'v5'}), frozenset({'v6', 'v2'}), 
     frozenset({'v6', 'v5'})]

Line graphs and maximal matchings
`````````````````````````````````

The module also provides a :py:class:`~graphs.LineGraph` constructor. A **line graph** represents the **adjacencies between edges** of the given graph instance. We may compute for instance the line graph of the 5-cycle graph.

.. code-block:: pycon
   :linenos:

   >>> from graphs import CycleGraph, LineGraph
   >>> g = CycleGraph(order=5)
   >>> g
    *------- Graph instance description ------*
    Instance class   : CycleGraph
    Instance name    : cycleGraph
    Graph Order      : 5
    Graph Size       : 5
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
			'edges', 'size', 'gamma']
   >>> lg = LineGraph(g)
   >>> lg
    *------- Graph instance description ------*
    Instance class   : LineGraph
    Instance name    : line-cycleGraph
    Graph Order      : 5
    Graph Size       : 5
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'graph', 'valuationDomain', 'vertices',
			'order', 'edges', 'size', 'gamma']
   >>> lg.showShort()
    *---- short description of the graph ----*
    Name             : 'line-cycleGraph'
    Vertices         :  [frozenset({'v1', 'v2'}), frozenset({'v1', 'v5'}), frozenset({'v2', 'v3'}),
			 frozenset({'v3', 'v4'}), frozenset({'v4', 'v5'})]
    Valuation domain :  {'min': Decimal('-1'), 'med': Decimal('0'), 'max': Decimal('1')}
    Gamma function   : 
    frozenset({'v1', 'v2'}) -> [frozenset({'v2', 'v3'}), frozenset({'v1', 'v5'})]
    frozenset({'v1', 'v5'}) -> [frozenset({'v1', 'v2'}), frozenset({'v4', 'v5'})]
    frozenset({'v2', 'v3'}) -> [frozenset({'v1', 'v2'}), frozenset({'v3', 'v4'})]
    frozenset({'v3', 'v4'}) -> [frozenset({'v2', 'v3'}), frozenset({'v4', 'v5'})]
    frozenset({'v4', 'v5'}) -> [frozenset({'v4', 'v3'}), frozenset({'v1', 'v5'})]
    degrees      :  [0, 1, 2, 3, 4]
    distribution :  [0, 0, 5, 0, 0]
    nbh depths   :  [0, 1, 2, 3, 4, 'inf.']
    distribution :  [0, 0, 5, 0, 0, 0]

Iterated line graph constructions are usually expanding, except for *chordless cycles*, where the same cycle is repeated, and for *non-closed paths*, where iterated line graphs progressively reduce one by one the number of vertices and edges and become eventually an empty graph.

Notice that the MISs in the line graph provide **maximal matchings** - *maximal sets of independent edges* - of the original graph.

.. code-block:: pycon
   :linenos:

   >>> c8 = CycleGraph(order=8)
   >>> lc8 = LineGraph(c8)
   >>> lc8.showMIS()
    *---  Maximal Independent Sets ---*
    [frozenset({'v3', 'v4'}), frozenset({'v5', 'v6'}), frozenset({'v1', 'v8'})]
    [frozenset({'v2', 'v3'}), frozenset({'v5', 'v6'}), frozenset({'v1', 'v8'})]
    [frozenset({'v8', 'v7'}), frozenset({'v2', 'v3'}), frozenset({'v5', 'v6'})]
    [frozenset({'v8', 'v7'}), frozenset({'v2', 'v3'}), frozenset({'v4', 'v5'})]
    [frozenset({'v7', 'v6'}), frozenset({'v3', 'v4'}), frozenset({'v1', 'v8'})]
    [frozenset({'v2', 'v1'}), frozenset({'v8', 'v7'}), frozenset({'v4', 'v5'})]
    [frozenset({'v2', 'v1'}), frozenset({'v7', 'v6'}), frozenset({'v4', 'v5'})]
    [frozenset({'v2', 'v1'}), frozenset({'v7', 'v6'}), frozenset({'v3', 'v4'})]
    [frozenset({'v7', 'v6'}), frozenset({'v2', 'v3'}), frozenset({'v1', 'v8'}),
     frozenset({'v4', 'v5'})]
    [frozenset({'v2', 'v1'}), frozenset({'v8', 'v7'}), frozenset({'v3', 'v4'}),
     frozenset({'v5', 'v6'})]
    number of solutions:  10
    cardinality distribution
    card.:  [0, 1, 2, 3, 4, 5, 6, 7, 8]
    freq.:  [0, 0, 0, 8, 2, 0, 0, 0, 0]
    execution time: 0.00029 sec.

The two last MISs of cardinality 4 (see Lines 13-16 above) give **isomorphic perfect maximum matchings** of the 8-cycle graph. Every vertex of the cycle is adjacent to a matching edge. Odd cycle graphs do not admit any perfect matching.

.. code-block:: pycon
   :linenos:

   >>> maxMatching = c8.computeMaximumMatching()
   >>> c8.exportGraphViz(fileName='maxMatchingcycleGraph',
   ...   		      matching=maxMatching)
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to maxMatchingcyleGraph.dot
     Matching:  {frozenset({'v1', 'v2'}), frozenset({'v5', 'v6'}),
                 frozenset({'v3', 'v4'}), frozenset({'v7', 'v8'}) }
     circo -Tpng maxMatchingcyleGraph.dot -o maxMatchingcyleGraph.png

.. figure:: maxMatchingcycleGraph.png
    :alt: maximum matching colored c8
    :width: 300 px
    :align: center

    A perfect maximum matching of the 8-cycle graph	    
	    
Grids and the Ising model
`````````````````````````

Special classes of graphs, like *n* x *m* **rectangular** or **triangular grids** (:py:class:`~graphs.GridGraph` and :py:class:`~graphs.IsingModel`) are available in the :py:mod:`graphs` module. For instance, we may use a Gibbs sampler again for simulating an **Ising Model** on such a grid.

.. code-block:: pycon
   :linenos:

   >>> from graphs import GridGraph, IsingModel
   >>> g = GridGraph(n=15,m=15)
   >>> g.showShort()
    *----- show short --------------*
    Grid graph    :  grid-6-6
    n             :  6
    m             :  6
    order         :  36
   >>> im = IsingModel(g,beta=0.3,nSim=100000,Debug=False)
    Running a Gibbs Sampler for 100000 step !
   >>> im.exportGraphViz(colors=['lightblue','lightcoral'])
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to grid-15-15-ising.dot
    fdp -Tpng grid-15-15-ising.dot -o grid-15-15-ising.png

.. figure:: grid-15-15-ising.png
   :width: 600 px
   :align: center

   Ising model of the 15x15 grid graph	   

Simulating Metropolis random walks
``````````````````````````````````

Finally, we provide the :py:class:`~graphs.MetropolisChain` class, a specialization of the :py:class:`~graphs.Graph` class, for implementing a generic **Metropolis MCMC** (Monte Carlo Markov Chain) sampler for simulating random walks on a given graph following a given probability *probs* = {‘v1’: x, ‘v2’: y, ...} for visiting each vertex (see Lines 14-22).

.. code-block:: pycon
   :linenos:

   >>> from graphs import MetropolisChain
   >>> g = Graph(numberOfVertices=5,edgeProbability=0.5)
   >>> g.showShort()
    *---- short description of the graph ----*
    Name             : 'randomGraph'
    Vertices         :  ['v1', 'v2', 'v3', 'v4', 'v5']
    Valuation domain :  {'max': 1, 'med': 0, 'min': -1}
    Gamma function   :
    v1 -> ['v2', 'v3', 'v4']
    v2 -> ['v1', 'v4']
    v3 -> ['v5', 'v1']
    v4 -> ['v2', 'v5', 'v1']
    v5 -> ['v3', 'v4']

.. code-block:: pycon
   :linenos:

   >>> probs = {}  # initialize a potential stationary probability vector 
   >>> n = g.order # for instance: probs[v_i] = n-i/Sum(1:n) for i in 1:n
   >>> i = 0
   >>> verticesList = [x for x in g.vertices]
   >>> verticesList.sort()
   >>> for v in verticesList:
   ...     probs[v] = (n - i)/(n*(n+1)/2)
   ...     i += 1

The :py:meth:`~graphs.MetropolisChain.checkSampling` method (see Line 23) generates a random walk of *nSim=30000* steps on the given graph and records by the way the observed relative frequency with which each vertex is passed by.


.. code-block:: pycon
   :linenos:

   >>> met = MetropolisChain(g,probs)
   >>> frequency = met.checkSampling(verticesList[0],nSim=30000)
   >>> for v in verticesList:
   ...     print(v,probs[v],frequency[v])
   
    v1 0.3333 0.3343
    v2 0.2666 0.2680
    v3 0.2    0.2030
    v4 0.1333 0.1311
    v5 0.0666 0.0635


In this example, the stationary transition probability distribution, shown by the :py:meth:`~graphs.MetropolisChain.showTransitionMatrix` method above (see below), is quite adequately simulated.

.. code-block:: pycon
   :linenos:

   >>> met.showTransitionMatrix()
    * ---- Transition Matrix -----
      Pij  | 'v1'    'v2'    'v3'    'v4'    'v5'
      -----|-------------------------------------
      'v1' |  0.23   0.33    0.30    0.13    0.00
      'v2' |  0.42   0.42    0.00    0.17    0.00
      'v3' |  0.50   0.00    0.33    0.00    0.17
      'v4' |  0.33   0.33    0.00    0.08    0.25
      'v5' |  0.00   0.00    0.50    0.50    0.00

For more technical information and more code examples, look into the technical documentation of the :ref:`graphs module <graphs-label>`. For the readers interested in algorithmic applications of Markov Chains we may recommend consulting O. Häggström's 2002 book: [FMCAA]_.

Back to :ref:`Content Table <Tutorial-label>`  

----------------

.. _IsomorphicMIS-Tutorial-label:

Computing the non isomorphic MISs of the 12-cycle graph
-------------------------------------------------------

.. contents:: 
	:depth: 1
	:local:

Introduction
````````````

Following the public success of our common 2008 publication with Jean-Luc Marichal [ISOMIS-08]_ , we present in this tutorial an example Python session for computing the **non isomorphic maximal independent sets** (MISs) from the 12-cycle graph, i.e. a :py:class:`~digraphs.CirculantDigraph` class instance of order 12 and symmetric circulants 1 and -1.

.. code-block:: pycon
   :linenos:

   >>> from digraphs import CirculantDigraph
   >>> c12 = CirculantDigraph(order=12,circulants=[1,-1])
   >>> c12 # 12-cycle digraph instance
    *------- Digraph instance description ------*
    Instance class   : CirculantDigraph
    Instance name    : c12
    Digraph Order    : 12
    Digraph Size     : 24
    Valuation domain : [-1.0, 1.0]
    Determinateness  : 100.000
    Attributes       : ['name', 'order', 'circulants', 'actions',
			'valuationdomain', 'relation', 'gamma',
			'notGamma']

Such *n*-cycle graphs are also provided as undirected graph instances by the :py:class:`~graphs.CycleGraph` class.

.. code-block:: pycon
   :linenos:

   >>> from graphs import CycleGraph
   >>> cg12 = CycleGraph(order=12)
   >>> cg12
    *------- Graph instance description ------*
    Instance class   : CycleGraph
    Instance name    : cycleGraph
    Graph Order      : 12
    Graph Size       : 12
    Valuation domain : [-1.0, 1.0]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
			'edges', 'size', 'gamma']
   >>> cg12.exportGraphViz('cg12')

.. figure:: cg12.png
   :width: 400 px
   :align: center
   :alt: The 12-cycle graph

   The 12-cycle graph	 

Computing the maximal independent sets (MISs)
`````````````````````````````````````````````

A non isomorphic MIS corresponds in fact to a set of isomorphic MISs, i.e. an orbit of MISs under the automorphism group of the 12-cycle graph. We are now first computing all maximal independent sets that are detectable in the 12-cycle digraph with the :py:func:`~digraphs.Digraph.showMIS` method.

.. code-block:: pycon
   :linenos:

   >>> c12.showMIS(withListing=False)
      *---  Maximal independent choices ---*
      number of solutions:  29
      cardinality distribution
      card.:  [0, 1, 2, 3, 4,  5,  6, 7, 8, 9, 10, 11, 12]
      freq.:  [0, 0, 0, 0, 3, 24,  2, 0, 0, 0,  0,  0,  0]
      Results in c12.misset

In the 12-cycle graph, we observe 29 labelled MISs: -- 3 of cardinality 4, 24 of cardinality 5, and 2  of cardinality 6. In case of n-cycle graphs with *n* > 20, as the cardinality of the MISs becomes big, it is preferable to use the shell *perrinMIS* command compiled from C and installed [3]_  along with all the Digraphs3 python modules for computing the set of MISs observed in the graph.

.. code-block:: bash
   :linenos:

    ...$ echo 12 | /usr/local/bin/perrinMIS
    # -------------------------------------- #
    # Generating MIS set of Cn with the      #
    # Perrin sequence algorithm.             #
    # Temporary files used.                  #
    # even versus odd order optimised.       #
    # RB December 2006                       #
    # Current revision Dec 2018              #
    # -------------------------------------- #
    Input cycle order ? <-- 12
    mis 1 : 100100100100
    mis 2 : 010010010010
    mis 3 : 001001001001
    ...
    ...
    ...
    mis 27 : 001001010101
    mis 28 : 101010101010
    mis 29 : 010101010101
    Cardinalities:
    0 : 0
    1 : 0
    2 : 0
    3 : 0
    4 : 3
    5 : 24
    6 : 2
    7 : 0
    8 : 0
    9 : 0
    10 : 0
    11 : 0
    12 : 0
    Total: 29
    execution time: 0 sec. and 2 millisec.

Reading in the result of the *perrinMIS* shell command, stored in a file called by default 'curd.dat', may be operated with the :py:func:`~digraphs.Digraph.readPerrinMisset` method.

.. code-block:: pycon
   :linenos:

   >>> c12.readPerrinMisset(file='curd.dat')
   >>> c12.misset
    {frozenset({'5', '7', '10', '1', '3'}),
     frozenset({'9', '11', '5', '2', '7'}),
     frozenset({'7', '2', '4', '10', '12'}),
     ...
     ...
     ...
     frozenset({'8', '4', '10', '1', '6'}),
     frozenset({'11', '4', '1', '9', '6'}),
     frozenset({'8', '2', '4', '10', '12', '6'})
    }

Computing the automorphism group
````````````````````````````````

For computing the corresponding non isomorphic MISs, we actually need the automorphism group of the c12-cycle graph. The :py:class:`~digraphs.Digraph` class therefore provides the :py:func:`~digraphs.Digraph.automorphismGenerators` method which adds automorphism group generators to a :py:class:`~digraphs.Digraph` class instance with the help of the external shell *dreadnaut* command from the **nauty** software package [2]_.

.. code-block:: pycon
   :linenos:

   >>> c12.automorphismGenerators()
      ...
      Permutations
      {'1': '1', '2': '12', '3': '11', '4': '10', '5': 
       '9', '6': '8', '7': '7', '8': '6', '9': '5', '10': 
       '4', '11': '3', '12': '2'}
      {'1': '2', '2': '1', '3': '12', '4': '11', '5': '10', 
       '6': '9', '7': '8', '8': '7', '9': '6', '10': '5', 
       '11': '4', '12': '3'}
   >>> print('grpsize = ', c12.automorphismGroupSize)
      grpsize = 24

The 12-cycle graph automorphism group is generated with both the permutations above and has group size 24.

Computing the isomorphic MISs
`````````````````````````````

The command :py:func:`~digraphs.Digraph.showOrbits` renders now the labelled representatives of each of the four orbits of isomorphic MISs observed in the 12-cycle graph (see Lines 7-10).

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 7-10,12-13

   >>> c12.showOrbits(c12.misset,withListing=False)
      ...
      *---- Global result ----
      Number of MIS:  29
      Number of orbits :  4
      Labelled representatives and cardinality:
      1: ['2','4','6','8','10','12'], 2
      2: ['2','5','8','11'], 3
      3: ['2','4','6','9','11'], 12
      4: ['1','4','7','9','11'], 12
      Symmetry vector
      stabilizer size: [1, 2, 3, ..., 8, 9, ..., 12, 13, ...]
      frequency      : [0, 2, 0, ..., 1, 0, ...,  1,  0, ...]

The corresponding group stabilizers' sizes and frequencies -- orbit 1 with 6 symmetry axes, orbit 2 with 4 symmetry axes, and orbits 3 and 4 both with one symmetry axis (see Lines 12-13), are illustrated in the corresponding unlabelled graphs of :numref:`MISc12` below.

.. figure:: c12.png
    :name: MISc12
    :width: 400 px
    :align: center
    :alt: The 4 non isomorphic MIS of the 12-cycle graph

    The symmetry axes of the four non isomorphic MISs of the 12-cycle graph

The non isomorphic MISs in the 12-cycle graph represent in fact all the ways one may write the number 12 as the circular sum of '2's and '3's without distinguishing opposite directions of writing. The first orbit corresponds to writing six times a '2'; the second orbit corresponds to writing four times a '3'. The third and fourth orbit correspond to writing two times a '3' and three times a '2'. There are two non isomorphic ways to do this latter circular sum. Either separating the '3's by one and two '2's, or by zero and three '2's (see Bisdorff & Marichal [ISOMIS-08]_ ).

Back to :ref:`Content Table <Tutorial-label>`

--------------


.. _Permutation-Tutorial-label:

About comparability, split, interval and permutation graphs
-----------------------------------------------------------

.. contents:: 
	:depth: 1
	:local:


A multiply *perfect* graph
``````````````````````````

A graph *g* is called:

    * *Berge* or **perfect**  when *g* and its dual *-g* both don’t contain any chordless odd cycles of length greater than 3 ([BER-1963]_, [CHU-2006]_),
    * **Triangulated** when *g* does not contain any chordless cycle of length 4 and more.

Following Martin Golumbic (see [GOL-2004]_ p. 149), we call a given graph *g* :

    * **Comparability graph** when *g*  is *transitively orientable*;
    * **Interval graph** when *g* is *triangulated* and its dual *-g* is a *comparability* graph;
    * **Permutation graph** when *g* and its dual *-g* are both *comparability* graphs;
    * **Split graph** when *g* and its dual *-g* are both *triangulated* graphs.

All these four kinds of graphs are in fact *perfect* graphs. To illustrate these graph classes, we generate from 8 intervals, randomly chosen in the default integer range [0,10], a :py:class:`~graphs.RandomIntervalIntersectionsGraph` instance *g* (see :numref:`multiplyPerfectGraph` Line 2 below). 

.. code-block:: pycon
   :name: multiplyPerfectGraph
   :caption: A multiply perfect random interval intersection graph
   :linenos:
   :emphasize-lines: 2

   >>> from graphs import RandomIntervalIntersectionsGraph
   >>> g = RandomIntervalIntersectionsGraph(order=8,seed=100)
   >>> g
    *------- Graph instance description ------*
    Instance class   : RandomIntervalIntersectionsGraph
    Instance name    : randIntervalIntersections
    Seed             : 100
    Graph Order      : 8
    Graph Size       : 23
    Valuation domain : [-1.0; 1.0]
    Attributes       : ['seed', 'name', 'order', 'intervals',
			'vertices', 'valuationDomain',
			'edges', 'size', 'gamma']
    >>> print(g.intervals)
    [(2, 7), (2, 7), (5, 6), (6, 8), (1, 8), (1, 1), (4, 7), (0, 10)]

With seed = 100, we obtain here an *interval* graph, in fact a *perfect* graph *g*, which is **conjointly** a *triangulated*, a *comparability*, a *split* and a *permutation* graph (see :numref:`testingPerfectGraph` Lines 6,10,14 ).

.. code-block:: pycon
   :name: testingPerfectGraph
   :caption: testing perfect graph categories
   :linenos:
   :emphasize-lines: 6,10,14

   >>> g.isPerfectGraph(Comments=True)
    Graph randIntervalIntersections is perfect !
   >>> g.isIntervalGraph(Comments=True)
    Graph 'randIntervalIntersections' is triangulated.
    Graph 'dual_randIntervalIntersections' is transitively orientable.
    => Graph 'randIntervalIntersections' is an interval graph.
   >>> g.isSplitGraph(Comments=True)
    Graph 'randIntervalIntersections' is triangulated.
    Graph 'dual_randIntervalIntersections' is triangulated.
    => Graph 'randIntervalIntersections' is a split graph.
   >>> g.isPermutationGraph(Comments=True)
    Graph 'randIntervalIntersections' is transitively orientable.
    Graph 'dual_randIntervalIntersections' is transitively orientable.
    => Graph 'randIntervalIntersections' is a permutation graph.
   >>> print(g.computePermutation())
    ['v5', 'v6', 'v4', 'v2', 'v1', 'v3', 'v7', 'v8']
    ['v8', 'v6', 'v1', 'v2', 'v3', 'v4', 'v7', 'v5']
    [8, 2, 6, 5, 7, 4, 3, 1]
   >>> g.exportGraphViz('randomSplitGraph')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to randomSplitGraph.dot
    fdp -Tpng randomSplitGraph.dot -o randomSplitGraph.png

.. Figure:: randomSplitGraph.png
    :name: randomSplitGraph
    :alt: Random split graph
    :width: 350 px
    :align: center

    A conjointly triangulated, comparability, interval, permutation and split graph

In :numref:`randomSplitGraph` we may readily recognize the essential characteristic of **split graphs**, namely being always splitable into two disjoint sub-graphs: an *independent choice* {*v6*} and a *clique* {*v1*, *v2*, *v3*, *v4*, *v5*, *v7*, *v8*}; which explains their name.

Notice however that the four properties:

    #. *g* is a *comparability* graph;
    #. *g* is a *cocomparability* graph, i.e. *-g* is a *comparability* graph;
    #. *g* is a *triangulated* graph;
    #. *g* is a *cotriangulated* graph, i.e. *-g* is a *comparability* graph;

are *independent* of one another (see [GOL-2004]_ p. 275).


Who is the liar ?
`````````````````

*Claude Berge*'s famous mystery story (see [GOL-2004]_ p.20) may well illustrate the importance of being an **interval graph**.

Suppose that the file 'berge.py' [18]_ contains the following :py:class:`~graphs.Graph` instance data::

    vertices = {
    'A': {'name': 'Abe', 'shortName': 'A'},
    'B': {'name': 'Burt', 'shortName': 'B'},
    'C': {'name': 'Charlotte', 'shortName': 'C'},
    'D': {'name': 'Desmond', 'shortName': 'D'},
    'E': {'name': 'Eddie', 'shortName': 'E'},
    'I': {'name': 'Ida', 'shortName': 'I'},
    }
    valuationDomain = {'min':-1,'med':0,'max':1}
    edges = {
    frozenset(['A','B']) : 1, 
    frozenset(['A','C']) : -1, 
    frozenset(['A','D']) : 1, 
    frozenset(['A','E']) : 1, 
    frozenset(['A','I']) : -1, 
    frozenset(['B','C']) : -1, 
    frozenset(['B','D']) : -1, 
    frozenset(['B','E']) : 1, 
    frozenset(['B','I']) : 1, 
    frozenset(['C','D']) : 1, 
    frozenset(['C','E']) : 1, 
    frozenset(['C','I']) : 1, 
    frozenset(['D','E']) : -1, 
    frozenset(['D','I']) : 1, 
    frozenset(['E','I']) : 1, 
    }

Six professors (labeled *A*, *B*, *C*, *D*, *E* and *I*) had been to the library on the day that a rare document was stolen. Each entered once, stayed for some time, and then left. If two professors were in the library at the same time, then at least one of them saw the other. Detectives questioned the professors and gathered the testimonies that *A* saw *B* and *E*; *B* saw *A* and *I*; *C* saw *D* and *I*; *D* saw *A* and *I*; *E* saw *B* and *I*; and *I* saw *C* and *E*. This data is gathered in the previous file, where each positive edge :math:`\{x,y\}` models the testimony that, either *x* saw *y*, or *y* saw *x*.

.. code-block:: pycon
   :linenos:

   >>> from graphs import Graph
   >>> g = Graph('berge')
   >>> g.showShort()
    *---- short description of the graph ----*
    Name             : 'berge'
    Vertices         :  ['A', 'B', 'C', 'D', 'E', 'I']
    Valuation domain :  {'min': -1, 'med': 0, 'max': 1}
    Gamma function   : 
    A -> ['D', 'B', 'E']
    B -> ['E', 'I', 'A']
    C -> ['E', 'D', 'I']
    D -> ['C', 'I', 'A']
    E -> ['C', 'B', 'I', 'A']
    I -> ['C', 'E', 'B', 'D']
   >>> g.exportGraphViz('berge1')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to berge1.dot
    fdp -Tpng berge1.dot -o berge1.png

.. figure:: berge1.png
   :width: 400 px
   :align: center

   Graph representation of the testimonies of the professors	   

From graph theory we know that time interval intersections graphs must in fact be interval graphs, i.e. *triangulated* and *co-comparative* graphs. The testimonies graph should therefore not contain any chordless cycle of four and more vertices. Now, the presence or not of such chordless cycles in the testimonies graph may be checked as follows.

.. code-block:: pycon
   :linenos:

   >>> g.computeChordlessCycles()
    Chordless cycle certificate -->>>  ['D', 'C', 'E', 'A', 'D']
    Chordless cycle certificate -->>>  ['D', 'I', 'E', 'A', 'D']
    Chordless cycle certificate -->>>  ['D', 'I', 'B', 'A', 'D']
    [(['D', 'C', 'E', 'A', 'D'], frozenset({'C', 'D', 'E', 'A'})),
    (['D', 'I', 'E', 'A', 'D'], frozenset({'D', 'E', 'I', 'A'})), 
    (['D', 'I', 'B', 'A', 'D'], frozenset({'D', 'B', 'I', 'A'}))]

We see three intersection cycles of length 4, which is impossible to occur on the linear time line. Obviously one professor lied!

And it is *D* ; if we put to doubt his testimony that he saw *A* (see Line 1 below), we obtain indeed a *triangulated* graph instance whose dual is a *comparability* graph.

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 1,15-17

   >>> g.setEdgeValue( ('D','A'), 0)
   >>> g.showShort()
    *---- short description of the graph ----*
    Name             : 'berge'
    Vertices         :  ['A', 'B', 'C', 'D', 'E', 'I']
    Valuation domain :  {'med': 0, 'min': -1, 'max': 1}
    Gamma function   : 
    A -> ['B', 'E']
    B -> ['A', 'I', 'E']
    C -> ['I', 'E', 'D']
    D -> ['I', 'C']
    E -> ['A', 'I', 'B', 'C']
    I -> ['B', 'E', 'D', 'C']
   >>> g.isIntervalGraph(Comments=True)
    Graph 'berge' is triangulated.
    Graph 'dual_berge' is transitively orientable.
    => Graph 'berge' is an interval graph.
   >>> g.exportGraphViz('berge2')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to berge2.dot
    fdp -Tpng berge2.dot -o berge2.png

.. figure:: berge2.png
   :width: 400 px
   :align: center

   The triangulated testimonies graph	   

Generating permutation graphs
`````````````````````````````

A graph is called a **permutation** or *inversion* graph if there exists a permutation of its list of vertices such that the graph is isomorphic to the inversions operated by the permutation in this list (see [GOL-2004]_ Chapter 7, pp 157-170). This kind is also part of the class of perfect graphs.

.. code-block:: pycon
   :linenos:

   >>> from graphs import PermutationGraph
   >>> g = PermutationGraph(permutation = [4, 3, 6, 1, 5, 2])
   >>> g
    *------- Graph instance description ------*
    Instance class   : PermutationGraph
    Instance name    : permutationGraph
    Graph Order      : 6
    Permutation      : [4, 3, 6, 1, 5, 2]
    Graph Size       : 9
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'vertices', 'order', 'permutation',
			'valuationDomain', 'edges', 'size', 'gamma']
   >>> g.isPerfectGraph()
    True
   >>> g.exportGraphViz()
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to permutationGraph.dot
    fdp -Tpng permutationGraph.dot -o permutationGraph.png

.. figure:: permutationGraph.png
    :alt: Default permutation graph
    :width: 300 px
    :align: center

    The default permutation graph

By using color sorting queues, the minimal vertex coloring for a permutation graph is computable in :math:`O\big(n log(n)\big)` (see [GOL-2004]_).

.. code-block:: pycon
   :linenos:

   >>> g.computeMinimalVertexColoring(Comments=True)
    vertex 1: lightcoral
    vertex 2: lightcoral
    vertex 3: lightblue
    vertex 4: gold
    vertex 5: lightblue
    vertex 6: gold
   >>> g.exportGraphViz(fileName='coloredPermutationGraph',
   ...                  WithVertexColoring=True)
    *---- exporting a dot file for GraphViz tools ---------*
     Exporting to coloredPermutationGraph.dot
     fdp -Tpng coloredPermutationGraph.dot -o coloredPermutationGraph.png

.. figure:: coloredPermutationGraph.png
    :alt: minimal vertex coloring
    :width: 300 px
    :align: center
	    
    Minimal vertex coloring of the permutation graph

The correspondingly colored **matching diagram** of the nine **inversions** -the actual *edges* of the permutation graph-, which are induced by the given permutation [4, 3, 6, 1, 5, 2], may as well be drawn with the graphviz *neato* layout and explicitly positioned horizontal lists of vertices (see :numref:`perm_permutationGraph`).

.. code-block:: pycon
   :linenos:

   >>> g.exportPermutationGraphViz(WithEdgeColoring=True)
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to perm_permutationGraph.dot
    neato -n -Tpng perm_permutationGraph.dot -o perm_permutationGraph.png

.. figure:: perm_permutationGraph.png
    :name: perm_permutationGraph
    :alt: The inversions of the permutation [4, 3, 6, 1, 5, 2]
    :width: 400 px
    :align: center

    Colored matching diagram of the permutation [4, 3, 6, 1, 5, 2]

As mentioned before, a permutation graph and its dual are **transitively orientable**. The :py:func:`~graphs.PermutationGraph.transitiveOrientation` method constructs from a given permutation graph a digraph where each edge of the permutation graph is converted into an arc oriented in increasing alphabetic order of the adjacent vertices' keys (see [GOL-2004]_). This orientation of the edges of a permutation graph is always transitive and delivers a *transitive ordering* of the vertices.
    
.. code-block:: pycon
   :linenos:

   >>> dg = g.transitiveOrientation()
   >>> dg
    *------- Digraph instance description ------*
    Instance class   : TransitiveDigraph
    Instance name    : oriented_permutationGraph
    Digraph Order      : 6
    Digraph Size       : 9
    Valuation domain : [-1.00; 1.00]
    Determinateness  : 100.000
    Attributes       : ['name', 'order', 'actions', 'valuationdomain',
			'relation', 'gamma', 'notGamma', 'size']
   >>> print('Transitivity degree: %.3f' % dg.computeTransitivityDegree() ) 
    Transitivity degree: 1.000
   >>> dg.exportGraphViz()
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to oriented_permutationGraph.dot
    0 subgraph { rank = same; 1; 2; }
    1 subgraph { rank = same; 5; 3; }
    2 subgraph { rank = same; 4; 6; }
    dot -Grankdir=TB -Tpng oriented_permutationGraph.dot -o oriented_permutationGraph.png

.. figure:: oriented_permutationGraph.png
    :alt: Hasse diagram of the orientationofof a permutation graph
    :width: 200 px
    :align: center
	    
    Hasse diagram of the transitive orientation of the permutation graph

The dual of a permutation graph is *again* a permutation graph and as such also transitively orientable.

.. code-block:: pycon
   :linenos:

   >>> dgd = (-g).transitiveOrientation()
   >>> print('Dual transitivity degree: %.3f' %\
   ...            dgd.computeTransitivityDegree() )
   
    Dual transitivity degree: 1.000

Recognizing permutation graphs
``````````````````````````````

Now, a given graph *g* is a **permutation** graph **if and only if** both *g* **and** *-g* are *transitively orientable*. This  property gives a polynomial test procedure (in :math:`O(n^3)` due to the transitivity check) for recognizing permutation graphs.

Let us consider, for instance, the following random graph of *order* 8 generated with an *edge probability* of 40% and a *random seed* equal to 4335.

.. code-block:: pycon
   :linenos:

   >>> from graphs import RandomGraph
   >>> g = RandomGraph(order=8,edgeProbability=0.4,seed=4335)
   >>> g
    *------- Graph instance description ------*
    Instance class   : RandomGraph
    Instance name    : randomGraph
    Seed             : 4335
    Edge probability : 0.4
    Graph Order      : 8
    Graph Size       : 10
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
                        'seed', 'edges', 'size',
			'gamma', 'edgeProbability']
   >>> g.isPerfectGraph()
    True
   >>> g.exportGraphViz()
		    
.. Figure:: randomGraph4335.png
    :name: randomGraph4335
    :alt: Random graph
    :width: 400 px
    :align: center

    Random graph of order 8 generated with edge probability 0.4

If the random perfect graph instance *g* (see :numref:`randomGraph4335`) is indeed a permutation graph, *g* and its dual *-g* should be *transitively orientable*, i.e. **comparability graphs** (see [GOL-2004]_). With the :py:func:`~graphs.Graph.isComparabilityGraph` test, we may easily check this fact. This method proceeds indeed by trying to construct a transitive neighbourhood decomposition of a given graph instance and, if successful, stores the resulting edge orientations into a *self.edgeOrientations* attribute (see [GOL-2004]_ p.129-132).

.. code-block:: pycon
   :linenos:

   >>> if g.isComparabilityGraph():
   ...     print(g.edgeOrientations)
   
    {('v1', 'v1'): 0, ('v1', 'v2'): 1, ('v2', 'v1'): -1, ('v1', 'v3'): 1,
     ('v3', 'v1'): -1, ('v1', 'v4'): 1, ('v4', 'v1'): -1, ('v1', 'v5'): 0,
     ('v5', 'v1'): 0, ('v1', 'v6'): 1, ('v6', 'v1'): -1, ('v1', 'v7'): 0,
     ('v7', 'v1'): 0, ('v1', 'v8'): 1, ('v8', 'v1'): -1, ('v2', 'v2'): 0,
     ('v2', 'v3'): 0, ('v3', 'v2'): 0, ('v2', 'v4'): 0, ('v4', 'v2'): 0,
     ('v2', 'v5'): 0, ('v5', 'v2'): 0, ('v2', 'v6'): 0, ('v6', 'v2'): 0,
     ('v2', 'v7'): 0, ('v7', 'v2'): 0, ('v2', 'v8'): 0, ('v8', 'v2'): 0,
     ('v3', 'v3'): 0, ('v3', 'v4'): 0, ('v4', 'v3'): 0, ('v3', 'v5'): 0,
     ('v5', 'v3'): 0, ('v3', 'v6'): 0, ('v6', 'v3'): 0, ('v3', 'v7'): 0,
     ('v7', 'v3'): 0, ('v3', 'v8'): 0, ('v8', 'v3'): 0, ('v4', 'v4'): 0,
     ('v4', 'v5'): 0, ('v5', 'v4'): 0, ('v4', 'v6'): 0, ('v6', 'v4'): 0,
     ('v4', 'v7'): 0, ('v7', 'v4'): 0, ('v4', 'v8'): 0, ('v8', 'v4'): 0,
     ('v5', 'v5'): 0, ('v5', 'v6'): 1, ('v6', 'v5'): -1, ('v5', 'v7'): 1,
     ('v7', 'v5'): -1, ('v5', 'v8'): 1, ('v8', 'v5'): -1, ('v6', 'v6'): 0,
     ('v6', 'v7'): 0, ('v7', 'v6'): 0, ('v6', 'v8'): 1, ('v8', 'v6'): -1,
     ('v7', 'v7'): 0, ('v7', 'v8'): 1, ('v8', 'v7'): -1, ('v8', 'v8'): 0}

.. Figure:: transOrientGraph.png
    :name: transOrientGraph
    :alt: transitive orientation of a graph
    :width: 400 px
    :align: center
	    
    Transitive neighbourhoods of the graph *g*

The resulting orientation of the edges of *g* (see :numref:`transOrientGraph`) is indeed transitive. The same procedure applied to the dual graph *gd = -g* gives a transitive orientation to the edges of *-g*.

.. code-block:: pycon
   :linenos:

   >>> gd = -g
   >>> if gd.isComparabilityGraph():
   ...     print(gd.edgeOrientations)
   
    {('v1', 'v1'): 0, ('v1', 'v2'): 0, ('v2', 'v1'): 0, ('v1', 'v3'): 0,
     ('v3', 'v1'): 0, ('v1', 'v4'): 0, ('v4', 'v1'): 0, ('v1', 'v5'): 1,
     ('v5', 'v1'): -1, ('v1', 'v6'): 0, ('v6', 'v1'): 0, ('v1', 'v7'): 1,
     ('v7', 'v1'): -1, ('v1', 'v8'): 0, ('v8', 'v1'): 0, ('v2', 'v2'): 0,
     ('v2', 'v3'): -2, ('v3', 'v2'): 2, ('v2', 'v4'): -3, ('v4', 'v2'): 3,
     ('v2', 'v5'): 1, ('v5', 'v2'): -1, ('v2', 'v6'): 1, ('v6', 'v2'): -1,
     ('v2', 'v7'): 1, ('v7', 'v2'): -1, ('v2', 'v8'): 1, ('v8', 'v2'): -1,
     ('v3', 'v3'): 0, ('v3', 'v4'): -3, ('v4', 'v3'): 3, ('v3', 'v5'): 1,
     ('v5', 'v3'): -1, ('v3', 'v6'): 1, ('v6', 'v3'): -1, ('v3', 'v7'): 1,
     ('v7', 'v3'): -1, ('v3', 'v8'): 1, ('v8', 'v3'): -1, ('v4', 'v4'): 0,
     ('v4', 'v5'): 1, ('v5', 'v4'): -1, ('v4', 'v6'): 1, ('v6', 'v4'): -1,
     ('v4', 'v7'): 1, ('v7', 'v4'): -1, ('v4', 'v8'): 1, ('v8', 'v4'): -1,
     ('v5', 'v5'): 0, ('v5', 'v6'): 0, ('v6', 'v5'): 0, ('v5', 'v7'): 0,
     ('v7', 'v5'): 0, ('v5', 'v8'): 0, ('v8', 'v5'): 0, ('v6', 'v6'): 0,
     ('v6', 'v7'): 1, ('v7', 'v6'): -1, ('v6', 'v8'): 0, ('v8', 'v6'): 0,
     ('v7', 'v7'): 0, ('v7', 'v8'): 0, ('v8', 'v7'): 0, ('v8', 'v8'): 0}

.. Figure:: transOrientDualGraph.png
    :name: transOrientDualGraph
    :alt: transitive orientation of the dual graph
    :width: 400 px
    :align: center
	    
    Transitive neighbourhoods of the dual graph *-g*
 
It is worthwhile noticing that the orientation of *g* is achieved with a *single neighbourhood* decomposition, covering all the vertices. Whereas, the orientation of the dual *-g* needs a decomposition into *three subsequent neighbourhoods* marked in black, red and blue (see :numref:`transOrientDualGraph`).

Let us recheck these facts by explicitly constructing transitively oriented digraph instances with the :py:func:`~graphs.Graph.computeTransitivelyOrientedDigraph` method. 

.. code-block:: pycon
   :linenos:
   :emphasize-lines: 1,4

   >>> og = g.computeTransitivelyOrientedDigraph(PartiallyDetermined=True)
   >>> print('Transitivity degree: %.3f' % (og.transitivityDegree)) 
    Transitivity degree: 1.000
   >>> ogd = (-g).computeTransitivelyOrientedDigraph(PartiallyDetermined=True)
   >>> print('Transitivity degree: %.3f' % (ogd.transitivityDegree)) 
    Transitivity degree: 1.000

The *PartiallyDetermined=True* flag (see Lines 1 and 4) is required here in order to orient *only* the actual edges of the graphs. Relations between vertices not linked by an edge will be put to the *indeterminate* characteristic value 0. This will allow us to compute, later on, convenient *disjunctive digraph fusions*.

As both graphs are indeed *transitively orientable* (see Lines 3 and 6 above), we may conclude that the given random graph *g* is actually a *permutation graph* instance. Yet, we still need to find now its corresponding *permutation*. We therefore implement a recipe given by Martin Golumbic [GOL-2004]_ p.159.

We will first **fuse** both *og* and *ogd* orientations above with an **epistemic disjunction** (see the :py:func:`~digraphsTools.omax` operator), hence, the partially determined orientations requested above.

.. code-block:: pycon
   :name: fusingOrientations
   :caption: Fusing graph orientations
   :linenos:	   

   >>> from digraphs import FusionDigraph
   >>> f1 = FusionDigraph(og,ogd,operator='o-max')
   >>> s1 = f1.computeCopelandRanking()
   >>> print(s1)
    ['v5', 'v7', 'v1', 'v6', 'v8', 'v4', 'v3', 'v2']

We obtain by the *Copeland* ranking rule (see tutorial on :ref:`ranking with incommensurable criteria <Ranking-Tutorial-label>` and the :py:func:`~digraphs.Digraph.computeCopelandRanking` method) a linear ordering of the vertices (see :numref:`fusingOrientations` Line 5 above).

We reverse now the orientation of the edges in *og* (see *-og* in Line 1 below) in order to generate, again by *disjunctive fusion*, the *inversions* that are produced by the permutation we are looking for. Computing again a ranking with the *Copeland* rule, will show the correspondingly permuted list of vertices (see Line 4 below).

.. code-block:: pycon
   :linenos:

   >>> f2 = FusionDigraph((-og),ogd,operator='o-max')
   >>> s2 = f2.computeCopelandRanking()
   >>> print(s2)
    ['v8', 'v7', 'v6', 'v5', 'v4', 'v3', 'v2', 'v1']

Vertex *v8* is put from position 5 to position 1, vertex *v7* is put from position 2 to position 2, vertex *v6* from position 4 to position 3, 'vertex *v5* from position 1 to position 4, etc ... . We generate these position swaps for all vertices and obtain thus the required permutation (see Line 5 below).

.. code-block:: pycon
   :linenos:

   >>> permutation = [0 for j in range(g.order)]
   >>> for j in range(g.order):
   ...     permutation[s2.index(s1[j])] = j+1
   
   >>> print(permutation)
    [5, 2, 4, 1, 6, 7, 8, 3]

It is worthwhile noticing by the way that *transitive orientations* of a given graph and its dual are usually **not unique** and, so may also be the resulting permutations. However, they all correspond to isomorphic graphs (see [GOL-2004]_). In our case here, we observe two different permutations and their reverses::

    s1: ['v1', 'v4', 'v3', 'v2', 'v5', 'v6', 'v7', 'v8']
    s2: ['v4', 'v3', 'v2', 'v8', 'v6', 'v1', 'v7', 'v5']
    (s1 -> s2): [2, 3, 4, 8, 6, 1, 7, 5]
    (s2 -> s1): [6, 1, 2, 3, 8, 5, 7, 4]

And::
  
    s3: ['v5', 'v7', 'v1', 'v6', 'v8', 'v4', 'v3', 'v2']
    s4: ['v8', 'v7', 'v6', 'v5', 'v4', 'v3', 'v2', 'v1']
    (s3 -> s4): [5, 2, 4, 1, 6, 7, 8, 3]
    (s4 -> s3) = [4, 2, 8, 3, 1, 5, 6, 7]

The :py:func:`~graphs.Graph.computePermutation` method does directly operate all these steps: - computing transitive orientations, - ranking their epistemic fusion and, - delivering a corresponding permutation.

.. code-block:: pycon
   :linenos:

   >>> g.computePermutation(Comments=True)
    ['v1', 'v2', 'v3', 'v4', 'v5', 'v6', 'v7', 'v8']
    ['v2', 'v3', 'v4', 'v8', 'v6', 'v1', 'v7', 'v5']
    [2, 3, 4, 8, 6, 1, 7, 5]

We may finally check that, for instance, the two permutations [2, 3, 4, 8, 6, 1, 7, 5] and [4, 2, 8, 3, 1, 5, 6, 7] observed above, will correctly generate corresponding *isomorphic permutation* graphs.

.. code-block:: pycon
   :linenos:

   >>> gtesta = PermutationGraph(permutation=[2, 3, 4, 8, 6, 1, 7, 5])
   >>> gtestb = PermutationGraph(permutation=[4, 2, 8, 3, 1, 5, 6, 7])
   >>> gtesta.exportGraphViz('gtesta')
   >>> gtestb.exportGraphViz('gtestb')

.. Figure:: isomorphicPerms.png
    :alt: Isomorphic permutation graphs
    :name: isomorphicPermGraphs
    :width: 700 px
    :align: center

    Isomorphic permutation graphs

And, we recover indeed two *isomorphic copies* of the original random graph (compare :numref:`isomorphicPermGraphs` with :numref:`randomGraph4335`).

Back to :ref:`Content Table <Tutorial-label>`

--------------

.. _Trees-Tutorial-label:

On tree graphs and graph forests
--------------------------------

.. contents:: 
	:depth: 1
	:local:

-------------------

Generating random tree graphs
`````````````````````````````

Using the :py:class:`~graphs.RandomTree` class, we may, for instance, generate a random tree graph with 9 vertices.

.. code-block:: pycon
   :linenos:

   >>> from graphs import RandomTree
   >>> t = RandomTree(order=9,seed=100)
   >>> t
    *------- Graph instance description ------*
    Instance class   : RandomTree
    Instance name    : randomTree
    Graph Order      : 9
    Graph Size       : 8
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
			'edges', 'prueferCode', 'size', 'gamma']
    *---- RandomTree specific data ----*
    Prüfer code  : ['v3', 'v8', 'v8', 'v3', 'v7', 'v6', 'v7']
   >>> t.exportGraphViz('tutRandomTree')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutRandomTree.dot
    neato -Tpng tutRandomTree.dot -o tutRandomTree.png

.. Figure:: tutRandomTree.png
    :alt: Random tree instance
    :width: 300 px
    :align: center

    Random Tree instance of order 9

A tree graph of order *n* contains *n-1* edges (see Line 8 and 9) and we may distinguish vertices like *v1*, *v2*, *v4*, *v5* or *v9*  of degree 1, called the **leaves** of the tree, and vertices like *v3*, *v6*, *v7* or *v8* of degree 2 or more, called the **nodes** of the tree.

The structure of a tree of order :math:`n > 2` is entirely characterised by a corresponding *Prüfer* **code** -i.e. a *list of vertices keys*- of length *n-2*. See, for instance in Line 12 the code ['v3', 'v8', 'v8', 'v3', 'v7', 'v6', 'v7'] corresponding to our sample tree graph *t*.

Each position of the code indicates the parent of the remaining leaf with the smallest vertex label. Vertex *v3* is thus the parent of *v1* and we drop leaf *v1*, *v8* is now the parent of leaf *v2* and we drop *v2*, vertex *v8* is again the parent of leaf *v4* and we drop *v4*, vertex *v3* is the parent of leaf *v5* and we drop *v5*, *v7* is now the parent of leaf *v3* and we may drop *v3*, *v6* becomes the parent of leaf *v8* and we drop *v8*, *v7* becomes now the parent of leaf *v6* and we may drop *v6*. The two eventually remaining vertices, *v7* and *v9*, give the last link in the reconstructed tree (see [BAR-1991]_).  

It is as well possible to first, generate a random *Prüfer* code of length *n-2* from a set of *n* vertices and then, construct the corresponding tree of order *n* by reversing the procedure illustrated above (see [BAR-1991]_).

.. code-block:: pycon
   :linenos:

   >>> verticesList = ['v1','v2','v3','v4','v5','v6','v7']
   >>> n = len(verticesList)
   >>> import random
   >>> random.seed(101)
   >>> code = []
   >>> for k in range(n-2):
   ...     code.append( random.choice(verticesList) )
   
   >>> print(code)
    ['v5', 'v7', 'v2', 'v5', 'v3']
   >>> t = RandomTree(prueferCode=['v5', 'v7', 'v2', 'v5', 'v3'])
   >>> t
    *------- Graph instance description ------*
    Instance class   : RandomTree
    Instance name    : randomTree
    Graph Order      : 7
    Graph Size       : 6
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
			'edges', 'prueferCode', 'size', 'gamma']
    *---- RandomTree specific data ----*
    Prüfer code  : ['v5', 'v7', 'v2', 'v5', 'v3']
   >>> t.exportGraphViz('tutPruefTree')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to tutPruefTree.dot
    neato -Tpng tutPruefTree.dot -o tutPruefTree.png

.. Figure:: tutPruefTree.png
    :alt: Tree instance from a random Prüfer code
    :width: 350 px
    :align: center

    Tree instance from a random Prüfer code

Following from the bijection between a labelled tree and its *Prüfer* code, we actually know that there exist :math:`n^{n-2}` different tree graphs with the same *n* vertices.

Given a genuine graph, how can we recognize that it is in fact a tree instance ?

Recognizing tree graphs
```````````````````````

Given a graph *g* of order *n* and size *s*, the following 5 assertions *A1*, *A2*, *A3*, *A4* and *A5* are all equivalent (see [BAR-1991]_):

    - *A1*: *g* is a tree;
    - *A2*: *g* is without (chordless) cycles and :math:`n \,=\, s + 1`;
    - *A3*: *g* is connected and :math:`n \,=\, s + 1`;
    - *A4*: Any two vertices of *g* are always connected by a *unique path*;
    - *A5*: *g* is connected and *dropping* any single edge will always disconnect *g*.

Assertion *A3*, for instance, gives a simple test for recognizing a tree graph. In case of a *lazy evaluation* of the test in Line 3 below, it is opportune, from a computational complexity perspective, to first, check the order and size of the graph, before checking its potential connectedness.

.. code-block:: pycon
   :linenos:

   >>> from graphs import RandomGraph
   >>> g = RandomGraph(order=8,edgeProbability=0.3,seed=62)
   >>> if g.order == (g.size +1) and g.isConnected():
   ...     print('The graph is a tree ?', True)
   ... else:
   ...     print('The graph is a tree ?',False)
   
    The graph is a tree ? True

The random graph of order 8 and edge probability 30%, generated with seed 62, is actually a tree graph instance, as we may readily confirm from its *graphviz* drawing in :numref:`test62Tree` (see also the :py:func:`~graphs.Graph.isTree` method for an implemented alternative test).

    >>> g.exportGraphViz('test62')
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to test62.dot
    fdp -Tpng test62.dot -o test62.png

.. Figure:: test62.png
    :name: test62Tree
    :alt: Recognizing a tree
    :width: 350 px
    :align: center

    Recognizing a tree instance

Yet, we still have to recover its corresponding *Prüfer* code. Therefore, we may use the :py:func:`~graphs.TreeGraph.tree2Pruefer` method.

    >>> from graphs import TreeGraph
    >>> g.__class__ = TreeGraph
    >>> g.tree2Pruefer()
    ['v6', 'v1', 'v2', 'v1', 'v2', 'v5']

In :numref:`test62Tree` we also notice that vertex *v2* is actually situated in the **centre** of the tree with a neighborhood depth of 2. We may draw a correspondingly rooted and oriented tree graph.

    >>> g.computeGraphCentres()
     {'v2': 2}
    >>> g.exportOrientedTreeGraphViz(fileName='rootedTree',
    ...                              root='v2')
    
     *---- exporting a dot file for GraphViz tools ---------*
     Exporting to rootedTree.dot
     dot -Grankdir=TB -Tpng rootedTree.dot -o rootedTree.png

.. Figure:: rootedTree.png
    :name: test62Rooted
    :alt: Rooted tree
    :width: 250 px
    :align: center

    Drawing an oriented tree rooted at its centre

Let us now turn our attention toward a major application of tree graphs, namely *spanning trees* and *forests* related to graph traversals.

Spanning trees and forests
``````````````````````````

With the :py:class:`~graphs.RandomSpanningTree` class we may generate, from a given **connected** graph *g* instance, **uniform random** instances of a **spanning tree** by using *Wilson*'s algorithm [WIL-1996]_  

.. Note::

         Wilson's algorithm *only* works for connected graphs [4]_.

.. code-block:: pycon
   :linenos:

   >>> from graphs import RandomGraph, RandomSpanningTree
   >>> g = RandomGraph(order=9,edgeProbability=0.4,seed=100)
   >>> spt = RandomSpanningTree(g)
   >>> spt
    *------- Graph instance description ------*
    Instance class   : RandomSpanningTree
    Instance name    : randomGraph_randomSpanningTree
    Graph Order      : 9
    Graph Size       : 8
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name','vertices','order','valuationDomain',
                        'edges','size','gamma','dfs','date',
			'dfsx','prueferCode']
    *---- RandomTree specific data ----*
    Prüfer code  : ['v7', 'v9', 'v5', 'v1', 'v8', 'v4', 'v9']
   >>> spt.exportGraphViz(fileName='randomSpanningTree',
   ...                    WithSpanningTree=True)
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to randomSpanningTree.dot
    [['v1', 'v5', 'v6', 'v5', 'v1', 'v8', 'v9', 'v3', 'v9', 'v4',
      'v7', 'v2', 'v7', 'v4', 'v9', 'v8', 'v1']]
    neato -Tpng randomSpanningTree.dot -o randomSpanningTree.png

.. figure:: randomSpanningTree.png
     :alt: randomSpanningTree instance
     :width: 300 px
     :align: center

     Random spanning tree

More general, and in case of a not connected graph, we may generate with the :py:class:`~graphs.RandomSpanningForest` class a *not necessarily uniform* random instance of a **spanning forest** -one or more random tree graphs- generated from a **random depth first search** of the graph components' traversals.

.. code-block:: pycon
   :linenos:

   >>> g = RandomGraph(order=15,edgeProbability=0.1,seed=140)
   >>> g.computeComponents()
    [{'v12', 'v01', 'v13'}, {'v02', 'v06'},
     {'v08', 'v03', 'v07'}, {'v15', 'v11', 'v10', 'v04', 'v05'},
     {'v09', 'v14'}]
   >>> fromgraphs import RandomSpanningForest
   >>> spf = RandomSpanningForest(g,seed=100)
   >>> spf.exportGraphViz(fileName='spanningForest',WithSpanningTree=True)
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to spanningForest.dot
    [['v03', 'v07', 'v08', 'v07', 'v03'],
     ['v13', 'v12', 'v13', 'v01', 'v13'],
     ['v02', 'v06', 'v02'],
     ['v15', 'v11', 'v04', 'v11', 'v15', 'v10', 'v05', 'v10', 'v15'],
     ['v09', 'v14', 'v09']]
    neato -Tpng spanningForest.dot -o spanningForest.png


.. figure:: spanningForest.png
     :alt: Random spanning forest instance
     :width: 350 px
     :align: center

     Random spanning forest instance

Maximum determined spanning forests
```````````````````````````````````

In case of valued graphs supporting weighted edges, we may finally construct a **most determined** spanning tree (or forest if not connected) using *Kruskal*'s *greedy* **minimum-spanning-tree algorithm** [5]_ on the *dual* valuation of the graph [KRU-1956]_.

We consider, for instance, a randomly valued graph with five vertices and seven edges bipolar-valued in [-1.0; 1.0]. 

.. code-block:: pycon
   :linenos:

   >>> from graphs import RandomValuationGraph
   >>> g = RandomValuationGraph(seed=2)
   >>> print(g)
    *------- Graph instance description ------*
    Instance class   : RandomValuationGraph
    Instance name    : randomGraph
    Graph Order      : 5
    Graph Size       : 7
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name', 'order', 'vertices', 'valuationDomain',
			'edges', 'size', 'gamma']

To inspect the edges' actual weights, we first transform the graph into a corresponding digraph (see Line 1 below) and use the :py:func:`~digraphs.Digraph.showRelationTable` method (see Line 2 below) for printing its **symmetric adjacency matrix**. 

.. code-block:: pycon
   :linenos:

   >>> dg = g.graph2Digraph()
   >>> dg.showRelationTable()
    * ---- Relation Table -----
      S   |  'v1'	  'v2'	  'v3'	  'v4'	  'v5'	  
    ------|-------------------------------------------
     'v1' |  0.00	 0.91	 0.90	 -0.89	 -0.83	 
     'v2' |  0.91	 0.00	 0.67	  0.47	  0.34	 
     'v3' |  0.90	 0.67	 0.00	 -0.38	  0.21	 
     'v4' | -0.89	 0.47	-0.38	  0.00	  0.21	 
     'v5' | -0.83	 0.34	 0.21	  0.21	  0.00	 
    Valuation domain: [-1.00;1.00]

To compute the most determined spanning tree or forest, we may use the :py:class:`~graphs.BestDeterminedSpanningForest` class constructor.

.. code-block:: pycon
   :linenos:

   >>> from graphs import BestDeterminedSpanningForest
   >>> mt = BestDeterminedSpanningForest(g)
   >>> print(mt)
    *------- Graph instance description ------*
    Instance class   : BestDeterminedSpanningForest
    Instance name    : randomGraph_randomSpanningForest
    Graph Order      : 5
    Graph Size       : 4
    Valuation domain : [-1.00; 1.00]
    Attributes       : ['name','vertices','order','valuationDomain',
                        'edges','size','gamma','dfs',
			'date', 'averageTreeDetermination']
    *---- best determined spanning tree specific data ----*
    Depth first search path(s) :
    [['v1', 'v2', 'v4', 'v2', 'v5', 'v2', 'v1', 'v3', 'v1']]
    Average determination(s) : [Decimal('0.655')]

The given graph is connected and, hence, admits a single spanning tree (see :numref:`bestDeterminedSpanningTree`) of **maximum mean determination** = (0.47 + 0.91 + 0.90 + 0.34)/4 = **0.655** (see Lines 9, 6 and 10 in the relation table above).

.. code-block:: pycon
   :linenos:

   >>> mt.exportGraphViz(fileName='bestDeterminedspanningTree',
   ...                   WithSpanningTree=True)
    *---- exporting a dot file for GraphViz tools ---------*
    Exporting to spanningTree.dot
    [['v4', 'v2', 'v1', 'v3', 'v1', 'v2', 'v5', 'v2', 'v4']]
    neato -Tpng bestDeterminedSpanningTree.dot -o bestDeterminedSpanningTree.png

.. Figure:: bestDeterminedSpanningTree.png
   :name: bestDeterminedSpanningTree
   :alt: Best determined spanning tree
   :width: 350 px
   :align: center

   Best determined spanning tree

One may easily verify that all other potential spanning trees, including instead the edges {*v3*, *v5*} and/or {*v4*, *v5*} - will show a lower average determination.

Back to :ref:`Content Table <Tutorial-label>`

------------------------



.. _Appendices-label:

Appendices
==========

.. only:: html

   Bibliography
   ............
   
.. [CPSTAT-L5] Bisdorff R. (2019) "Simulating from abitrary empirical random distributions". MICS *Computational Statistics* course, Lecture 5. FSTC/ILIAS University of Luxembourg, Winter Semester 2019 (see http://hdl.handle.net/10993/37933).

.. [BIS-2016] Bisdorff R. (2016). "Computing linear rankings from trillions of pairwise outranking situations". In Proceedings of DA2PL'2016 *From Multiple Criteria Decision Aid to Preference Learning*, R. Busa-Fekete, E. Hüllermeier, V. Mousseau and K. Pfannschmidt (Eds.), University of Paderborn (Germany), Nov. 7-8 2016: 1-6 (downloadable `PDF file 451.4 kB <http://hdl.handle.net/10993/28613>`_)
	      
.. [BIS-2015] Bisdorff R. (2015). "The EURO 2004 Best Poster Award: Choosing the Best Poster in a Scientific Conference". Chapter 5 in R. Bisdorff, L. Dias, P. Meyer, V. Mousseau, and M. Pirlot (Eds.), *Evaluation and Decision Models with Multiple Criteria: Case Studies.* Springer-Verlag Berlin Heidelberg, International Handbooks on Information Systems, DOI 10.1007/978-3-662-46816-6_1, pp. 117-166 (downloadable `PDF file 754.7 kB <http://hdl.handle.net/10993/23714>`_).
	      
.. [ADT-L2] Bisdorff R. (2020)  "Who wins the election?" MICS *Algorithmic Decision Theory* course, Lecture 2. FSTC/ILIAS University of Luxembourg, Summer Semester 2020 ( see http://hdl.handle.net/10993/37933 and downloadable `PDF file 199.5 kB <./_static/adtVoting-2x2.pdf>`_).

.. [ADT-L7] Bisdorff R.(2014)  "Best multiple criteria choice: the Rubis outranking method". MICS *Algorithmic Decision Theory* course, Lecture 7. FSTC/ILIAS University of Luxembourg, Summer Semester 2014 (see http://hdl.handle.net/10993/37933 and downloadable `PDF file 309.6 kB <./_static/adtOutranking-2x2.pdf>`_).

.. [BIS-2013] Bisdorff R. (2013) "On Polarizing Outranking Relations with Large Performance Differences" *Journal of Multi-Criteria Decision Analysis* (Wiley) **20**:3-12 (downloadable preprint `PDF file 403.5 Kb <http://hdl.handle.net/10993/245>`_).

.. [BIS-2012] Bisdorff R. (2012). "On measuring and testing the ordinal correlation between bipolar outranking relations". In Proceedings of DA2PL’2012 *From Multiple Criteria Decision Aid to Preference Learning*, University of Mons 91-100. (downloadable preliminary version `PDF file 408.5 kB <http://hdl.handle.net/10993/23909>`_ ).

.. [DIA-2010] Dias L.C. and Lamboray C. (2010). "Extensions of the prudence principle to exploit a valued outranking relation". *European Journal of Operational Research* Volume 201 Number 3 pp. 828-837.

.. [LAM-2009] Lamboray C. (2009) "A prudent characterization of the Ranked Pairs Rule". *Social Choice and Welfare* 32 pp. 129-155.

.. [BIS-2009] Bisdorff R. (2008) "Re-reading the user manual". Research note FSTC/ILIAS University of Luxembourg, Luxembourg, Dec. 16 2008 (downloadable `PDF file 172.7kB <./_static/RoyMemorandumBisdorff.pdf>`_). 

.. [BIS-2008] Bisdorff R., Meyer P. and Roubens M. (2008) "RUBIS: a bipolar-valued outranking method for the choice problem". 4OR, *A Quarterly Journal of Operations Research* Springer-Verlag, Volume 6,  Number 2 pp. 143-165. (Online) Electronic version: DOI: 10.1007/s10288-007-0045-5 (downloadable preliminary version `PDF file 271.5Kb <http://hdl.handle.net/10993/23716>`_).

.. [ISOMIS-08] Bisdorff R. and Marichal J.-L. (2008). "Counting non-isomorphic maximal independent sets of the n-cycle graph". *Journal of Integer Sequences*, Vol. 11 Article 08.5.7 (`openly accessible here <https://cs.uwaterloo.ca/journals/JIS/VOL11/Marichal/marichal.html>`_).

.. [NR3-2007] Press W.H., Teukolsky S.A., Vetterling W.T. and Flannery B.P. (2007) "Single-Pass Estimation of Arbitrary Quantiles" Section 5.8.2 in *Numerical Recipes: The Art of Scientific Computing 3rd Ed.*, Cambridge University Press, pp 435-438.

.. [CHAM-2006] Chambers J.M., James D.A., Lambert D. and Vander Wiel S. (2006) "Monitoring Networked Applications with Incremental Quantile Estimation". *Statistical Science*, Vol. 21, No.4, pp.463-475. DOI: 10 12140/088342306000000583.

.. [BIS-2006a] Bisdorff R., Pirlot M. and Roubens M. (2006). "Choices and kernels from bipolar valued digraphs". *European Journal of Operational Research*, 175 (2006) 155-170. (Online) Electronic version: DOI:10.1016/j.ejor.2005.05.004 (downloadable preliminary version `PDF file 257.3Kb <http://hdl.handle.net/10993/23720>`_)

.. [BIS-2006b] Bisdorff R. (2006). "On enumerating the kernels in a bipolar-valued digraph". Annales du Lamsade 6, Octobre 2006, pp. 1 - 38. Université Paris-Dauphine. ISSN 1762-455X (downloadable version `PDF file 532.2 Kb <http://hdl.handle.net/10993/38741>`_)

.. [BIS-2005] Bisdorff R. (2005) Exploitation en problématique du choix d'une relation de surclassement valuée (`PDF file for downloading <http://hdl.handle.net/10993/47659>`_)

.. [BIS-2004a] Bisdorff R. (2004) "On a natural fuzzification of Boolean logic". In Erich Peter Klement and Endre Pap (editors), Proceedings of the 25th Linz Seminar on *Fuzzy Set Theory, Mathematics of Fuzzy Systems*. Bildungszentrum St. Magdalena, Linz (Austria), February 2004. pp. 20-26 (PDF file (133.4 Kb) for `downloading <http://hdl.handle.net/10993/38740>`_)

.. [BIS-2004b] Bisdorff R. (2004) "Concordant Outranking with multiple criteria of ordinal significance". 4OR, *Quarterly Journal of the Belgian, French and Italian Operations Research Societies*, Springer-Verlag, Issue: Volume 2, Number 4, December 2004, Pages: 293 - 308. [ISSN: 1619-4500 (Paper) 1614-2411 (Online)] Electronic version: DOI: 10.1007/s10288-004-0053-7 (`PDF file 137.1Kb for downloading <http://hdl.handle.net/10993/23721>`_)

.. [BER-1963] Berge C (1963) Perfect graphs. Six Papers on Graph Theory. Calcutta: Indian Statistical Institute pp 1–21 333

.. [CHU-2006] Chudnovsky M, Robertson N, Seymour P, Robin T (2006) The strong perfect graph theorem. Annals of Mathematics 164(1):51–229 333

.. [GOL-2004] Golumbic M.Ch. (2004), *Agorithmic Graph Theory and Perfect Graphs* 2nd Ed., Annals of Discrete Mathematics 57, Elsevier.

.. [FMCAA] Häggström O. (2002) *Finite Markov Chains and Algorithmic Applications*. Cambridge University Press.

.. [DUS-2001] Düsch E. (2001), Entscheidung für eine Fremdsprachenausbildung. In: Eisenführ F., Langer T. and Weber M (eds), *Fallstudien zu rationalem Entscheiden*, Fallstudie A, Springer New York, pp 1-18

.. [BIS-2000] Bisdorff R. (2000), "Logical foundation of fuzzy preferential systems with application to the ELECTRE decision aid methods", *Computers and Operations Research*, 27:673-687 (downloadable version `PDF file 159.1Kb <http://hdl.handle.net/10993/23724>`_).

.. [BIS-1999] Bisdorff R. (1999), "Bipolar ranking from pairwise fuzzy outrankings", JORBEL *Belgian Journal of Operations Research, Statistics and Computer Science*, Vol. 37 (4) 97 379-387. (PDF file (351.7 Kb) `for downloading <http://hdl.handle.net/10993/38738>`_)

.. [WIL-1996] Wilson D.B. (1996), *Generating random spanning trees more quickly than the cover time*, Proceedings of the Twenty-eighth Annual ACM *Symposium on the Theory of Computing* (Philadelphia, PA, 1996), 296-303, ACM, New York, 1996.
.. [ROY-1991] Roy B. (1991) The outranking approach and the foundations of electre methods. Theory and Decision 31(1):49--73

.. [ROY-1993] Roy B. and Bouyssou D. (1993), *Aide Multicritère à la Déecision : Méthodes et Ca*, Economica, Paris

.. [BAR-1991] Barthélemy J.-P. and Guenoche A. (1991), *Trees and Proximities Representations*, Wiley, ISBN: 978-0471922636.

.. [BAR-1980] Barbut M. (1980), "Médianes, Condorcet et Kendall". *Mathématiques et Sciences Humaines*, 69:9–13.	       

.. [ROY-1966] Benyaoun S., Roy B. and Sussmann B. (1966), ELECTRE: une méthode pour guider le choix en présence de points de vue multiples, Tech. Rep. 49, SEMA Direction Scientifique Paris. 

.. [KRU-1956] Kruskal J.B. (1956), *On the shortest spanning subtree of a graph and the traveling salesman problem*, Proceedings of the American Mathematical Society. 7: 48–50.
	    
.. [GAL-1962] Gale D. and Shapley L. S. (1962). "College Admissions and the Stability of Marriage". *American Mathematical Monthly*. **69** (1): 9–14. doi:10.2307/2312726. JSTOR 2312726. Archived from the original on 2017-09-25. Retrieved 2019-11-20

.. [CON-1785] Condorcet, J.A.N. de Caritat marquis de (1785), *Essai sur l'application de l'analyse à la probabilité des décisions rendues à la pluralité des voix*, Imprimerie royale Paris, https://gallica.bnf.fr/ark:/12148/bpt6k417181/f4.item

.. [TAJ-2026] Tajouri S. and Tsoukias A. (2026) Subjective fairness in algorithmic decision-support, *ETHICS*, forthcoming.

.. |location_link4| raw:: html

   <a href="https://orbilu.uni.lu/handle/10993/37933" target="_blank">on Algorithmic Decision Theory</a>

.. |location_linkLatex4| raw:: latex

   on \emph{Algorithmic Decision Theory} (https://orbilu.uni.lu/handle/10993/37933)
	     
	  
.. only:: html

    .. _Endnotes-label:	  

    Endnotes
    ........
    

.. [1] The *exportGraphViz* method is depending on drawing tools from `graphviz <https://graphviz.org/>`_. On Linux Ubuntu or Debian you may try 'sudo apt-get install graphviz' to install them. There are ready *dmg* installers for Mac OSX.

.. [2] Dependency: The :py:func:`~digraphs.Digraph.automorphismGenerators` method uses the shell :code:`dreadnaut` command from the nauty software package. See https://www3.cs.stonybrook.edu/~algorith/implement/nauty/implement.shtml . On Mac OS there exist dmg installers and on Ubuntu Linux or Debian, one may easily install it with :code:`...$ sudo apt-get install nauty`.

.. [3] The :code:`perrinMIS` shell command may be installed system wide with the command :code:`.../Digraph3$ make installPerrin` from the main Digraph3 directory. It is stored by default into :code:`</usr/local/bin/>`. This may be changed with the :code:`INSTALLDIR` flag. The command :code:`.../Digraph3$ make installPerrinUser` installs it instead without sudo into the user's private :code:`<$Home/.bin>` directory.

.. [4] *Wilson*'s algorithm uses *loop-erased random walks*. See https://en.wikipedia.org/wiki/Loop-erased_random_walk .

.. [5] *Kruskal*'s algorithm is a *minimum-spanning-tree* algorithm which finds an edge of the least possible weight that connects any two trees in the forest.  See https://en.wikipedia.org/wiki/Kruskal%27s_algorithm .

.. [6] See https://cython.org/

.. [7] See https://hpc.uni.lu/systems/iris/

.. [8] See https://hpc.uni.lu/systems/gaia/

.. [13] The class of *self-codual* bipolar-valued digraphs consists of all *weakly asymmetrical* digraphs, i.e. digraphs containing only *asymmetrical* and/or *indeterminate* links. Limit cases consists of, on the one side, *full tournaments* with *indeterminate reflexive links*, and, on the other side, *fully indeterminate* digraphs. In this class, the *converse* (inverse ~ ) operator is indeed identical to the *dual* (negation - ) one.

.. [14] Not to be confused with the *dual graph* of a plane graph *g* that has a vertex for each face of *g*. Here we mean the *less than* (strict converse) relation corresponding to a *greater or equal* relation, or the *less than or equal* relation corresponding to a (strict) *better than* relation.

.. [15] The concept of *Condorcet* winner -a generalization of absolute majority winners- proposed by *Condorcet* in 1785, is an early historical example of *initial* digraph kernel (see the tutorial :ref:`Kernel-Tutorial-label`).
        
.. [16] Discrete random variables with a given empirical probability law (here the polls) are provided in the :py:mod:`randomNumbers` module by the :py:class:`~randomNumbers.DiscreteRandomVariable` class.

.. [17]  Roy, B. *Transitivité et connexité.* C. R. Acad. Sci. Paris 249, 216-218, 1959. Warshall, S. *A Theorem on Boolean Matrices.* J. ACM 9, 11-12, 1962. 

.. [18] A Digraph3 *graphs.Graph* encoded file is available in the :code:`examples` directory of the Digraph3 software collection.

.. [19] This case study is inspired by a *Multiple Criteria Decision Analysis* case study published by Düsch E. in Eisenführ Fr., Langer Th., and Weber M., *Fallstudien zu rationalem Entscheiden*, Springer 2001, pp. 1-17.

.. [20] Ganzeboom H.B.G, Treiman D.J. "Internationally Comparable Measures of Occupational Status for the 1988 International Standard Classification of Occupations", *Social Science Research* 25, 201–239 (1996).

.. [21] Alice's performance tableau :code:`AliceChoice.py` is available in the :code:`examples` directory of the Digraph3 software collection.

.. [22] See also the corresponding :ref:`Advanced Topic <Bipolar-Valued-Likelihood-Tutorial-label>` in the Digraph3 documentation.

.. [23] See the tutorial on :ref:`ranking with multiple incommensurable criteria <Ranking-Tutorial-label>`.

.. [24] See also the :ref:`Advanced Topic <Bipolar-Valued-Kernels-Tutorial-label>` about computing best choice membership characteristics in the Digraph3 documentation.

.. [25] See also the corresponding :ref:`Advanced Topic <UnOpposed-Outranking-Tutorial-label>` in the Digraph3 documentation.

.. [26] In order to model a coherent performance tableau, each performance criterion must be *independent* of all the others and concern only a single specific decision objective.

..   A *coherent family* of performance criteria verifies: a) *Exhaustiveness*: No argument acceptable to all stakeholders can be put forward to justify a preference in favour of action *x* versus action *y*  when *x* and *y* have the same performance level on each of the criteria of the family; b) *Cohesiveness*: Stakeholders unanimously recognize that action *x* must be preferred to action *y* whenever the performance level of *x* is significantly better than that of *x* on one of the criteria of positive weight, performance levels of *x* and *y* being the same on each of the other criteria; c) *Nonredundancy*: One of the above requirements is violated if one of the criteria is left out from the family. *Source*: European Working Group “*Multicriteria Aid for Decisions*” Series 3, no1, Spring, 2000.

.. [27] See also the corresponding :ref:`Advanced Topic <OrdinalCorrelation-Tutorial-label>` in the Digraph3 documentation.

.. [28] Ref: *Der Spiegel* 48/2004 p.181, Url: https://www.spiegel.de/thema/studentenspiegel/ .

.. [29] The methology guiding the *Spiegel* survey may be consulted in German `here <_static/spiegelMethod.pdf>`_ . A copy may be consulted in *examples* directory of the *Digraph3* ressources.

.. [30] It would have been much more accurate to estimate such quantile limits from the individual qualitiy scores of all the nearly 50,000 surveyed students. But this data was not public.

.. [31] Converted by a +1.0 shift and a 0.5 * 100 scale transform from a bipolar-valued credibility of +0.07 in [-1.0, +1.0] to a majority (in %) support.

.. [32] The performance tableau :code:`studentenSpiegel04.py` is also available in the :code:`examples` directory of the Digraph3 software collection.

.. [34] See the tutorial on :ref:`ranking with incommensurable performance criteria <Ranking-Tutorial-label>`.

.. [35] See the advanced topic on :ref:`the ordinal correlation of bipolar-valued digraphs <OrdinalCorrelation-Tutorial-label>`.

.. [36] https://www.timeshighereducation.com/world-university-rankings/2017/subject-ranking/computer-science#!/page/0/length/25/sort_by/rank/sort_order/asc/cols/scores

.. [37] The performance tableau :code:`the_cs_2016.py` is also available in the :code:`examples` directory of the Digraph3 software collection.

.. [38] The author's own Computer Science Dept at the *University of Luxembourg* was ranked on position 63 with an overall score of 58.0.

.. [39] https://www.timeshighereducation.com/sites/default/files/styles/article785xauto/public/wur_graphic_1.jpg?itok=XS6NcZfL gives some insight on the subject and significance of the actual performance criteria used for grading along each ranking objective.

.. [40] https://www.timeshighereducation.com/world-university-rankings/methodology-world-university-rankings-2016-2017

.. [41] The reader might try other ranking rules, like *Copeland*'s, *Kohler*'s, *Tideman*'s rule or the iterated versions of the *NetFlows* and *Copeland*'s rule. Mind that the latter *ranking-by-choosing* rules are more complex.

.. [42] In a social choice context, this potential double bind between voting profiles and election result, corresponds to voting manipulation strategies.

.. [43] [GAL-1962]_

.. [44] Our implementation is based on John Lekberg's blog. See
        https://johnlekberg.com/blog/2020-08-22-stable-matching.html

.. [45] See https://en.wikipedia.org/wiki/Gale%E2%80%93Shapley_algorithm

.. [46] The data is taken from Ph. Vincke, *Multicriteria Decision-Aid*, John Wiley & Sons Ltd, Chichester UK 1992, p.33-35.

.. [47] Integer sequence http://oeis.org/A001147

.. [48] A perfect matching is a saturated matching, i.e. a maximal matching which leaves no vertice unconnected.

.. [49] The stored versions *lvAx.py*, *lvBx.py*, *apA1.py* and *apB1.py* of the examples of reciprocal randdom voting profiles discussed in the intergroup pairing tutorial may be found in the *examples* directory of the *Digraph3* resources.

.. [50] The inter- and intragroup pairing solvers solely maximise the overall correlation with the individual pairing preferences. It may happen that a slightly lesser overall correlation result comes with a considerable lower standard deviation. Is this pairing solution than fairer than the one with a higher overall correlation? Asked more generally: is a society with highest global welfare but uneven wealth distribution a fairer society than the one showing less global welfare but with a considerable less uneven wealth distribution?

.. [51] See https://britishgeologicalsurvey.github.io/science/python-forking-vs-spawn/

.. [52] See the documentation of the :py:mod:`multiprocessing` module

.. [53] When tackling matrix computations it may be possible to further accelerate the computations with a potential GPU. The interested reader may find in the *cuda* directory in the Digraph3 resources an experimental *cudaDigraphs.py* module which uses *numpy* and NVIDIA GPU resources for measuring the speeding up of the element wise computation of the dual, converse and codual transforms and the fusion operation for large (order >= 10000) :code:`cIntegerOurankingDigraphs.IntegerBipolarOutrankingDigraph` objects.

.. [54] The kind support of the *Faculty of Science Technology and Medecine* of the *University of Luxembourg* (https://www.uni.lu/fstm-en/) and of *LUXPROVIDE* (https://www.luxprovide.lu/) is gratefully acknowledged.

.. [55] The acquisition and operation of the EuroHPC supercomputer is funded jointly by the EuroHPC Joint Undertaking, through the European Union's Connecting Europe Facility and the Horizon 2020 research and innovation programme, as well as the Grand Duché du Luxembourg.

.. [56] https://www.wortmann.de/

.. [57] The sources of the cythonized Digraph3 modules (with *.pyx* suffix) may be found in the *cython* directory of the Digraph3 resources. 

.. [58] See the :ref:`tutorial <Three-Objectives-Performance-Tableau-label>` on generating random three-objectives performance tableaux.

.. [59] See the advanced topic on :ref:`bipolar-valued relational equivalence between bipolar-valued digraphs <OrdinalCorrelation-Tutorial-label>`.

.. [60] Topological Sort Algorithm 2.4 from *Algorithmic Graph Theory and Perfect Graphs* p.44 [GOL-2004]_.

.. [61] Laboratoires d'Analyse et de Modélisation de Systèmes d'Aide à la Décision, Université Paris-Dauphine, UMR 7243 CNRS.

.. [62] The set of intransitive triples of an outranking digraph *g* and its associated codual *gcd*, to be permuted in the search for a best qualified ranking result, are usually not the same.

.. [63] "*The goal of our research was to design a resolution method ... that is easy to put into practice, that requires as few and reliable hypotheses as possible, and that meets the needs [of the decision maker] ...* " [ROY-1966]_

.. [64] The *officeChoice.py* data file may be found in the *examples* directory of the Digraph3 resources.

.. [65] An example of a borderless :py:class:`~randomDigraphs.RandomOutrankingValuationDigraph` instance may be found in the *examples* directory of the *Digraphs3* resources under the name *borderlessROV9S25.py*.

.. [66] The best *Bachet* initial matching is computed following a matching fitness scores ranked potential pairs list.

.. [67] See https://en.wikipedia.org/wiki/Gale%E2%80%93Shapley_algorithm

.. [68] See :ref:`computing fair intergroup pairings <Fair-InterGroup-Pairings-label>`

.. [69] See :ref:`Applications of bipolar-valued base 3 encoded Bachet numbers <Bachet-Tutorial-label>`

.. [70] See https://en.wikipedia.org/wiki/Multiple-criteria_decision_analysis

.. [71] The notion of *ranking fairness* only considers here the ranking algorithm's more or less fairly taking into account of the marginal criteria rankings. We do not discuss whether the individual performance measuring criteria do treat the potential decision alternatives without any unfair discrimination (see [TAJ-2026]_ )

.. [72] For colour-blind people, the :py:meth:`perfsTab.PerformanceTableau.showHTMLPerformanceHeatmap` method provides with the *GrayScales=True* parameter a gray-scaled heatmap design

.. [73] Most remarquable is the fact that the double fix-point kernel equation system operating on a partial prekernel-reduced outranking digraph, when using the disjunctive and conjunctive fusion operators instead of the classical *max* and *min* operators, delivers exactly the same result as the simple conjunctive epistemic fusion of rows and columns of the outranking relation.

..  LocalWords:  randomDigraph Determinateness valuationdomain py png
..  LocalWords:  notGamma tutorialDigraph shortName func irreflexive
..  LocalWords:  hasIntegerValuation showAll tutorialdigraph graphviz
..  LocalWords:  exportGraphViz GraphViz Grankdir BT Tpng outdegrees
..  LocalWords:  showStatistics determinateness indegrees outdegree
..  LocalWords:  indegree symdegrees neighbourhood CompleteDigraph dg
..  LocalWords:  EmptyDigraph GridDigraph hasMedianSplitOrientation
..  LocalWords:  tutorialGrid modelling randomDigraphs showShort xSy
..  LocalWords:  RandomValuationDigraph tutRandValDigraph px asymDg
..  LocalWords:  showRelationTable showNeighborhoods ReflexiveTerms
..  LocalWords:  randomValuationDigraph randomdomValuation symDG elif
..  LocalWords:  AsymmetricPartialDigraph SymmetricPartialDigraph CSV
..  LocalWords:  symDg asymSymParts constructRelation relationIn csv
..  LocalWords:  relationOut disjunction FusionDigraph codual saveCSV
..  LocalWords:  DualDigraph ConverseDigraph CoDualDigraph frozenset
..  LocalWords:  closeSymmetric closeTransitive strongComponents de
..  LocalWords:  StrongComponentsCollapsedDigraph votingProfiles pts
..  LocalWords:  LinearVotingProfile OrderedDict linearBallot Borda
..  LocalWords:  RandomLinearVotingProfile numberOfVoters candi XMCDA
..  LocalWords:  numberOfCandidates votersWeights showLinearBallots
..  LocalWords:  tutorialLinearVotingProfile computeUninominalVotes
..  LocalWords:  computeSimpleMajorityWinner computeRankAnalysis MCDA
..  LocalWords:  computeInstantRunoffWinner computeBordaScores favour
..  LocalWords:  computeBordaWinners showRankAnalysisTable chordless
..  LocalWords:  MajorityMarginsDigraph computeChordlessCircuits quintiles
..  LocalWords:  outrankingDigraphs BipolarOutrankingDigraph quintile
..  LocalWords:  RandomBipolarOutrankingDigraph showActions quantiles
..  LocalWords:  RandomPerformanceTableau equisignificant colorLevels
..  LocalWords:  showCriteria showPerformanceTableau tutorialHeatmap
..  LocalWords:  showHTMLPerformanceTableau disfavour Recoding
..  LocalWords:  recoded coduality PerformanceTableau quantile
..  LocalWords:  showHTMLPerformanceHeatmap randomCBHeatmap saveXMCDA

.. raw:: latex

   \endgroup

