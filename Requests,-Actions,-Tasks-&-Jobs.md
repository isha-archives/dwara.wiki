Requests
--------

A **request** is an instruction to perform an **action**. A request can be submitted by a user (**user request**) or it can be generated internally by the system (**system request**)**.** In general, for any user request which specifies artifacts, files or volumes (for example _ingest, restore, initialize_ respectively), the system will internally generate a system request for each item. Sometimes a request will reference a previous request - for example, the synchronous action _cancel_ must reference a request to be cancelled.

Actions and Tasks
-----------------

Actions are the operations that Dwara can perform. An action can be one of the following types: **sync**, **task** or **complex** (comprising of one or more flows - see below). The main actions are _ingest_, _restore_ and _process_. Tasks are asynchronous operations, which are divided into two categories - **storage tasks** and **processing tasks**.

### Synchronous Actions

Synchronous actions are _list, scan, rename\_staged, rename, hold, release, cancel, abort, delete, diagnostics._

### Storage Tasks

Storage tasks are asynchronous actions that involve writing, verifying and restoring data to and from storage volumes. They also include administrative tasks such as initializing and finalizing physical storage volumes. Storage tasks are _write, restore, verify, initialize, finalize, import,_ _map\_tapedrives,_ _rewrite,_ and _migrate_.

### Processing Tasks

Processing tasks are asynchronous actions that perform processing on certain types of files. Processing tasks are generally not part of Dwara's core framework - they are added as extensions to support the requirements of a particular implementation. However Dwara does have several core processing tasks to support its core operations. These are _checksum-gen_, _checksum-verify, file-copy, file-delete, file-ignore._ Processing tasks operate on logical units of one or more related files defined by a **filetype.** The keyword \___all\___ is a special filetype used to denote all files. Processing tasks can result in the creation of new artifacts. Such tasks must define an _output filetype_ as well as an _output artifactclass suffix._ The artifactclass that should contain the new artifact is obtained by concatenating the input artifactclass name with the suffix. The task must generate file(s) that match the _output filetype_ configuration, otherwise it will fail.

If the _output artifactclass suffix_ is set to NULL then the processing task does not result in the creation of a new artifact. If the _output artifactclass suffix_ is set to '' (empty string) then the output artifactclass is the same as the input artifactclass. In this case we also assume that the input and output artifacts are the same (so the sequence code extraction/assignment logic is skipped - see [sequences](Sequences_27428686.html))

A new processing task can be defined by registering a Java class that implements the _IProcessingTask_ interface, and adding a corresponding entry in the _processingtask_ table. Note that the _processingtask_ table does not contain entries for core processing tasks.

### Complex Actions

A complex action allows us to chain together multiple tasks, and is defined by one or more flows. They are _ingest, process, restore\_process._ Flows are defined by **flow elements**, each of which specifies a task or (sub)flow, its dependencies, and some optional task configuration options. A flow cannot contain a flow element that references itself.

Jobs
----

A **job** is an instance of a task. Storage task jobs operate on a single artifact, file, or storage volume, while processing task jobs operate on all applicable files. When the system receives a request for an asynchronous action, jobs are generated and queued, only getting executed when the necessary system resources are available.

Status
------

Jobs and requests have a **status** to indicate their state at a point in time. The following job status' are defined:  

  

<table class="wrapped relative-table confluenceTable" style="width: 57.1037%;"><colgroup><col style="width: 37.8846%;"><col style="width: 62.1154%;"></colgroup><tbody><tr><th class="confluenceTh">status</th><th class="confluenceTh">job</th></tr><tr><td colspan="1" class="confluenceTd">queued</td><td colspan="1" class="confluenceTd">Job has not yet started and is in queue</td></tr><tr><td colspan="1" class="confluenceTd">in_progress</td><td colspan="1" class="confluenceTd">Job is running</td></tr><tr><td class="confluenceTd">completed</td><td class="confluenceTd">Job has successfully completed</td></tr><tr><td class="confluenceTd">completed_failures</td><td class="confluenceTd"><p><em>Processing job:</em> When at least one file has been successfully processed, and at least one file has failed. (Failures get added to the failure table). Job becomes a candidate for a rerun.</p><p><em>Volume import:</em> When at least one artifact on the volume has been successfully imported, and at least one artifact has failed. (Import does not use jobs)&nbsp;</p><p>Note this can also be used for synchronous actions which act on multiple items (e.g. staged_rename)</p></td></tr><tr><td class="confluenceTd">on_hold</td><td class="confluenceTd">Job is on hold (like queued, but needs to be released before it will run)</td></tr><tr><td class="confluenceTd">cancelled</td><td class="confluenceTd">queued or failed job has been cancelled</td></tr><tr><td class="confluenceTd"><s>aborted</s></td><td class="confluenceTd"><s>Running job has been aborted</s></td></tr><tr><td class="confluenceTd">failed</td><td class="confluenceTd">Job has failed</td></tr><tr><td class="confluenceTd">marked_completed</td><td class="confluenceTd">Job has failed or completed_failures but has been manually marked completed so it does not get rerun. Example: If there are corrupt files that are not processable then we mark the file(s) "bad". Jobs with bad files have this status.</td></tr><tr><td colspan="1" class="confluenceTd">marked_failed</td><td colspan="1" class="confluenceTd">Job has completed according to the system, but we have later found out that there was a problem with the job, so we manually set it as "marked_failed". In this case some fix is needed and the job needs to be re-run. Note that setting a job as "marked_failed" will automatically set all its dependent jobs to marked_failed.</td></tr></tbody></table>

  

Many statuses are used for both jobs and requests. A system request consists of multiple jobs, so the job status definitions are modified so that they have a similar meaning in both contexts.

For system requests the status is defined by checking if it has at least one job having a particular status - where the statuses are ordered in the following priority

1.  in\_progress
2.  queued
3.  on\_hold
4.  completed\_failures
5.  failed
6.  marked\_completed
7.  completed

Note: Does cancelled make sense anywhere here ?

Qu: Where should "marked\_failed" come in this list ?

This means, to determine the status of a system request we first check if it has any in\_progress jobs. If it does then the status is set to in\_progress. If it does not then we check if it has any queued jobs. If it does then we set it to queued, and so on.

To determine the status of a user request we use the same logic (where user request is to system request, as system request is to job)

Marked Completed - Example Catdv db not supporting filenames with emoji characters