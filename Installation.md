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
2. Voting contract address (contains the transactions)
3. Voting start block
4. Voting end block

