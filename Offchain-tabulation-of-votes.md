The offchain tabulator is written in C/C++ or Rust. There are the following special functions that can be used:
* `int blockTransactions(int i)`: returns the number of transactions for block numbered `i`
* `bytes20 transactionReceiver(int i, int j)`: the receiver of transaction with index `j` in block `i`
* `bytes20 transactionSender(int i, int j)`: the sender of transaction with index `j` in block `i`
* `bytes32 transactionData(int i, int j)`: first 32 bytes of transaction data for transaction `j` in block `i` (Should probably just include all of the data)
* `bytes32 accountStorage(int blk, bytes20 addr, bytes32 ptr)`: the storage in location `ptr` for address `addr` after block `blk`

Example program for tabulation: https://github.com/mrsmkl/eth-patricia/blob/master/vote.cc

Actually the special instructions in Truebit are implemented using the file system for passing arguments, so simple wrappers are needed, see https://github.com/mrsmkl/eth-patricia/blob/master/info.cc


