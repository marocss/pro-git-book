# 1 Getting Started
## 1.1 About Version Control
Background on version control tools, how to get Git running on the system, how to get it set up. The chapter explains why Git is around, why use it, and how to set it up. 

### About Version Control
Version control is a system that records changes to a file or set of files over time so that you can recall specific versions later. Can be used on any type of file.  
It allows files to be reverted back to previous state, revert the entire project back to a previous state, compare changes over time, see who last modified something, who introduced an issue and when, and more.  

#### Local Version Control Systems 
People usually copy files into another directory as a version-control method. This approach is error prone.  
Programmers developed local VCSs that had a simple database that kept all the changes to files under revision control.  

![local-version-control-diagram](./assets/local.png)

One of the most popular tools was `RCS`. [`RCS`](https://www.gnu.org/software/rcs/) works by keeping patch sets (difference between files) in a special format on disk. It can then re-create what any file looked like at any point in time by adding up all the patches.  

#### Centralized Version Control Systems
Another major issue is that people need to collaborate with developers on other systems. Centralized Version Control Systems were developed to deal with this problem. These systems (`CVS`, `Subversion`, and `Perforce`) have a single server that contains all the versioned files, and a number of clients that check out files from that central place. 

![centralized-version-control-diagram](./assets/centralized.png)

Everyone knows to a certain degree what everyone else on the project is doing. Administrators have fine-grained control over who can do what. It is easier to administer a CVCS than it is to deal with local databases on every client.  
It also has downsides. The centralized server represents a single point of failure. If server goes down, in that period nobody can collaborate or save versioned changes to anything they're working on. If the hard disk the central database is on becomes corrupted, with no proper backups, everything is lost, except single snapshots people have on their local machines. Local VCSs suffer from the same problem.  

#### Distributed Version Control Systems
In a Distributed Version Control System (DVCS) (`Git`, `Mercurial` or `Darcs`), clients don't need to check the latest snapshot of the files; they fully mirror the repository, including its full history. If any server dies, and these systems that were collaborating via that server, any of the client repositories can be copied back to the server to restore it. Every clone is a full backup of all the data.  

![distributed-version-control-diagram](./assets/distributed.png)

Many of these systems deal pretty well with having several remote repositories they can work with, enabling simultaneous collaboration among different groups in multiple ways within the same project. This allows several types of workflowes that aren't possible in centralized systems, such as hierarchical models.  

## 1.2 A Short History of Git
### A Short History of Git
The Linux kernel is an open-source software project of fairly large scope. In the early years (1991-2002) changes to the software were passed around as patches and archived files. In 2002, the project began using BitKeeper (a proprietary DVCS).  
In 2005, the relationship between the community that developed the Linux kernel and the commercial company that developed BitKeeper broke down, and the tool's free-of-charge status was revoked. This prompted the Linux development community (in particular Linus Torvalds, creator of Linux) to develop their own tool. Some of the new goals for the new system:  
* Speed
* Simple design 
* Strong support for non-linear development (thousands of parallel branches)
* Fully distributed
* Able to handle large projects like the Linux kernel efficiently (speed and data size)  
Since its birth in 2005, Git has evolved and matured to be easy to use and yet retain these initial qualities.  

## 1.3 What is Git?
### What is Git?
Even though Git's user interface is fairly similar to other VCSs, Git stores and thinks about information in a very different way.  

#### Snapshots, Not Differences
The major difference is the way Git thinks about its data. Most other systems store information as a list of file-based changes. Other systems think of the information they store as a set of files and changes made to each file over time (commonly described as _delta-based_ version control)

![storing-data-as-changes-to-a-base-version-of-each-file](./assets/deltas.png)

Git thinks of its data as a series of snapshots of a miniature filesystem. Every time you commit, or save the state of the project, Git basically takes a picture of what all your files look like at that moment and stores a reference to that snapshot. To be efficient, if files have not changed, Git doesn't store the file again, just a link to the previous identical file it has already stored. Git thinks about its data more like a **stream of snapshots**.

![storing-data-as-snapshots-of-the-project-over-time](./assets/snapshots.png)

This is an important distinction between Git and other VCSs. It makes Git reconsider almost every aspect of version control. This makes Git more like a mini filesystem with some incredibly powerful tools built on top of it, rather than simply a VCS. More on the benefits of thinking about data this way in [Git Branching](https://git-scm.com/book/en/v2/ch00/ch03-git-branching).

#### Nearly Every Operation Is Local
Most operations in Git need only local files and resources to operate, unlike other CVCS where most operations have network latency overhead. Because the entire history of the project is on the local disk, most operations seem almost instantaneous.  
To browse the project history, Git doesn't need to go out to the server to get the history, it simply reads it directly from the local database. To see the changes between the current version of a file and the file a month ago, Git can look up the file a month ago and do a local difference calculation, instead of having to either ask a remote server to do it or pull an older version of the file from the remote server to do it locally.  
This means you can do things even offline or off VPN. You can commit until you get to a network connection to upload. If you can't get your VPN client working properly, you can still work. In Perforce, you can't do much when you are not connected to the server. In Subversion and CVS, you can edit files, but can't commit to your database.  
