# NFT发行示例


## nft合约部署到链上

1. 构建合约

```bash
cd contracts/non-fungible-token
cargo build -p "non-fungible-token*" --release
```

2. 上传到idea

1) 打开idea的[合约上传界面](https://idea.gear-tech.io/programs?node=wss%3A%2F%2Ftestnet.vara.network),

2) 找到`contracts/target/wasm32-unknown-unknown/release/non_fungible_token.opt.wasm`并上传到idea, 如下图

![image](https://github.com/haixuxu/nft-marketplace/assets/14149166/f498998c-1029-40c2-b68a-7515f6bc22fd)

3) 填写相关信息,如name/description, 这里`authorized_minters`是填写可以制造NFT的地址, 可以填写多个, 地址查看方式: 打开[合约上传界面](https://idea.gear-tech.io/programs?node=wss%3A%2F%2Ftestnet.vara.network), 点击右上角的图标，连接钱包。

<img width="706" alt="image" src="https://github.com/haixuxu/nft-marketplace/assets/14149166/21272d77-1dec-4fc7-99a7-3830bebf616d">

4) 记录programId

<img width="1025" alt="image" src="https://github.com/haixuxu/nft-marketplace/assets/14149166/b7fbb89a-7e3c-401d-abd2-7d826a5692b0">



3. 启动前端应用

1) 安装前端依赖
```bash
cd frontend/nft-marketplace
yarn install
```
2) 复制合约状态state.wasm及meta.txt文件到前端工程目录下.

```bash
cp contracts/target/wasm32-unknown-unknown/release/non_fungible_token_state.meta.wasm  frontend/non-fungible-token/src/assets/wasm/state.meta.wasm
cp contracts/target/wasm32-unknown-unknown/release/non_fungible_token.meta.txt  frontend/non-fungible-token/src/assets/meta/meta.txt
```
3) 配置前端的环境变量.

复制`.env.example`文件为`.env`文件, 配置说明如下

```conf
REACT_APP_NODE_ADDRESS=wss://testnet.vara.network:443   # vara 测试网的wss接入点
REACT_APP_IPFS_ADDRESS=https://gw.crustfiles.app/api/v0  # ipfs上传接口调用地址
REACT_APP_IPFS_GATEWAY_ADDRESS=https://cloudflare-ipfs.com/ipfs  # ipfs网关，这里使用cloudflare公共网关
REACT_APP_CONTRACT_ADDRESS=0x33efcee01ae3a743c7a1c394925e8fde24d0ecd72e5c6dcda4712d7a3705b4e1 # 这里是前端上传合约时拿到的programId
REACT_APP_CRUST_AUTH_HEADER=xxxxxxxx  # 这里是crust对应的http认证头, 计算如下
```

计算crust http auth header

```js
const { Keyring } = require('@polkadot/keyring');


// 2. Construct auth header
const keyring = new Keyring();
const pair = keyring.addFromUri("12/15/18个助记词");
const sig = pair.sign(pair.address);
const sigHex = '0x' + Buffer.from(sig).toString('hex');

const authHeader = Buffer.from(`sub-${pair.address}:${sigHex}`).toString('base64');
```


4. 启动前端工程

```bash
npm run start
```