The offchain tabulator is written in C/C++ or Rust. There are the following special functions that can be used:
* `int blockTransactions(int i)`: returns the number of transactions for block numbered `i`
* `bytes20 transactionReceiver(int i, int j)`: the receiver of transaction with index `j` in block `i`
* `bytes20 transactionSender(int i, int j)`: the sender of transaction with index `j` in block `i`
* `bytes32 transactionData(int i, int j)`: first 32 bytes of transaction data for transaction `j` in block `i` (Should probably just include all of the data)
* `bytes32 accountStorage(int blk, bytes20 addr, bytes32 ptr)`: the storage in location `ptr` for address `addr` after block `blk`

Example program for tabulation: https://github.com/mrsmkl/eth-patricia/blob/master/vote.cc

Actually the special instructions in Truebit are implemented using the file system for passing arguments (this is needed for being able to pass arbitrarily large data, not really needed for this application), so simple wrappers are needed, see https://github.com/mrsmkl/eth-patricia/blob/master/info.cc.

The checking of these instructions onchain can be done by custom judges. Simple custom judges can be implemented using
https://github.com/mrsmkl/webasm-solidity/blob/generic_custom/contracts/custom.sol.
The `work` method should call the contract https://github.com/mrsmkl/eth-patricia/blob/master/store.sol which is used for mirroring the Ethereum blocks. The solvers and verifiers have to monitor this contract, and if required, upload data to the mirroring contract (for internal messaging, some kind of data base might be needed, this data is submitted to the custom judge using the `submitProof` method). Also the offchain interpreter needs access to this data, the simplest way to implement this are scripts that use web3.js to query the contract.

To be able to upload information about Ethereum blocks into blockchain, it is convenient to have a version of geth that can be queried via RPC to get needed merkle proofs:
https://github.com/mrsmkl/go-ethereum. Also web3.js has to be extended to include these RPC calls:
https://github.com/mrsmkl/web3.js.

To wrap everything up, there has to be a contract that manages the votes. It can start offchain tabulation tasks and submit them to Truebit. Example of what this looks like for scrypt verification: https://github.com/mrsmkl/scrypt-interactive/blob/master/tools/contract.sol

