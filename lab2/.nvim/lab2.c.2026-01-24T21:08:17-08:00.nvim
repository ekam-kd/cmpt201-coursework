#define _POSIX_C_SOURCE 200809L
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <sys/wait.h>
#include <unistd.h>

int main(void) {
  char *buff = NULL;
  size_t size = 0;
  ssize_t num_char;

  while (1) {
    printf("Enter programs to run (type 'stop' to exit): ");
    num_char = getline(&buff, &size, stdin);

    if (num_char == -1) {
      perror("getline failed");
      exit(EXIT_FAILURE);
    }

    if (strcmp(buff, "stop\n") == 0) {
      break;
    }

    buff[strcspn(buff, "\n")] = '\0';

    char path[1024];
    snprintf(path, sizeof(path), "/%s", buff);

    pid_t pid = fork();

    if (pid < 0) {
      perror("fork failed");
      break;
    }
    if (pid == 0) {
      // child
      execl(path, path, (char *)NULL);
      perror("execl failed");
      exit(EXIT_FAILURE);
    } else {
      // parent
      waitpid(pid, NULL, 0);
    }
  }

  free(buff);
  return 0;
}
