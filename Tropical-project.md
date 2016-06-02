This is the wiki page of the tropical project.

# Summary Warwick Workshop 2016 #
- Created Package **'Tropical.m2'**
- Basic methods 'tropicalVariety', 'tropicalPrevariety', 'isTropicalBasis', 'stableIntersection'
- New structure 'tropicalCycle' 

##Status of current commands ##
- _'isBalanced'_: Works as long as you have Polymake installed.  Needs a non-Polymake strategy.
- _'tropicalPrevariety'_: Works fine! 
- _'isTropicalBasis'_: Works but needs ideals that are homogeneous.
- _'stableIntersection'_: Does not not work - we have a Polymake issue.
- _'tropicalVariety'_: Works with homogeneous prime ideals that are declared to be homogeneous.

##Known bugs##

- tropicalVariety(Ideal) has a problem with the ring with new variable
  being local or global
- gfanInterface2 still has the "prefix bug" (JS has some fix)
- Handling of the empty variety in gfanInterface2
- We aren't handling the min/max convention correctly.

## Work for 'tomorrow': ##
- Finish cleaning current functions and documentation.
- findMultiplicities can interact with Gfan

## Work for 'next week': ##
- Interaction with **'Polymake'** consistent.
- Fix bug in tropicalVariety(Ideal) (DM to do). 
- tropicalVariety can take any ideal without monomials 
- Add more documentation and tests.

## Work for 'next month': ##
- Adding methods, rewrite **'gfanInterface2.m2'**. 
  (adapt to Polyhedra.m2, the prefix bug, handle empty varieties, handle symmetries, min/max convention)
- Implementation that uses **'Polyhedra.m2'** (Toronto!)
- tropicalVariety can take any ideal!

## Work for 'next year': ##
The overall goal is to have a package that does all tropical
computations that are feasible in M2, using whichever software package
(gfan, Polymake, etc) is appropriate, in such a way that the end-user
does not need to know anything the underlying software programs.  For
example, gfan has limitations on what ideals it accepts, and the
end-user does not need to know these.

Many functions should have several different strategies implemented
(eg, using gfan, Polymake, and an internal M2 version).

Specific goals:	
 - have stable intersection working with both the new gfan version
   (once that's public) and Polymake.
 - Handle non-constant coefficients
 - Handle tropical projective space (more generally tropical toric varieties)
 - Tropical convexity
 - Add libraries of examples (e.g. Bergman fans of matroids, tropical curves of low degrees)
 - Be able to handle unions of cones with multiplicities, as well as fans (cf output of geometric tropicalization, or tropical resultant/discriminant calculations).