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

### 리셋
```
truffle migrate –reset
```

### 콘솔실행
```
truffle console --network development
```

### 스마트컨트랙트 실행
```

```