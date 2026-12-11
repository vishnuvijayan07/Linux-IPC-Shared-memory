# Linux-IPC-Shared-memory
Ex06-Linux IPC-Shared-memory

# AIM:
To Write a C program that illustrates two processes communicating using shared memory.

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - Shared Memory

### Step 3:

Execute the C Program for the desired output. 

# PROGRAM:

## Write a C program that illustrates two processes communicating using shared memory.
```

#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/ipc.h>
#include <sys/shm.h>
#include <sys/wait.h>

#define TEXT_SZ 2048

struct shared_use_st {
    volatile int written;
    char some_text[TEXT_SZ];
};

int main() {
    int shmid;
    void *shared_memory;
    struct shared_use_st *shared_stuff;

    // Create shared memory
    shmid = shmget(IPC_PRIVATE,
                   sizeof(struct shared_use_st),
                   0666 | IPC_CREAT);

    if (shmid == -1) {
        perror("shmget failed");
        exit(EXIT_FAILURE);
    }

    printf("Shared memory id = %d\n", shmid);

    // Attach
    shared_memory = shmat(shmid, NULL, 0);

    if (shared_memory == (void *)-1) {
        perror("shmat failed");
        exit(EXIT_FAILURE);
    }

    printf("Memory attached at %p\n", shared_memory);

    shared_stuff = (struct shared_use_st *)shared_memory;
    shared_stuff->written = 0;

    pid_t pid = fork();

    if (pid < 0) {
        perror("fork failed");
        exit(EXIT_FAILURE);
    }

    if (pid == 0) {
        // Child - Consumer
        while (1) {
            while (shared_stuff->written == 0)
                usleep(100000);

            printf("Consumer received: %s\n",
                   shared_stuff->some_text);

            if (strcmp(shared_stuff->some_text, "end") == 0)
                break;

            shared_stuff->written = 0;
        }

        shmdt(shared_memory);
        exit(EXIT_SUCCESS);

    } else {
        // Parent - Producer
        char buffer[TEXT_SZ];

        while (1) {
            printf("Enter Some Text: ");
            fflush(stdout);

            if (fgets(buffer, TEXT_SZ, stdin) == NULL) {
                strcpy(buffer, "end");
            }

            buffer[strcspn(buffer, "\n")] = '\0';

            strncpy(shared_stuff->some_text,
                    buffer, TEXT_SZ - 1);
            shared_stuff->some_text[TEXT_SZ - 1] = '\0';

            shared_stuff->written = 1;

            printf("Producer sent: %s\n",
                   shared_stuff->some_text);

            if (strcmp(buffer, "end") == 0)
                break;

            while (shared_stuff->written == 1)
                usleep(100000);
        }

        wait(NULL);

        shmdt(shared_memory);
        shmctl(shmid, IPC_RMID, NULL);

        printf("Shared memory removed.\n");
    }

    return 0;
}

```




## OUTPUT
<img width="657" height="415" alt="image" src="https://github.com/user-attachments/assets/634e4e0e-f66e-4008-ad14-d54ba6740eb2" />


# RESULT:
The program is executed successfully.
