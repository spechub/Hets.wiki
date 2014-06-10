## Features of release 0.99 Apr-2013
 * web interface improvements
 * extended modal logic and comorphisms to THF
 * THF enhancements and prover integration
 * !HolLight integration 
 * support for DOL, Common Logic, and IRIs.
 * logic serialization (aka different syntaxes for one logic)
 * support for Isabelle2012/2013 (HOL only, not HOLCF)
 * refinement extensions
 * speeded up counting counter examples of SparQ models
 * better CASL error messages
 * conservativity checker overhaul 

## Features of release 0.98 Apr-2011
 * hets as web server displaying svg, xml and pdf formats and supporting automatic proofs
 * a further induction variant when translating CASL to SoftFOL (CASL2SoftFOLInduction2)
 * extended user interface for disproving and adding sentences interactively
 * support for Isabelle2011 (HOL only, not HOLCF)
 * logical frameworks via the logics LF and Framework
 * !MacPorts packages for hets (and meta packages for installation on Snow Leopard)
 * logic FPL (logic of functional programs)
 * CAD system logics FreeCAD and EnCL (formerly CSL)
 * experimental !HolLight logic
 * logic CspCASL overhaul
 * support for literate HetCASL

## Features of release 0.97 Nov-2010
 * static analysis of simple refinements
 * improved heterogeneous static analysis
 * first steps from OWL version 1 to version 2
 * hets as a yet simple web server 
 * some change-management support
 * proving support via disproving and adding sentences
 * logical frameworks (LF)
 * Ubuntu packages
 * logic ADL (a description language based on relational algebra)
 * logic CSL (replacing logic Reduce)
 
## Features of release 0.95 Apr-2010
 * proof support via Isabelle2009-1
 * more OWL prover support (Fact++)
 * connection to the prover E-KRHyper
 * XML output and new OMDoc in- and output
 * new consistency checker GUI 
 * logic Reduce to connect to the computer algebra system
 * dummy logic DMU (for Catia output)
 * logic Maude
 * logic LF

## Features of release 0.93 Mar-2009
 * send structured theories to the VSE prover
     - still experimental and
     - only for those that have VSE
 * normal form computation
     - available for CASL and extensions (like VSE)
     - turned out to be too slow to be included in "automatic"
 * logic OWL improved
 * HasCASL to Isabelle translation improved
 * ongoing work on other logics
      - CspCASL

## Features of release 0.9 Oct-2008
 * connection to the VSE prover
     - for single theories only
     - the VSE prover is currently non-free
 * normal form computation (unoptimized) used within 
     - proof rule: theoremHideShift
     - theories of most nodes
     - conservativity checks
 * added flattening operation for globally coding out:
    - heterogeneity, hiding,
    - renaming, importing,
    - disjoint unions
 * extended Isabelle comorphism
 * creating heterogeneous proof scripts
 * switched to GTK (requires more libraries)

## Features of release 0.87 Jun-2008
 * works with Isabelle 2008
 * no frameworks needed for Macs
 * logic VSE added
 * OWL changes

## Features of release 0.85 Apr-2008
 * logic !RelScheme and a comorphism to CASL
 * code refactoring regarding
   - GUI
   - development graph
   - its calculus
 * additions to
   - logic CspCASL and DL
   - colimit computations

## Features of release 0.8 Nov-2007
 * Haskell and HasCASL to Isabelle encoding
 * CASL colimit computation
 * CspCASL parser
 * OWL 1.1
 * concurrent proofs
 * support for extended signatures

## Features of release 0.75 Sep-2007
 * completed logic Propositional
 * completed command line interface
 * improved graphical user interface
 * clarified many HasCASL features and fixed bugs
 * improved the encoding from CASL to Isabelle

## Features of release 0.73 Jul-2007
 * fixed many HasCASL wibbles and provided more examples
 * improved the encoding into logic SoftFOL (used for automatic theorem provers, e.g. SPASS, Vampire)
   by the generation of "argument restrictions" for predicates which carry some typing information
 * imported theorems (that are available as axioms) are marked with "(Th)" in the proof management GUI

## Features of release 0.7 Mar-2007
 * home page at !http://www.informatik.uni-bremen.de/dfki-sks/hets
 * parsing and static analysis of CASL, CASL extensions, and other logics
 * a (new) variety of logic translations
 * connection to the theorem provers Isabelle, SPASS, Vampire and to the webservice prover !MathServe
 * use of induction in connection with automated first-order provers
 * OMDoc import and export
 * some sample specifications about metric spaces and spatial calculi in HasCASL
 * a new and easy-to-use Java-based installer

## Features of release 0.65 Nov-2006
 * Version 0.65 is mainly a bug-fix release
 * Further efforts have been put into the proof support and into command line interface (by Razvan Pascanu)
 * There is also an experimental binary distribution for Macs on Intel using ghc-6.6

## Features of release 0.60 May-2006
 * Hendrik Iben's OMDoc utilities have been integrated
 * Paolo Torrini has improved the Haskell to Isabelle translation. Simple modules (without imports) can be read and translated via hets now.
 * Much work has been put into the proof support, i.e. the GUI and translations to SPASS and Isabelle
 * The (current) Basic Libraries, the CASL User Manual specifications and other examples are consistent (according to SPASS with a time limit of about 7 minutes.).
 * Bugs and inefficiencies regarding sublogcs have been removed.
 * LaTeX printing has been partially refactored.

## Features of 0.50 Oct-2005
 * bug-fixes only

older releases 0.41 Apr-2005 and 0.33 May-2004