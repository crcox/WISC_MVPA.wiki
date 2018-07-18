# How To:
- [Run SOS Lasso on HTCondor](../HTCondor)

# What is SOS Lasso?
**SOS Lasso** implements a penalty for structured sparsity. Features are a assigned to (potentially overlapping) groups a priori. These groups affect the regularization penalty, such that the weight associated with a feature (`Feature A`) contributes less to the overall penalty as the number of non-zero weighted features increases within the group containing `Feature A`. This penalty is applied in addition to an `L1` penalty, and the two kinds of penalty can be independently adjusted to fit the data.

# Math
The following is an excerpt from Rao, Nowak, Cox, and Rogers 2015. Please see our [publications](#citations-for-sos-lasso) for a more complete explanation.

![Page 10 from Rao, Nowak, Cox, and Rogers 2015](https://cdn.pbrd.co/images/1rVuUkZU.png)

# Publications
## Citations for SOS Lasso

Please cite the 2015 paper is you apply SOS Lasso to your data. The linked code is maintained and distributed by Nikhil Rao, who designed and implemented the core algorithm and novel regularization.

There is not yet a publication to cite describing the WISC MVPA workflow (watch this space!).

[Classification with Sparse Overlapping Groups](http://arxiv.org/abs/1402.4512): Nikhil Rao, Robert Nowak, Christopher Cox and Timothy Rogers, IEEE Transactions on Signal Processing, 2015 [[CODE](http://www.cs.utexas.edu/~nikhilr/Publications_files/SOG_distribute.zip)]

[Sparse Overlapping Sets Lasso for Multitask Learning and its Application to fMRI Analysis](http://www.cs.utexas.edu/~nikhilr/Publications_files/NIPS_final_NR.pdf): Nikhil Rao, Christopher Cox, Robert Nowak and Timothy Rogers, Neural Information Processing Systems, 2013 (Spotlight Presentation)

## Applications of SOS Lasso
Connecting natural and artificial neural networks in functional brain imaging using structured sparsity: Christopher Cox and Timothy Rogers, (Submitted 2018).