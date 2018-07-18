# Using HTCondor for High Throughput Computing
> [**HTCondor**](https://research.cs.wisc.edu/htcondor/) is a specialized workload management system for compute-intensive jobs. Like other full-featured batch systems, HTCondor provides a job queueing mechanism, scheduling policy, priority scheme, resource monitoring, and resource management. Users submit their serial or parallel jobs to HTCondor, HTCondor places them into a queue, chooses when and where to run the jobs based upon a policy, carefully monitors their progress, and ultimately informs the user upon completion.

<https://research.cs.wisc.edu/htcondor/description.html>

# Overview
HTCondor runs many iterations of an analysis in parallel across as many machines. This high-throughput computing style is ideal for searching through parameter space, cross validation, permutation testing, and other critical tasks that require many independent operations to be run.

### The workflow involves

1. [Putting relevant data and code where it can be accessed](#1-hosting-data-and-code).
2. [Defining a set of jobs to be run](#2-defining-jobs). A job description will make explicit what data and code need to be shipped to an execute node, and values for all the parameters that the code will expect.
3. [Executing the set of jobs](#3-executing-jobs). They will be added to the queue and dispatched to appropriate machines as they become available.
4. [Results will be returned](#4-returning-results). The default is to return them to wherever the job was submitted from; however it is possible to do more sophisticated things (like posting results to a database directly from execute machines).
5. After results are returned, it will often be necessary to copy these results to another machine for [compilation and analysis](#5-compiling-results-for-analysis).

Once solutions have been implemented for each of these 5 steps, the workflow becomes straightforward and efficient. However, implementing these solutions takes some care and forethought. I will describe my solutions to each step to serve as a template or inspiration for others who aim to implement these steps for their own project.

## 1. Hosting data and code
Before addressing the issue, let's establish some vocabulary.

- **Submit Node**: This is a machine that interfaces with HTCondor. Jobs are launched from here using `condor_submit` and `condor_submit_dag`, and other commands are available to interact with jobs that are running and in the queue. HTCondor manages the connections and transactions of data between a submit node and _execute nodes_, so you do not have to think about those details.
- **Execute Node**: Any machine that belongs to the HTCondor pool that can execute a job. Typically jobs are not interactive, and so you typically are not on an execute node yourself. Your job (including all data, code, and instructions) is dispatched to an execute node by HTCondor, and it handles getting there results back to the submit node.
- **Proxy server**: Any machine that is not strictly part of the HTCondor pool that might host code or data that might be referenced by a job. Transactions between such servers are not curated by HTCondor, establishing (secure) connections is up to you.

Data needs to be somewhere where execute nodes have permission and clearance to request it. If the data files are small, the data can be put directly on the submit node. This way, HTCondor will handle all of the transactions.

### Transfer from submit node
Within the submit file, you can set a parameter called `transfer_input_files`. For example:

```{bash}
transfer_input_files = ./0000/,./shared/
```

There are two things to note. One is that you can specify several files as a comma separated list. The other is that you can specify directories (as is the case with both of these), and all regular files within the directory will be transferred. It is worth noting as well that the _directories_ are not transferred---the files within the directories are transferred. So in this case all of the files in `./0000/` and `./shared/` are going to be transferred into the home directory on the execute node. If any of the listed files or a file in a listed directory is a symbolic link, the referenced file will be transferred. 

For more information on transferring files from the submit node, see the man page for [`condor_submit`](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit.html) and search for `transfer_input_files`.

### Transfer from somewhere else
Transferring files from the submit node is not always ideal. For an explanation of when and when not to use transfer from the submit node, consult the [CHTC description](http://chtc.cs.wisc.edu/file-availability.shtml). If you are at the University of Wisconsin--Madison, you have two other standard options, the [SQUID proxy](http://chtc.cs.wisc.edu/file-avail-squid.shtml) and [GLUSTER](http://chtc.cs.wisc.edu/file-avail-gluster.shtml). Of these two, SQUID is the most likely to be what you are looking for, with most extreme cases maybe requiring GLUSTER. I have never had use for GLUSTER, so I will talk about SQUID.

SQUID is a super fast, world-readable proxy server that is virtually mounted on the CHTC submit nodes. Data you put here can be readily accessed with a `wget` or `curl` command from any execute node. SQUID communicates with execute nodes in the CHTC pool with insanely high bandwidth and speed, so even large data transfers are fast. There are various other advantages as well. However, because it is a world-readable location, SQUID is not a good fit if you have sensitive data or are just super-protective of your data.

Although SQUID is well integrated with the CHTC pool, from a network communications standpoint it may as well be any old server. By extension, an execute node can communicate with machines other than the submit node and SQUID. In principle, one could set up a secure server that securely hosts and transmits data to execute nodes (and even received results), and HTCondor has methods for securely transmitting encryption keys (see [`condor_submit`](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit.html) and search `MyProxy` for more).

### My solution for getting files from a proxy/SQUID to an execute node
Once you have your data and code where it can accessed, you need to make sure it gets to the execute node. Probably the easiest way to achieve this is add setup routines to the script that is executed by HTCondor on the execute node that contain `wget` or `curl` commands that request the data. Here is an example from my script [`run_WholeBrain_MVPA.sh`](https://github.com/crcox/soslasso/blob/master/run_WholeBrain_MVPA.sh).

```{bash}
## Download all large data files listed in URLS from SQUID
if [ ! -f URLS ]; then
  touch URLS
fi
if [ ! -f URLS_SHARED ]; then
  touch URLS_SHARED
fi
cat URLS URLS_SHARED > ALLURLS
while read url; do
  wget -q "http://proxy.chtc.wisc.edu/SQUID/${url}"
done < ALLURLS
```

`URLS` is a file containing a list of urls specific to a particular job, and `URLS_SHARED` is a file containing a list of urls that are shared among a batch of jobs. `URLS` would have been a file in `./0000/`, for example, and `URLS_SHARED` would have been a file in `./shared/`. To be more accurate, in this precise case my script assumes that the urls are actually relative to the SQUID proxy mount. All this code does is concatenate these two files, loop over the individual urls, and `wget` each file. One could build in quality assurance.

## 2. Defining jobs
Once your data are in the right places and you have a plan for getting it to the execute nodes, it is time define jobs. By job, I mean a combination of data, code, and parameters that will be sent as a bundle to an execute node.

A "submit file" is a file of instructions that is parsed by `condor_submit` to create a Class Ad and to control what is transferred from the submit node to the execute node(s). It is possible to submit several jobs from a single submit file, but in my solution there is a one-to-one relationship between jobs and submit files. Within a submit file, you specify things like:

- How much memory and hard disk space your job is going to need.
- How long you think your job is going to take.
- How HTCondor should behave if you job is evicted or put on hold.
- Which computing resources you want to use (Just the CHTC pool? Any pool at UW? Any pool in the Open Science Grid nation wide?).
- Which files to transfer from the submit node.
- Which command will be run once HTCondor pairs your job with an execute node and finishes all of the submit node file transfers.

For more on submit files, see CHTC's [Hello Word](http://chtc.cs.wisc.edu/helloworld.shtml) tutorial and some [examples](http://chtc.cs.wisc.edu/submit_variations.shtml). And of course [`condor_submit`](http://research.cs.wisc.edu/htcondor/manual/current/condor_submit.html).

### My solution for defining (lots of) jobs
While writing a submit file by hand is fine if you only want to run a couple jobs, that stops being a viable approach if you want to run hundreds or thousands of jobs. Fortunately, this is a process that is easily scripted. My [`condortools`](https://github.com/crcox/condortools) repo has some programs in Python and Perl that make it easy to write a single `yaml` file that is parsed into thousands of individual `json` configuration files, each in a numbered folder, one per job. Code and (small) data files that are shared across jobs can placed in a folder called `./shared/`. See the Readme for that repo for examples and a description of their intended use. Simply put, these can be run on the submit node to set up a full directory and file structure in as few as two commands, and the whole batch of jobs can be executed at once with a single additional command. It would look like this:

```{bash}
expandStub_yaml.py stub.yaml # creates master.yaml
setupJobs_yaml.py master.yaml # creates numbered and shared folders, and generates/copies all files into place, including sweep.dag.
condor_submit_dag sweep.dag
```

##3. Executing jobs
This is where HTCondor steps in and handles the hard task finding an appropriate machine for each job, getting all of the data and information to the machine, running the job, and getting all of the data back, all while providing access to real-time data about each job and handling errors (with faculties to even handled errors caused by _your_ code.

The relevant commands are:

```{bash}
condor_submit
condor_submit_dag
```

If you have been following along so far, the command you will run is:

```{bash}
condor_submit_dag sweep.dag
```

This will launch all of the jobs referenced in the `sweep.dag` file, and HTCondor really takes over.

### What does HTCondor do when it takes over?
It's complicated, and it may be best to seek answers on a "need to know" basis rather than worrying about how HTCondor works before using it. Better to use it, and as you have specific questions, seek answers.

The first place you should go to start reading up on HTCondor is the UW-Madison Center for High Throughput Computing website: <http://chtc.cs.wisc.edu/>. They are working hard to provide high-level documentation that is suitable for scientists and people new to HTCondor.  However, it may be necessary to go deeper. Here is a curated sample of resources I have found especially helpful in learning about HTCondor and developing submit and dag files. 

### The Manual
The manual is a bit overwhelming, but is a great and thorough reference. The comprehensiveness of the man pages might be their greatest barrier to use for a someone new to HTCondor. But as you get more comfortable with HTCondor, these pages will become powerful and enlightening resources. While there are many pages, these are the most critical.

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

##4. Returning Results

##5. Compiling Results for Analysis