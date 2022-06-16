## init.c

user/init.c
```
// init: The initial user-level program

#include "kernel/types.h"
#include "kernel/stat.h"
#include "kernel/spinlock.h"
#include "kernel/sleeplock.h"
#include "kernel/fs.h"
#include "kernel/file.h"
#include "user/user.h"
#include "kernel/fcntl.h"

char *argv[] = { "sh", 0 };

int
main(void)
{
  int pid, wpid;

  if(open("console", O_RDWR) < 0){ // Turn on the console device
    mknod("console", CONSOLE, 0); // If opening fails, the device is created as file number 0 (stdin).
    open("console", O_RDWR);
  }
  dup(0);  // stdout // copy stdin to stdout
  dup(0);  // stderr // copy stdin to stderr

  for(;;){
    printf("init: starting sh\n");
    pid = fork(); // fork make a sub-trip
    if(pid < 0){
      printf("init: fork failed\n");
      exit(1);
    }
    if(pid == 0){
      exec("sh", argv); // Replace the substroke with sh (shell)
      printf("init: exec sh failed\n");
      exit(1);
    }

    for(;;){ // Wait for the shell process to exit before starting another shell
      // this call to wait() returns if the shell exits,
      // or if a parentless process exits.
      wpid = wait((int *) 0);
      if(wpid == pid){
        // the shell exited; restart it.
        break;
      } else if(wpid < 0){
        printf("init: wait returned an error\n");
        exit(1);
      } else {
        // it was a parentless process; do nothing.
      }
    }
  }
}
```

## Fork

The fork() function is defined in proc.c, where np = allocproc() will allocate a new subroutine, and then copy it through uvmcopy(p->pagetable, np->pagetable, p->sz).

kernel/proc.c
```
// Create a new process, copying the parent.
// Sets up child kernel stack to return as if from fork() system call.
int
fork(void)
{
  int i, pid;
  struct proc *np;
  struct proc *p = myproc();

  // Allocate process.
  if((np = allocproc()) == 0){ // Allocate a new sub-trip
    return -1;
  }

  // Copy user memory from parent to child.
  if(uvmcopy(p->pagetable, np->pagetable, p->sz) < 0){ // Copy the paging table to the substroke.
    freeproc(np);
    release(&np->lock);
    return -1;
  }
  np->sz = p->sz; // The child stroke is the same size as the parent stroke

  // copy saved user registers.
  *(np->trapframe) = *(p->trapframe); // The scratchpad is also the same

  // Cause fork to return 0 in the child.
  np->trapframe->a0 = 0; // The return value of the fork of the child itinerary should be 0 (note that the return value of the parent itinerary has not been modified)

  // increment reference counts on open file descriptors.
  for(i = 0; i < NOFILE; i++)
    if(p->ofile[i])
      np->ofile[i] = filedup(p->ofile[i]); // Copy file table
  np->cwd = idup(p->cwd); // Copy cwd current directory 

  safestrcpy(np->name, p->name, sizeof(p->name)); // copy name

  pid = np->pid;

  release(&np->lock);

  acquire(&wait_lock);
  np->parent = p;
  release(&wait_lock);

  acquire(&np->lock);
  np->state = RUNNABLE; // Set the substroke to RUNNABLE
  release(&np->lock);

  return pid;
}

```

With the fork() function, we can create a child itinerary that is almost identical to the parent itinerary. Then through exec(), we can load any executable file (ELF format) we want to load, let's look at the source code of exec().

