### 소스코드 클론
```
git clone https://github.com/BanManJo/chainserver.git
```

### Ganache 실행
아래 사이트에서 다운로드 가능
```
https://www.trufflesuite.com/ganache
```

### 설정 확인
* truffle-config.js
```jsx
  networks: {
    development: {
     host: "127.0.0.1",     // Localhost (default: none)
     port: 7545,            // Standard Ethereum port (default: none)
     network_id: "*",       // Any network (default: none)
    },
 }
```

### 배포
```
truffle migrate --compile-all --reset --network development
```

#### 배포결과 예시
```
Compiling your contracts...
===========================
> Compiling ./contracts/Demo.sol
> Compiling ./contracts/Migrations.sol
> Artifacts written to /Users/simon/github/chainserver/build/contracts
> Compiled successfully using:
   - solc: 0.5.16+commit.9c3226ce.Emscripten.clang



Starting migrations...
======================
> Network name:    'development'
> Network id:      5777
> Block gas limit: 6721975 (0x6691b7)


1_initial_migration.js
======================

   Deploying 'Migrations'
   ----------------------
   > transaction hash:    0x120d1bc29a3e69b9d7f6c8ed8751e3def11e9d9aafdbbc7cc70bcf7d92af01a6
   > Blocks: 0            Seconds: 0
   > contract address:    0xccfC6DF05f5474D114AE2d0FFC987C9A3d537280
   > block number:        1
   > block timestamp:     1630734811
   > account:             0xAc3077Fe98142b42FcDA14f5aD2562Bfd701B37E
   > balance:             99.99616114
   > gas used:            191943 (0x2edc7)
   > gas price:           20 gwei
   > value sent:          0 ETH
   > total cost:          0.00383886 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:          0.00383886 ETH


2_deploy_demo.js
================

   Deploying 'Demo'
   ----------------
   > transaction hash:    0x77a0ce276cbcf0ed34cc39d1b90385da0a352fb2bd981d662905e4c518f37a72
   > Blocks: 0            Seconds: 0
   > contract address:    0x7Ba96Ff424F25Be69B8B2Ca31718Ec3930Db2EaE
   > block number:        3
   > block timestamp:     1630734811
   > account:             0xAc3077Fe98142b42FcDA14f5aD2562Bfd701B37E
   > balance:             99.991723
   > gas used:            179569 (0x2bd71)
   > gas price:           20 gwei
   > value sent:          0 ETH
   > total cost:          0.00359138 ETH


   > Saving migration to chain.
   > Saving artifacts
   -------------------------------------
   > Total cost:          0.00359138 ETH


Summary
=======
> Total deployments:   2
> Final cost:          0.00743024 ETH
```

### 리셋
```
truffle migrate –reset
```

### 리셋 예시
```
Compiling your contracts...
===========================
> Compiling ./contracts/Demo.sol
> Compilation warnings encountered:

    /Users/simon/github/chainserver/contracts/Demo.sol:13:3: Warning: Function state mutability can be restricted to pure
  function testing() public returns (string memory) {
  ^ (Relevant source part starts here and spans across multiple lines).

> Artifacts written to /Users/simon/github/chainserver/build/contracts
> Compiled successfully using:
   - solc: 0.5.16+commit.9c3226ce.Emscripten.clang

Network up to date.
```

### 콘솔실행
```
truffle console --network development
```

### 스마트컨트랙트 실행
* 트랜잭션 정보
```
$console) Demo.deployed().then(function(instance) { app = instance ;})
$console) app.testing({from: "0x9cA50CAd5137992ea840Ef74A26cDc4a9Ea943DA"})

0x9cA50CAd5137992ea840Ef74A26cDc4a9Ea943DA : Ganache 실행 후 이 부분을 본인의 Ganache Address로 변경.
```
* 결과
```
{ tx:
   '0x0d6e5d31587f31a0ac939739777ce8a69ae1f193e847ea7872fb87d9ad58576a',
  receipt:
   { transactionHash:
      '0x0d6e5d31587f31a0ac939739777ce8a69ae1f193e847ea7872fb87d9ad58576a',
     transactionIndex: 0,
     blockHash:
      '0x30023030d71201bb88302b9aab45c71190d5c6655e203a3c6445b13da1d80961',
     blockNumber: 9,
     from: '0x9ca50cad5137992ea840ef74a26cdc4a9ea943da',
     to: '0xe6ad9d6b400eed700fa6508f2a4cd936156d651d',
     gasUsed: 21721,
     cumulativeGasUsed: 21721,
     contractAddress: null,
     logs: [],
     status: true,
     logsBloom:
      '0x00000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000000',
     rawLogs: [] },
  logs: [] }
```

* 스마트컨트랙트 리턴 정보
```
$console) Demo.deployed().then(function(instance) {return instance.testing.call()})
```
* 결과
```
truffle(development)> Demo.deployed().then(function(instance) {return instance.testing.call()})
'hello world'
```