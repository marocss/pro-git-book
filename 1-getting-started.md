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

#### Git Has Integrity
Everything in Git is checksummed before being stored and is referred to by that checksum. It's impossible to change contents without Git knowing about it. Built into Git’s lowest levels and integral to Git's philosophy. Git detects lost information in transit or file corruption.  
Git uses the SHA-1 hash: a 40-character hexadecimal string composed of hexadecimal characters and calculated based on file contents or a directory structure. Example of a SHA-1 hash:  
`24b9da6552252987aa493b52f8696cd6d3b00373`  
Git stores everything in its database not by file name but by the hash value of its contents. 

#### Git Generally Only Adds Data
Nearly all actions add data to the Git database. It is hard to get the system to do something that can't be undoable or make it erase data. You can lose uncommitted changes but after you commit a snapshot it is difficult to lose, especially if the database is regularly pushed to another repository.  
This makes experimentation easy and enjoyable. More on how Git stores its data and how to recover what seems lost in [Undoing Things](https://git-scm.com/book/en/v2/ch00/_undoing).  

#### The Three States
Important — Git has three main states that files can reside in: _modified_, _staged_, and _committed_:  
* Modified: file was changed but not committed to the database.  
* Staged: a modified file in its current version marked to go into the next commit snapshot.  
* Committed: all data is safely stored in the local database.  
The three main sections of a Git project: the working tree, the staging area and the Git directory. 

![working-tree_staging-area_git-directory](./assets/areas.png)

The working tree is a single checkout of one version of the project. Files are pulled out of the compressed database in the Git directory and placed on disk to be used and manipulated.  
The staging area is a file, generally in the Git directory, that stores information about what will go into your next commit. Its technical name in Git parlance is the "index".  
The Git directory is where Git stores the metadata and object database for the project. The most important part of Git, and what is copied when you clone a repository from another computer.  
Basic Git workflow:  
1. Modify files in the working tree.
2. Selectively stage the changes to be a part of the next commit, which adds _only_ those changes to the staging area.
3. Commit, taking the files that are in the staging area and storing that snapshot permanently to the Git directory.  
A file in the Git directory is considered a _committed_ file. If its modified and added to the staging area it is _staged_. If it was changed since it was checked out but has not been staged it is _modified_. More about these states in [Git Basics](https://git-scm.com/book/en/v2/ch00/ch02-git-basics-chapter).

## 1.4 The command Line
### The Command Line
The command line is the only place you can run _all_ Git commands. A GUI is a matter of personal taste but all users will have the command line tools installed and available.  
Prerequisites are knowing how to open the Terminal in macOS or Command Prompt or PowerShell in Windows. 

## 1.5 Installing Git
### Installing Git
You can either install as a package or via another installer, or download the source code and compile it yourself. Even if it is already installed, it is a good idea to update to the latest version.  
> This book was written using Git version 2. Since Git is quite excellent at preserving backwards compatibility, any recent version should work just fine. Though most of the commands we use should work even in ancient versions of Git, some of them might not or might act slightly differently.

#### Installing on Linux
You can generally install via binary installer through the package management tool that comes with your distribution. On Fedora (or any closely-related RPM-based distribution, such as RHEL or CentOS) for example:  
`sudo dnf install git-all`  

On a Debian-based distribution, such as Ubuntu:  
`sudo apt install git-all`  

More instructions for installing on several different Unix distributions: https://git-scm.com/download/linux.

#### Installing on macOS
The easiest way is probably installing the Xcode Command Line Tools. You can do this by simply trying to run `git` from the Terminal for the first time.  
`git --version`  
If not installed, it will prompt you to install it.  
A macOS Git installer is maintained and available at https://git-scm.com/download/mac.

#### Installing on Windows 
The most official build is available at https://git-scm.com/download/win. It is a project called Git for Windows, which is separate from Git itself. More information: https://gitforwindows.org.  
For an automated installation use the [Git Chocolatey package](https://community.chocolatey.org/packages/git) (community-maintained).  

#### Installing from Source
It may be useful to install Git from source because you'll get the most recent version. Binary installers tend to be a bit behind.  
For this installation the folliwing libraries that Git depends on are needed: autotools, curl, zlib, openssl, expat, and libiconv.  
```
sudo dnf install dh-autoreconf curl-devel expat-devel gettext-devel \
  openssl-devel perl-devel zlib-devel

sudo apt-get install dh-autoreconf libcurl4-gnutls-dev libexpat1-dev \
  gettext libz-dev libssl-dev
```

In order to be able to add the documentation in various formats, these additional dependecies are required:  
```
sudo dnf install asciidoc xmlto docbook2X

sudo apt-get install asciidoc xmlto docbook2x
```
> Users of RHEL and RHEL-derivatives like CentOS and Scientific Linux will have to enable the EPEL repository to download the docbook2X package.

If Debian-based, `install-info` is also needed.
`sudo apt-get install install-info `

If RPM-based, `getopt` package is also needed.
`sudo dnf install getopt`

Additionally, if using Fedora/RHEL/RHEL-derivatives: 
`sudo ln -s /usr/bin/db2x_docbook2texi /usr/bin/docbook2x-texi`
due to binary name differences.

With all the necessary dependencies the latest tagged release can be found at:  
* [kernel.org site](https://www.kernel.org/pub/software/scm/git)  
* [GitHub](https://github.com/git/git/tags)  

Compile and install: 
```
tar -zxf git-2.8.0.tar.gz
cd git-2.8.0
make configure
./configure --prefix=/usr
make all doc info
sudo make install install-doc install-html install-info
```

After this it's possible to get Git via Git itself for updates:    
`git clone https://git.kernel.org/pub/scm/git/git.git`

## 1.6 First-Time Git Setup
### First-Time Git Setup
You should have to customize your Git environment only once. The customization stays the same between upgrades. You can change them at any time.  
Git comes with the `git config` tool to get and set configuration variables that control how Git looks and operates.