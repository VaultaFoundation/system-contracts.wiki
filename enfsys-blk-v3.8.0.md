# Validating `enfsys.blk` `v3.8.0` system contracts 

### CheckSums
Checksums from build using CDT v4.1.0 and EOS System Contracts v3.8.0-rc1
- 105aabeae706beaba2d31a8e6466bf8345f0cb7583fddb59411e905112ae163f eosio.system.abi
- 3aba4db19e43fc171ebdf615e886077c89ee46411d1b127b2aa8ad4e118a7e95 eosio.system.wasm

Checksum from applied ABI
- e3b0c44298fc1c149afbf4c8996fb92427ae41e4649b934ca495991b7852b855 on-chain ABI  


#### General Look at MSIG
  - KYLIN 
    - `cleos -u https://api.kylin.alohaeos.com multisig review spacerang.gm enfsys.blk | cut -c1-40`
    - https://unicove.com/en/kylin/msig/spacerang.gm/enfsys.blk
  - MAINNET `cleos -u https://eos.api.eosnation.io multisig review proposer.enf enfsys.blk | cut -c1-40`
  - look for three actions `setabi`, `setcode`, and `denyhashadd` see json example below
#### CDT
  - Must use [CDT tagged as v4.1.0](https://github.com/AntelopeIO/cdt/tree/v4.1.0)
  - Verify version of CDT with `cdt-cpp -version`
  - If needed build CDT from source [Full Instructions](https://github.com/antelopeio/cdt)
    - `git clone https://github.com/AntelopeIO/cdt.git`
    - `cd cdt && git checkout v4.1.0 && mkdir build && cd build`
    - `cmake ..`
    - `make -j 3 # note if this fails try make -j 1` 
#### System Contracts 
  - Build System Contracts [Full Instructions](https://github.com/eosnetworkfoundation/eos-system-contracts.git)
    - `git clone https://github.com/eosnetworkfoundation/eos-system-contracts.git`
    - `cd eos-system-contracts && git checkout v.3.8.0-rc1 && mkdir build && cd build`
    - `cmake -DCMAKE_BUILD_TYPE=Release -DBUILD_TESTS=OFF ..`
    - `make -j 3 # note if this fails try make -j 1`
#### Calculate Hashes
  - `sha256sum contracts/eosio.system/eosio.system.*` Run from eos-system-contracts `build` directory
  - record hashes 
- Validate Code 
  - KYLIN 
     - get the hash from unicove URL or via cleos, and validate 

```
cleos -u https://api.kylin.alohaeos.com multisig review spacerang.gm enfsys.blk | jq '.transaction.actions[0].data.code' | xxd -r -p | sha256sum -
echo "3aba4db19e43fc171ebdf615e886077c89ee46411d1b127b2aa8ad4e118a7e95 contracts/eosio.system/eosio.system.wasm" | sha256sum  --check
```

  - MAINNET `cleos -u https://eos.api.eosnation.io multisig review proposer.enf enfsys.blk | cut -c1-40`


### JSON Example of MSIG
```json
{
  "proposer": "proposer.enf",
  "proposal_name": "enfsys.blk",
  "transaction_id": "ad7c540b08a8db6091f
  "packed_transaction": "a1444c689e4dfa1
  "earliest_exec_time": null,
  "transaction": {
    "expiration": "2025-06-13T15:32:49",
    "ref_block_num": 19870,
    "ref_block_prefix": 1169825274,
    "max_net_usage_words": 0,
    "max_cpu_usage_ms": 0,
    "delay_sec": 0,
    "context_free_actions": [],
    "actions": [{
        "account": "eosio",
        "name": "setcode",
        "authorization": [{
            "actor": "eosio",
            "permission": "active"
          }
        ],
        "data": {
          "account": "eosio",
          "vmtype": 0,
          "vmversion": 0,
          "code": "0061736d0100000001c60
        },
        "hex_data": "0000000000ea3055000
      },{
        "account": "eosio",
        "name": "setabi",
        "authorization": [{
            "actor": "eosio",
            "permission": "active"
          }
        ],
        "data": {
          "account": "eosio",
          "abi": "0e656f73696f3a3a616269
        },
        "hex_data": "0000000000ea3055c2f
      },{
        "account": "eosio",
        "name": "denyhashadd",
        "authorization": [{
            "actor": "eosio",
            "permission": "active"
          }
        ],
        "data": "2c7961964f7136dd433e743
        "hex_data": "2c7961964f7136dd433
      }
    ]
  }
}
```

