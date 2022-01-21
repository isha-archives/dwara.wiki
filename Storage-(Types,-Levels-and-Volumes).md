This section describes how storage is represented in Dwara.

Storage Types
-------------

**Storage types** are the primary modes of storage - tape, disk and cloud. Dwara uses this information to determine how to access the storage category.

Volume Types
------------

Dwara uses **volumes** for representing units of storage. There are three types of volumes - physical, group and provisioned.

### Physical volumes

A physical volume corresponds to a physical tape or disk that can be mounted on the Dwara host. Each physical volume must be mapped to a group volume. An artifact is always stored on a physical volume in its entirety - that is to say, artifacts are never spanned or sharded across physical volumes. The system maintains an index of which artifacts are stored on which volumes. In fact, a volume can be removed from the system and stored offline, and at all times the **location** of all artifact copies can be tracked.

### Group volumes

A group volume is a logical grouping of physical volumes (sometimes called a pool). Actions cannot refer to physical volumes. Instead they must be configured to write to a group (or provisioned) volume. If more than one physical volume is available for writing in a group, then the system will decide which one to write the data to. Group volumes can be used to maintain physical segregation of data and to ensure copies of the same data are stored in geographically separate locations. They can also be used to ensure data which has sensitive or confidential content is stored separately from other data.

### Provisioned volumes

A provisioned volume is a unit of storage provisioned by a service external to Dwara. Provisioned volumes are primarily to allow cloud storage to be used. However a provisioned volume can actually be any local storage which is not managed by Dwara.

Storage Levels
--------------

The **storage levels** are block, file and object. Storage level means the level of abstraction between the process accessing the data, and the physical storage itself. Although these terms are well known, we give a brief overview of them here, since it is important to understand these concepts when configuring Dwara.

### Block Level

Block level storage provides direct access to the underlying physical medium, wherein a stream of data is written as a sequence of uniformly sized blocks. Tape is naturally a block level storage type due to its sequential nature. Disk can also be used as a block level storage type. When using block level storage there is no structure on the volume to store any metadata, such as file names and directory structures, so one usually converts the data to be written into an **[archive](18554339.html)** before writing it. In order to quickly find data on block level storage volumes we need to know the block offset at which each file was physically written.

### File Level

File level storage offers a layer of abstraction over block level access by the creation of a file system on the volume. A file system has the necessary structures to store a file's metadata, and consequently allows files to be accessed by path name alone. Disk is most commonly used as file level storage, with various file systems in use across the major operating systems. Some commonly used file systems are xfs, ext4 (Linux), ntfs, fat32 (windows), and HFS+, APFS (OSX). Tape can also be used as file level storage - in 2010, LTFS (Linear Tape File System) was introduced by IBM.

### Object Level

Object level storage offers a further layer of abstraction from the underlying physical volumes and is accessed via _provisioned volumes_. Here data is stored non-hierarchically as self-describing objects. Object storage is provided by a local or cloud service, and exposes an API that usually follows the AWS S3 API. The method and format that object storage uses to store data on its underlying physical volumes varies between services, and is normally hidden from the user.

Supporting new Storage Formats
------------------------------

Block level volumes are written to using archives. In order for Dwara to support accessing a block level volume it must have an implementation for reading and writing data in the specified archive format. This must be a Java class that implements the IArchiveFormat interface.