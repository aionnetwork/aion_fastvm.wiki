The demonstration shows you how to compile smart contracts using the provided compiler.

1. Open the terminal, and create a folder named `demo`.

```bash
mkdir demo
cd demo
```

2. Run the following command to generate an example contract

```bash
echo "pragma solidity ^0.4.10;

contract Math {

    function sum(uint n) returns (uint) {
        uint s = 0;
        for (uint i = 1; i <= n; i++) {
            s += i;
        }
        return s;
    }
}" > Math.sol
```

3. Compile the smart contract.

```bash
/path/to/aion_fastvm/dist/solc --abi --bin Math.sol
```

4. The ABI and binary will be displayed on your console.