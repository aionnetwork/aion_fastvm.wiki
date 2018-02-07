In this demonstration, we show you how to embed the Aion FastVM into your C/C++/Java program.

### Build the library

You can get the shared libraries, which can be linked to your program later, via the following steps:

```
sudo apt install build-essential llvm-4.0-dev
git clone https://github.com/aionnetwork/aion_fastvm
cd aion_fastvm
make
```

### Integrate

1. Create a folder named `demo` and open a terminal in that folder.

2. Make a file named `main.cpp` and copy the following example code.

```c++
#include <stddef.h>
#include <stdint.h>
#include <stdio.h>
#include <inttypes.h>

#include <evm.h>
#include <evmjit.h>

int account_exists(
        struct evm_context* context,
        const struct evm_address* address)
{
    return 0;
}

void get_balance(
        struct evm_word* result,
        struct evm_context* context,
        const struct evm_address* addr)
{

}

size_t get_code(
        const uint8_t** result_code,
        struct evm_context* context,
        const struct evm_address* address)
{
    return 0;
}

void get_storage(
        struct evm_word* result,
        struct evm_context* context,
        const struct evm_address* address,
        const struct evm_word* key)
{
}

void set_storage(
        struct evm_context* context,
        const struct evm_address* address,
        const struct evm_word* key,
        const struct evm_word* value)
{
}

void selfdestruct(
        struct evm_context* context,
        const struct evm_address* address,
        const struct evm_address* beneficiary)
{
}

void call(
        struct evm_result* result,
        struct evm_context* context,
        const struct evm_message* msg)
{
}

void get_tx_context(
        struct evm_tx_context* result,
        struct evm_context* context)
{
}

void get_block_hash(
        struct evm_hash* result,
        struct evm_context* context,
        int64_t number)
{
}

void log(
        struct evm_context* context,
        const struct evm_address* address,
        const uint8_t* data,
        size_t data_size,
        const struct evm_word topics[],
        size_t topics_count)
{
}

struct evm_context_fn_table ctx_fn_table = {
        account_exists,
        get_storage,
        set_storage,
        get_balance,
        get_code,
        selfdestruct,
        call,
        get_tx_context,
        get_block_hash,
        log
};

int main(int argc, char **argv) {
    // create a vm instance
    struct evm_instance* instance = evmjit_create();

    // prepare the code
    uint8_t const code[] = {
            0x60, 0x01, // push 0x01
            0x60, 0x02, // push 0x02
            0x01 // add
    };
    const size_t code_size = sizeof(code);
    struct evm_hash code_hash = {
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8,
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8
    };

    // prepare the input, value, and gas
    uint8_t const input[] = { };
    struct evm_word value = { };
    int64_t gas = 200000;

    // prepare the context and message
    struct evm_context ctx = { &ctx_fn_table };
    struct evm_address address = {
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8,
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8
    };
    struct evm_address caller = {
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8,
            1, 2, 3, 4, 5, 6, 7, 8, 1, 2, 3, 4, 5, 6, 7, 8
    };
    struct evm_message msg = {
            address,
            caller,
            value,
            input,
            sizeof(input),
            code_hash,
            gas,
            0
    };

    // run the vm
    struct evm_result result = instance->execute(
            instance,
            &ctx,
            EVM_AION,
            &msg,
            code,
            code_size
    );
    printf("Energy used: %" PRId64 "\n", gas - result.gas_left);
    printf("Energy left: %" PRId64 "\n", result.gas_left);
    printf("Output size: %zd\n", result.output_size);
    printf("Output: ");
    size_t i = 0;
    for (i = 0; i < result.output_size; i++) {
        printf("%02x ", result.output_data[i]);
    }
    printf("\n");

    // release resources
    if (result.release) {
        result.release(&result);
    }
    instance->destroy(instance);

    return 0;
}
```

3. In the terminal, compile and run your program.
```
export FASTVM_HOME=/path/to/aion_fastvm
g++ -I${FASTVM_HOME}/include main.cpp -L${FASTVM_HOME}/dist -levmjit
LD_LIBRARY_PATH=${FASTVM_HOME}/dist ./a.out
```

### Java binding

You can also integrate the Aion FastVM into your Java program via JNI. The `Callback` and `FastVM` classes are provided [here](https://github.com/aionnetwork/aion_fastvm/tree/master/modFastVM/src/org/aion/fastvm).

To build the JNI wrapper, run
```
make jni
```