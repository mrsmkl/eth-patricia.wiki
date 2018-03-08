## Modified Geth

To be able to read any Ethereum block, and get for example storage data and merkle proofs, modified versions of geth and web3.js are needed.

```
git clone https://github.com/mrsmkl/go-ethereum
git clone https://github.com/mrsmkl/web3.js
```

Run geth with
```
./build/bin/geth --dev --ws --rpc --wsorigins "*" --datadir ~/testing console --unlock "0,1,2,3"
```
Create the extra accounts are send some ether to them to be able to test voting.

Test the voting contract (also used as simple token)
```
node testvote.js
```

## Installing Truebit

Install onchain and offchain interpreters from https://github.com/TrueBitFoundation/webasm-solidity and https://github.com/TrueBitFoundation/ocaml-offchain. Also https://github.com/TrueBitFoundation/emscripten-module-wrapper is needed.

To compile the tabulation program you need correctly configured emscripten, see https://gist.github.com/nolash/910ac3892d48d2e70232c997ffa9d55e for instructions.

Compile the program and contracts with
```
sh compile.sh
```

## Testing judges and running the tabulation program

The tests for custom judges and their monitors are in `testJudges.js`. But first the judges have to be deployed using `deployJudges.js`.

The tabulation program reads the election info from binary file `input.data`. It has the following 32 bytes components:
1. Token address
2. Voting contract address (just receives the transactions, probably can just be a random address)
3. Voting start block
4. Voting end block

To write the info returned by `testvote.js` to `input.data`, use something like
```
node writeargs.js '["c22F9baAf66190c0329F20c94a0fcEd4E6277232", "c22F9baAf66190c0329F20c94a0fcEd4E6277232", "675", "679"]' input.data
```

The tabulation program can be linked to Truebit runtime using command
```
node ~/emscripten-module-wrapper/prepare.js vote.js --memory-size=20
```

To test the program, go to the tmp directory created by above command, and enter the following commands:
```
cp ~/patricia/input.data .
touch output.data block_inst
~/ocaml-offchain/interpreter/wasm -m -input -file record.bin -file input.data -table-size 20 -stack-size 20 \
-memory-size 25 -wasm globals.wasm -file output.data -file block_inst \
-custom 200,_readBlockTransactions,$HOME/patricia/numtr.js  \
-custom 201,_readTransactionReceiver,$HOME/patricia/trreceiver.js \
-custom 202,_readTransactionSender,$HOME/patricia/trsender.js \
-custom 203,_readTransactionData,$HOME/patricia/trdata.js \
-custom 204,_readAccountStorage,$HOME/patricia/getstorage.js
```

Using the contract `vote.sol`, the tabulation task can be posted to Truebit. Have `app.js` from https://github.com/TrueBitFoundation/webasm-solidity running, and then use
```
node testDeploy.js
```
to see how this works.
