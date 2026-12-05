# Linux-IPC--Pipes
Linux-IPC-Pipes


# Ex03-Linux IPC - Pipes

# AIM:
To write a C program that illustrate communication between two process using unnamed and named pipes

# DESIGN STEPS:

### Step 1:

Navigate to any Linux environment installed on the system or installed inside a virtual environment like virtual box/vmware or online linux JSLinux (https://bellard.org/jslinux/vm.html?url=alpine-x86.cfg&mem=192) or docker.

### Step 2:

Write the C Program using Linux Process API - pipe(), fifo()

### Step 3:

Testing the C Program for the desired output. 

# PROGRAM:

## C Program that illustrate communication between two process using unnamed pipes using Linux API system calls


#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <string.h>
#include <sys/types.h>
#include <sys/wait.h>

int main() {
    int fd[2];
    pid_t pid;
    char message[] = "Hello Child Process";
    char buffer[100];

    pipe(fd);

    pid = fork();

    if (pid == 0) {
        close(fd[1]);

        read(fd[0], buffer, sizeof(buffer));

        printf("Child received: %s\n", buffer);

        close(fd[0]);
        exit(0);
    }
    else {
        close(fd[0]);

        write(fd[1], message, strlen(message) + 1);

        close(fd[1]);

        wait(NULL);

        printf("Parent process completed\n");
    }

    return 0;
}


## OUTPUT
<img width="407" height="162" alt="image" src="https://github.com/user-attachments/assets/b3d2c79a-9d5c-446b-aa8e-9ce31efbb1a7" />


## C Program that illustrate communication between two process using named pipes using Linux API system calls

#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
#include <sys/types.h>
#include <sys/stat.h>
#include <fcntl.h>
#include <string.h>
#include <sys/wait.h>

int main() {
    int fd;
    char message[] = "Hello Child Process";
    char buffer[100];

    mkfifo("myfifo", 0666);

    pid_t pid = fork();

    if (pid == 0) {
        fd = open("myfifo", O_RDONLY);

        read(fd, buffer, sizeof(buffer));

        printf("Child received: %s\n", buffer);

        close(fd);
        exit(0);
    }
    else {
        fd = open("myfifo", O_WRONLY);

        write(fd, message, strlen(message) + 1);

        close(fd);

        wait(NULL);

        printf("Parent process completed\n");

        unlink("myfifo");
    }

    return 0;
}



## OUTPUT
<img width="410" height="107" alt="image" src="https://github.com/user-attachments/assets/f78f129a-c6df-4894-873d-9bacfa07409e" />


# RESULT:
The program is executed successfully.
