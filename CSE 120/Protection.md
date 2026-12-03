We're doing it different from the textbook to understand better

### Multics
Historically very important OS, not commercial. Unix drew heavy inspirations from Multics. Some guy wrote a paper on Multics protection, describes the design and mechanisms for protection, and reasoning behind the design choices (the why). Modern OS follow these footsteps.

## Principles
When we consider how to implement protection, we follow these principals
1. Permission rather than exclusion
	- Default is no access (will immediately discover if wrong)
	- if positive is a breach, better to have no true positives and opt for some false negative
2. Check every access to every object
	- Including every instruction and memory reference
3. Design is not secret
	- Linux is open source, and that should not make it insecure
4. Principle of least privilege
	- Only execute with the privileges you need to avoid mistakes
5. User interface to protection must be easy to use
	- If its hard for user to use the protection system, they will not use it and will instead find ways around it

## User
Protection starts with the concept or users, which user you are defines what programs you can execute and what files you can read/write.
- You can't do anything until you login
- Once you login, everything you do on the system is performed under your user id UID
- Every process runs under UID
- UID is basis for protection checks
	- Meaning every check checks the UID associated with the process to see if they have premission to open the file

#### Root & Administrator
The user root is special on Unix, it bypasses all protection checks in the kernel, and Administrator is the equivalent on windows.
- Recall principle of least privilege
- Always running as root can be dangerous
	- A mistake ca harm the system, rm will always remove a file
	- why we create user accounts even if you have root access
		- You only run as root when you need to modify the system
- If you have admin privileges on windows, then you are effectively always running on root unfortunately, so you need additional protection mechanisms, user account control

### setuid
also known as runas. You can set your UID to others via a syscall, so you can run processes as another user.

**su** - runs a shell with root privileges, authenticate using the password for the root user, effectively logging in as root, all child processes run with root privileges

**sudo** - runs a process with root privileges, authenticate using the user's password, they must be in the sudo group. Effectively running the process as setuid root. More precise than su since it is per-process

Android uses Linux as its underlying OS, but it is designed for only 1 user. So instead they use the user abstraction for apps. Each app has its own UID, all mechanisms for isolation, protection, and sharing implemented for users now applies to apps. Provide a user-based sandbox for each app.

## File System Protection
Every object, like files, directories, executables, devices, all has permissions stored in them. It is the static representation of permissions.
- The mechanism used to represent static permissions is the access control list (ACL)
- For each object or file, which users have access to it, and what rights do they have?
- Read/Write/Execute, or Unix: Owner/Group/Other
- Can be flexible: an arbitrary list of user + rights entries
- Windows has ACLs, Linux extended file attributes (xattrs)
Permissions are set when file is created, setting permissions need permissions, need to be owner or root. You can change it via syscall.
Windows does this better because they can specify different users to have different privileges, while on Linux it's just set once for whole device.

## Virtual Memory Protection
Address space defines permissions for a process under execution, it is the dynamic representation of permissions.
- The mechanism used to represent dynamic permissions in an address space are capabilities
- Capabilities are pointers (references) + rights
- Also known as descriptors, tokens, etc.
- Pointer identifies as an object
- rights determine what you can do with an object
Page table entries are our VM capabilities
- Every PTE determines what the process can do with that page
Recall check every access. When it comes to memory, this means to check every instruction execution, and to check every load/store.
- TLB uses PTE to check every memory access
- When CPU loads next instruction to execute, the TLB verifies that the instruction comes from a page that has the execution bit set.
- When CPU stores, same thing happens with write access.

## Protection Model
- Objects are what, subjects are who, actions are how
- logging in determines the subject the who
- objects in the file system are the what
- permissions are the actions how
A protection system dictates whether a given action performed by a given subject on a given object should be allowed

We do this with a table, with each person X each object, and value being the rights.
![[Pasted image 20261202183756.png]]


### ACL vs Capabilities
Capabilities are easier to transfer
- They are like keys, can handoff, does not depend on subject
- Very fast to check, TLB uses PTE to check every memory reference

ACLs are easier to use
- Object-centric, easy to grant, revoke
- to revoke, keep track of all subjects who have that capability, challenging problem
- Easier for users to express their protection goals
- but ACLs slow to check compared to capabilities

We should use both, there's no reason not to.
- Capabilities are derived from ACL
- let users express protection with ACL
- ACL slow to check, so bootstrap from ACL into capabilities
- capabilities are much faster to check and can check frequently

## Checking File Permissions
We need to check every access, but that means the OS needs to verify on every read or write. But checking file permissions is really expensive, scanning ACLs on every read and write is slow.
We optimize with the open. We bootstrap from an ACL to a capability, it turns the protection from the file system (static) into executing in a process (dynamic)
- When open is called, the OS checks UID for the process against the ACL for the file. This is just done once.
- Open returns a file descriptor, which is a capability, that is then passed to every call to read/write
- OS checks the descriptor every read/write to verify
	- valid descriptor, process can perform the action on the file
