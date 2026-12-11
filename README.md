
Ахмеджанов Яків, ІПЗ-41

Лабораторна робота №1

## Лабораторна робота №2. Системні виклики для роботи з файловими дескрипторами

```bash
cd lab-02
gcc -Wall -Wextra -pedantic -o fd_demo fd_demo.c && ./fd_demo
gcc -Wall -Wextra -pedantic -o copy_file copy_file.c
./copy_file notes.txt notes-copy.txt && cmp notes.txt notes-copy.txt
```

## Лабораторна робота №3. Керування життєвим циклом процесів

    cd lab-03
    gcc -Wall -Wextra -pedantic -o process_demo process_demo.c && ./process_demo
    gcc -Wall -Wextra -pedantic -o worker_children worker_children.c && ./worker_children
