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
