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


