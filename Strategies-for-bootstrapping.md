The framework for bootstrapping is the following. 

We have a dataset Exposed (E_j, t0_j) of X distinct elements and a dataset CandidateMatches (CM_k, start_d_k, end_d_k). It is possible that E_j = CM_k for some j and some k, but is so, t0_j is later than end_d_k, that is, a candidate match can later become an exposed. It is possible that CM_k = CM_k' for some k, k', but then the corresponding intervals of time have no overlap. The idea is that matching happens on some variables (that we are now not listing), but also on time: t0 must be in some relationship with the interval(start_d, end_d). It can be contained in the interval (t0 must be bewteen start_d and end_d), or matched within a range (t0 +/- n days must be bewteen start_d and end_d) , or matched historically (t0 - s years must be bewteen start_d and end_d). 

Two methodologies for bootstrapping are implemented in the function: "Sample exposed" (SExp) and "Sample units of observation" (SUoO). Both procedures are a sequence of three steps:

1. create N bootstrap samples Exposed_i, CandidateMatches_i
2. for each i between 1 and N, match Exposed_i to CandidateMatches_i
3. for each i between 1 and N, select from the matched pairs 1 pair (or, multiple matched pairs) per each element in Exposed_i

In the methodology Sexp, Exposed_i is a sample of size X, extracted with replacement from Exposed, while, for all i, CandidateMatches_i = CandidateMatches

In the SUoO, the list List is created containing the list of unique units of observations E_j and CM_k from Exposed and CandidateMatches. Let Y be its size. For all i, a sample List_i of size Y is extracted from List N times, with replacement. For all i from 1 to N, Exposed_i is the list of (E_j, t0_j) such that E_j is in List_i and CandidateMatches_i is the list of (CM_k, start_d_k, end_d_k) where CM_k in List_i. In both Exposed_i and CandidateMatches_i, E_j and CM_k may be repeated.

In matching with time, SExp and SUoO are different because, in the former, all the CM_k's enter all the CandidateMatches_i, therefore those with longer eligibility intervals are more likely to be included in the final samples. To me, this reflects accurately the fact that our candidate matches are not the CM_k's, but their person days. On the contrary, in the latter, CM_k's enter CandidateMatches_i with equal weight irrespective of eligibility time, and only if they succeed in entering CandidateMatches_i then the length of their interval has an influes on the probability of entering the final sample. 
Another difference is that in SUoO the size of Exposed_i and CandidateMatches_i vary across i's: if the exposure is rare, in some i's we may lose most exposed.