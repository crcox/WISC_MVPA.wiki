# HTCondor
> [**HTCondor**](https://research.cs.wisc.edu/htcondor/) is a specialized workload management system for compute-intensive jobs. Like other full-featured batch systems, HTCondor provides a job queueing mechanism, scheduling policy, priority scheme, resource monitoring, and resource management. Users submit their serial or parallel jobs to HTCondor, HTCondor places them into a queue, chooses when and where to run the jobs based upon a policy, carefully monitors their progress, and ultimately informs the user upon completion.

<https://research.cs.wisc.edu/htcondor/description.html>

# Overview
HTCondor runs many iterations of an analysis in parallel across as many machines. This high-throughput computing style is ideal for searching through parameter space, cross validation, permutation testing, and other critical tasks that require many independent operations to be run.

The workflow involves:

1. [Putting relevant data and code where it can be accessed](#1-hosting-data-and-code).
2. [Defining a set of jobs to be run](#2-defining-jobs). A job description will make explicit what data and code need to be shipped to an execute node, and values for all the parameters that the code will expect.
3. [Executing the set of jobs](#3-executing-jobs). They will be added to the queue and dispatched to appropriate machines as they become available.
4. Results will be returned. The default is to return them to wherever the job was submitted from; however it is possible to do more sophisticated things (like posting results to a database directly from execute machines).
5. After results are returned, it will often be necessary to copy these results to another machine for compilation and analysis.

Once solutions have been implemented for each of these 5 steps, the workflow becomes straightforward and efficient. However, implementing these solutions takes some care and forethought. I will describe my solutions to each step to serve as a template or inspiration for others who aim to implement these steps for their own project.

##1. Hosting data and code

##2. Defining jobs

##3. Executing jobs
This is where HTCondor steps in and handles the hard task finding an appropriate machine for each job, getting all of the data and information to the machine, running the job, and getting all of the data back, all while providing access to real-time data about each job and handling errors (with faculties to even handled errors caused by _your_ code.

The relevant commands are:

```
condor_submit
condor_submit_dag
```

If you have been following along so far, the command you will run is:

```
condor_submit_dag sweep.dag
```

This will launch all of the jobs referenced in the `sweep.dag` file, and HTCondor really takes over.

### What does HTCondor do when it takes over?
It's complicated, and it may be best to seek answers on a "need to know" basis rather than worrying about how HTCondor works before using it. Better to use it, and as you have specific questions, seek answers.

The first place you should go to start reading up on HTCondor is the UW-Madison Center for High Throughput Computing website: <http://chtc.cs.wisc.edu/>. They are working hard to provide high-level documentation that is suitable for scientists and people new to HTCondor.  However, it may be necessary to go deeper. Here is a curated sample of resources I have found especially helpful in learning about HTCondor and developing submit and dag files. 

### The Manual
The manual is a bit overwhelming, but are great and thorough reference. The comprehensiveness of the man pages might be their greatest barrier to use for a someone new to HTCondor. But as you get more comfortable with HTCondor, these pages will become powerful and enlightening resources. While there are many pages, these are the most critical.

- [DAGMan Applications](http://research.cs.wisc.edu/htcondor/manual/v7.8/2_10DAGMan_Applications.html): A very helpful document describing what DAGs are and how to use them. When getting started, this is arguably the single most important document.
- [condor_q](http://research.cs.wisc.edu/htcondor/manual/current/condor_q.html): For monitoring active jobs. On the surface, it is a simple function. However, lots of functionality has been built into it. To get the most out of `condor_q` this page is indispensable. 
- [condor_submit](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit.html): Although you will rarely type this command, `condor_submit_dag` effectively calls this function for every job. So even thought you type `condor_submit_dag`, it is `condor_submit` that reads the jobs submit file. Therefore, this page is a useful guide to understanding and writing effective submit files.
- [condor_submit_dag](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit_dag.html): In a sense this can be thought of as a wrapper to `condor_submit`, there are several features of interest. In addition, the `condor_submit_dag` man page will help one understand and write effective `*.dag` files.
- [condor_rm](http://research.cs.wisc.edu/htcondor/manual/current/condor_rm.html): For removing jobs from the queue/aborting running jobs. This is a simple function with a simple task, but you need to know about it. You will make mistakes, and you cannot clean up and correct them without `condor_rm`. 

Less critical, but important to be aware of:

- [condor_hold](http://research.cs.wisc.edu/htcondor/manual/current/condor_hold.html): It is rare that you will want to do this manually, but sometimes your job will be put on hold. This page can help you understand what that means. In conjunction with an understanding of `condor_submit` and how class ads work, you can handle held jobs in interesting and useful ways, but these are advanced topics.
- [condor_release](http://research.cs.wisc.edu/htcondor/manual/current/condor_release.html): If jobs are put on hold, you can manually release them so that they are re-assigned to a new machine (but you may just need to remove them and resubmit...).
- [Class Ad](https://research.cs.wisc.edu/htcondor/manual/v7.8/4_1HTCondor_s_ClassAd.html): Not for the faint of heart, this page dives into the weeds about what HTCondor is actually doing. May not make sense right away.

### Other references

- [HTCondor Quick Start Guide](https://research.cs.wisc.edu/htcondor/manual/quickstart.html)
- [HTCondor Tutorials](https://research.cs.wisc.edu/htcondor/tutorials/)
- [HTCondor HowTo Guides](https://htcondor-wiki.cs.wisc.edu/index.cgi/wiki?p=HowToAdminRecipes): Many of these are advanced and/or aimed at developers/people who maintain HTCondor systems, but several pertain to submitting jobs. They may be of interest, but tend to be rather specific and not aimed at getting up and running.