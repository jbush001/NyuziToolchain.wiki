1. Add build directory to path
    
        export PATH=.../NyuziToolchain/build/bin:$PATH

2. Generate random stream

        llvm-stress -size 1000 -o stress.ll
     
3. Run test

        llc -o - stress.ll

If this fails, isolate the failure using instructions in [[Debugging Backend Crashes with bugpoint]]

The following script will run this in a loop:

```bash
#!/bin/bash

while :
do
  SEED=$((65536*$RANDOM+$RANDOM))
  echo "$SEED"
  PROGLEN=$(($RANDOM % 2000))
  llvm-stress -seed=$SEED -o stress.ll -size=$PROGLEN
  if [ $? -ne 0 ]; then
    echo "llvm-stress failed"
    exit 1
  fi

  llc stress.ll
  if [ $? -eq 0 ]; then
      echo "PASS"
  else
      cp stress.ll fail$SEED.ll
  fi
done
```
