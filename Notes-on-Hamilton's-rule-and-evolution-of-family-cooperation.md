[ **Reference video** ](https://www.youtube.com/watch?v=iLX_r_WPrIw&t=494s)

# Bullet point implementation

## First hamilton’s case
* single gene with two alleles 1 => altruism 0 => cowardice
* ½ of the population with each allele
* Survival rate
* Random 
* Generational replacement (parents last one gen then die)
* Stochastic binary mutation (genotype filipping) Simple case no crossingover just simple sex
* Frequency plot and comparison with Hamilton’s eq
* Fixed number of iterations, possibly high, must be enough to result in the extinction of one of the two alleles in the majority of cases.


***

# Video notes
We can represent home with the max number of agents that we have.
Maybe there's no need of food and tree, we code it implicitly. 

Each day blobs go out to eat some fruit, and some of the trees have predators. If a blob goes in a tree with a predator it gets eaten, otherwise go home and reproduce make other 2 identical twins of him. The 3 sibilings will go always to the same tree. When blobs go to a tree with a predator in it, one of them will notice the predator and will have 2 options on how to react:

* **run away** and let the other die → Cowardice

* **yell** but get eatet → Altruism


The altruism is coded in a gene that has 2 versions (or alleles) → the cowardice allele will be blue and the altruistic allele will be orange. The blobs can’t see the genes. 
Over time the altruism allele will dominate if the expected value is positive

Bp-C = EV --> Benefit of the behaviour times the probability of getting the benefit minus the cost of the behaviour to get the Expected Value. 

The cost of altruistic behaviour is 1, the benefit is that 2 blobs live. Since they are genetically ideantical, there is a 100% chance that the sibilings will have the altruistic allele. 

2 x 1 - 1 = 1 

→ we have a positive expected value


Now when creatures go home, 2 creatures will produce 3 children with the same probability to pass their allele. 
Now when the 3 sibilings will go to a tree, everything is the same as begore but p change, it is no longer 100% certain that the other sibilings will share the same allele. 

At least one of the parents has the allele. 
If the 2 siblings take the allele from the same parent, they will have the same allele, it is called Identical by descent → in this case the sibling definitely has the altruism allele. If they receive the allele one from different parents, it’ possible that they will have the same but we don’t know. 


Hamilton rule uses r instead of p. The hamilton rule uses the “relateness” which is not the probability that another creature shares the allele in question. R is the probability that another allele is identical by descent. 


Probabilistic genotype --> you have a probability to yell or not.

More than two alleles --> we can do more than 1 gene.

