Any process can listen. In a third terminal, make a FIFO and read it:

```sh
mkfifo system/supervisor-listeners/mine.fifo
cat <> system/supervisor-listeners/mine.fifo
```

`<>` opens the FIFO for reading and writing. Plain `cat <` would exit at the first writer's close, and the next announcement would delete the FIFO. Sync in terminal 2, and the third terminal shows:

```text
store-91349-0 store opened
store-91349-0 request opened 01a26071-02b8-70b8-ac0d-8d97e5bfb5b9
store-88728-0 invocation opened 01a26071-02ba-746f-8c6c-585cd91c7e71
store-88728-0 record saved
store-88728-0 invocation closed 01a26071-02ba-746f-8c6c-585cd91c7e71
store-88728-0 record saved
store-88728-0 record saved
store-88728-0 request closed 01a26071-02b8-70b8-ac0d-8d97e5bfb5b9
store-88728-0 record saved
```

Each line is who announced, then what. `store-91349-0` is `sync`'s connection to the store, and `store-88728-0` is `serve`'s. A listener ignores the lines its own store announced. [[cite:announce]]
