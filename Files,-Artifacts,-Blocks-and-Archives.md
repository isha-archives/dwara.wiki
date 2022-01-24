Files
-----

A **file** is the standard unit of data and has the usual meaning of a regular file or a directory.

Artifacts
---------

An **artifact** is the basic unit of data to be managed at the business level. Artifacts should be defined as those directories (or files) which form _natural_, _meaningful_ and _independent_ units of content. An artifact normally corresponds to a directory, although it can also correspond to a single file. Artifacts are created by ingesting or importing directories/files into the system. Similar artifacts are grouped into **artifact classes**, with each artifact being in exactly one class. An artifact class must have a **sequence** scheme associated with it. This is a mechanism that automatically assigns a unique code to each artifact in the class.  

Artifact Classes
----------------

The set of all artifacts is partitioned into artifact classes. When deciding which artifact class an artifact should belong to one should consider three main aspects: How the artifacts should be physically stored (for managing physical access to the data); what processing, if any, needs to be applied to the artifacts; and the inherent business operations which that artifact is tied to. Artifacts which are of a similar nature (according to all three criteria) should be in the same artifact class.

Blocks
------

When using block level storage, data is read and written in blocks.  

Archives
--------

An **archive** is a file or a collection of files in a directory structure that has been converted into a single file containing both the metadata and data for all files in the collection. An archive must conform to an **archive format** \- a specification which details exactly how the metadata and data within an archive is laid out. Well known examples of archive formats are tar and zip. On block level storage, artifacts must be written as archives since there is no other way to store the file metadata. The system stores the position of the archive on a physical volume as the number of volume blocks from the start of the volume. Furthermore, the position of an individual file within an archive is stored as the number of archive blocks from the start of the archive. These two numbers are used to quickly locate a file on block level storage. Note that the size of a volume block and the size of an archive block may be different  

Dwara can support any type of archive for which the archive format specification is known. Dwara must have an implementation that can create the archive in the specified format, (natively or by calling a shell command), and which can calculate the byte offsets of each file. This must be a Java class that implements the IArchiveFormat interface.

