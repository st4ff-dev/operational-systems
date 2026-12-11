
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
## Лабораторна робота №4. Потоки POSIX Threads

    cd lab-04
    gcc -Wall -Wextra -pedantic -pthread -o threads_demo threads_demo.c && ./threads_demo
    gcc -Wall -Wextra -pedantic -pthread -o sum_array sum_array.c && ./sum_array

## Лабораторна робота №5. Моделювання алгоритмів планування процесора

    cd lab-05
    gcc -Wall -Wextra -pedantic -o scheduler_sim scheduler_sim.c && ./scheduler_sim

## Лабораторна робота №6. Синхронізація потоків м'ютексами та семафорами

    cd lab-06
    gcc -Wall -Wextra -pedantic -pthread -o race_demo race_demo.c && ./race_demo
    gcc -Wall -Wextra -pedantic -pthread -o race_fixed race_fixed.c && ./race_fixed
    gcc -Wall -Wextra -pedantic -pthread -o semaphore_demo semaphore_demo.c && ./semaphore_demo
