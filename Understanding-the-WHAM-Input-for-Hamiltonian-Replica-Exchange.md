For starters, please refer to the [WHAM documentation](https://github.com/seanlaw/WHAM/blob/master/docs/WHAM_Documentation.docx)

In the docs, it provides an example for Umbrella Sampling but, in the simplest case, this is identical to Hamiltonian REX when no exchange occurs (i.e., exchange ratio is zero). However, it turns out that exchanges don’t actually matter! WHAM doesn’t care about exchanges and still works perfectly fine in the case of HREX.

Let’s assume that you have 3 replicas and each can experience one of three different Hamiltonian environments, A, B, and C. For simplicity, let’s say that Hamiltonian A adds 10 kcal/mol of biasing potential to your regular force field (i.e., the Hamiltonian does not does not depend on the configuration OR the Hamiltonian is somehow distributed across the entire configuration and always sums to 5 kcal/mol), Hamiltonian B adds 10 kcal/mol, and Hamiltonian C adds 30 kcal/mol. For each Hamiltonian (A, B, C), you’ve generated 5 structures/configurations (i.e., there were 5 exchange attempts). So, you will have generated a total of 3 x 5 = 15 total structures/configurations. 

Now, unlike Umbrella Sampling where each window uses the same Hamiltonian instead, for HREX, what you need to do is separate all of the structures/configurations that you’ve generated according to the Hamiltonian environment it was generated from (or “experienced”). So, in our example, you should collect all of the 5 configurations/structures that were generated in the “A” environment and 

(1) calculate the biasing potential, Vbias, that was applied (in additional to the canonical Hamiltonian -i.e., in addition to your unbiased force field) to generate each of the 5 configurations. This would simply be 10 kcal/mol for each of the 5 configurations for “A”. Then you also need the hypothetical Vbias that these 5 configurations would have hypothetically experienced IF they were in environment “B” and then for environment “C”. This data would be stored in a file called, say, “v.A” and the contents would look like:

<pre>
10 20 30
10 20 30
10 20 30
10 20 30
10 20 30
</pre>

Note that there are 5 rows (for each configuration) and 3 columns (for each simulation environment). In the docs, the notation Vbias(i, j, k) refers to the “jth” structure/configuration that was generated in enviroment “i” and the biasing potential that it would experience if it would have experienced if it were placed in environment “k”. I believe that this is consistent with the notation frkm the original WHAM papers.

(2) compute the reaction coordinate of interest (i.e., distance, dihedral angle, moment of inertia, etc) that you would like to calculate the unbiased potential of mean force (PMF) for. This reaction coordinate can be a coordinate that you actually used in your HREX or something completely unrelated. These are stored in a file called, say, “rc.A” where each row would represent one configuration and, IIRC, each column would be a different reaction coordinate for that configuration. So, you’d have a single column of reaction coordinates if you wanted a 1D PMF or 3 columns if you wanted a 3D PMF, etc. 

Then, do the same thing for the 5 configurations for “B” (the Vbias is 20 kcal/mol for each configuration) and the 5 configurations for “C” (the Vbias is 30 kcal/mol). And calculate the reaction coordinate of interest (for the final PMF) for each of these configurations as well.

Unfortunately, in this contrived example, the “v.B” and “v.C” files would be identical to “v.A” but they usually aren’t if the Hamiltonians are dependent on the structure/configuration. Of course, you’ll also have 

Finally, the “metadatfile” that we call, say, “meta.ABC” should just contain the ordered input file names:

<pre>
v.A 0 rc.A
v.B 0 rc.B
v.C 0 rc.C
</pre>

Note that the "0" are just dummy placeholder file names and are not actually used/read. The second column is typically used for when you are doing temperature replica exchange and each file would contain the total potential energy of the system at that particular temperature.  

And you can execute the program with:

wham -bins 10 meta.ABC

This will give you 10 bins along the the 1D PMF. A 3D PMF would require specifying the number of bins for the two additional reaction coordinates (separated by colons). Of course, for a 3D PMF, there is more information in the rc files.