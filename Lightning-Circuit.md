1. run ```get-libsnark``` to pull libsnark from github.com. Notet that "prepare-depends.sh not found error" will appear, just ignore it.
2. checkout the version when lightning_circuit was generated. 

```cd depsrc/libsnark/ && git checkout 746ade7ce0f30a6f6e612e50450294c8e7ade9a4``` 

Then prepare-depends.sh appears.

3. Comment git pull in get-libsnark
4. run ```get-libsnark``` again
5. make && ./test