kernel/exec.c
```
#include "types.h"
#include "param.h"
#include "memlayout.h"
#include "riscv.h"
#include "spinlock.h"
#include "proc.h"
#include "defs.h"
#include "elf.h"

static int loadseg(pde_t *pgdir, uint64 addr, struct inode *ip, uint offset, uint sz);

int
exec(char *path, char **argv)
{
  char *s, *last;
  int i, off;
  uint64 argc, sz = 0, sp, ustack[MAXARG+1], stackbase;
  struct elfhdr elf;
  struct inode *ip;
  struct proghdr ph;
  pagetable_t pagetable = 0, oldpagetable;
  struct proc *p = myproc();

  begin_op();

  if((ip = namei(path)) == 0){ // Get the inode ptr (ip) corresponding to the path ELF file
    end_op();
    return -1;
  }
  ilock(ip);

  // Check ELF header
  if(readi(ip, 0, (uint64)&elf, 0, sizeof(elf)) != sizeof(elf)) // read the inode
    goto bad;
  if(elf.magic != ELF_MAGIC) // Fail if not ELF
    goto bad;

  if((pagetable = proc_pagetable(p)) == 0) // allocation page table
    goto bad;

  // Load program into memory.
  for(i=0, off=elf.phoff; i<elf.phnum; i++, off+=sizeof(ph)){
    if(readi(ip, 0, (uint64)&ph, off, sizeof(ph)) != sizeof(ph))
      goto bad;
    if(ph.type != ELF_PROG_LOAD)
      continue;
    if(ph.memsz < ph.filesz)
      goto bad;
    if(ph.vaddr + ph.memsz < ph.vaddr)
      goto bad;
    uint64 sz1;
    if((sz1 = uvmalloc(pagetable, sz, ph.vaddr + ph.memsz)) == 0) // Allocate memory for each ELF segment
      goto bad;
    sz = sz1;
    if(ph.vaddr % PGSIZE != 0)
      goto bad;
    if(loadseg(pagetable, ph.vaddr, ip, ph.off, ph.filesz) < 0) // Load each segment into memory (loadseg finds the physical address of the allocated memory with walkaddr, writes each page of the ELF segment at this address, reads from the file with readi)
      goto bad; 
  }
  iunlockput(ip);
  end_op();
  ip = 0;

  p = myproc();
  uint64 oldsz = p->sz;

  // Allocate two pages at the next page boundary. 
  // Use the second as the user stack.  
  sz = PGROUNDUP(sz);
  uint64 sz1;
  if((sz1 = uvmalloc(pagetable, sz, sz + 2*PGSIZE)) == 0)
    goto bad;
  sz = sz1;
  uvmclear(pagetable, sz-2*PGSIZE);
  sp = sz;
  stackbase = sp - PGSIZE;

  // Push argument strings, prepare rest of stack in ustack. push the argv string on the stack
  for(argc = 0; argv[argc]; argc++) {
    if(argc >= MAXARG)
      goto bad;
    sp -= strlen(argv[argc]) + 1;
    sp -= sp % 16; // riscv sp must be 16-byte aligned
    if(sp < stackbase)
      goto bad;
    if(copyout(pagetable, sp, argv[argc], strlen(argv[argc]) + 1) < 0) // Leave if the copy fails
      goto bad;
    ustack[argc] = sp;
  }
  ustack[argc] = 0;

  // push the array of argv[] pointers. Metrics pushed into argv
  sp -= (argc+1) * sizeof(uint64);
  sp -= sp % 16;
  if(sp < stackbase)
    goto bad;
  if(copyout(pagetable, sp, (char *)ustack, (argc+1)*sizeof(uint64)) < 0)
    goto bad;

  // arguments to user main(argc, argv)
  // argc is returned via the system call return
  // value, which goes in a0.
  p->trapframe->a1 = sp; // set up a1=argv

  // Save program name for debugging.
  for(last=s=path; *s; s++)
    if(*s == '/')
      last = s+1;
  safestrcpy(p->name, last, sizeof(p->name));
    
  // Commit to the user image.
  oldpagetable = p->pagetable; // Note：oldpagetable points to the process at the time of fork, which has now been replaced by a new process。
  p->pagetable = pagetable;
  p->sz = sz;
  p->trapframe->epc = elf.entry;  // initial program counter = main (The entry point is main)
  p->trapframe->sp = sp; // initial stack pointer
  proc_freepagetable(oldpagetable, oldsz);

  return argc; // this ends up in a0, the first argument to main(argc, argv)

 bad:
  if(pagetable)
    proc_freepagetable(pagetable, sz);
  if(ip){
    iunlockput(ip);
    end_op();
  }
  return -1;
}

```

By tracing the code of init, fork() and exec(), this article should give the reader an understanding of how xv6 loads the ELF executable and executes those mechanisms.

Refence : 
> https://github.com/riscv2os