
Ахмеджанов Яків, ІПЗ-41

Лабораторна робота №1

## Лабораторна робота №2. Системні виклики для роботи з файловими дескрипторами

```bash
cd lab-02
gcc -Wall -Wextra -pedantic -o fd_demo fd_demo.c && ./fd_demo
gcc -Wall -Wextra -pedantic -o copy_file copy_file.c
./copy_file notes.txt notes-copy.txt && cmp notes.txt notes-copy.txt
```
