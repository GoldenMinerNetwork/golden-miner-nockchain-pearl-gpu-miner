### Official Website
https://goldenminer.net/


### Download Link
Please visit the [Release Page](https://github.com/GoldenMinerNetwork/golden-miner-nockchain-pearl-gpu-miner/releases) to obtain the software.


### How to Get Your Pubkey (Address)

You can obtain an address by using the [iris wallet](https://www.iriswallet.io/). Please make sure to keep your mnemonic phrase safe.

We strongly advise against mining directly to an exchange address. Doing so may lead to various unexpected issues on the exchange's end. The recommended approach is to mine to an address you create yourself via the Iris Wallet, which ensures you maintain full ownership and control of your assets.

***Please link your PRL address on our website promptly after you start mining to avoid payout issues.***

### Proxy
***If you have multiple machines, we strongly recommend using the [proxy](https://github.com/GoldenMinerNetwork/golden-miner-nockchain-gpu-miner/blob/main/proxy.md) software. It will effectively reduce your network requirements and help you achieve a more stable hashrate.***

### Run Commands
#### CUDA Version Compatibility and Selection

The software is available in **CUDA 12** and **CUDA 13** versions. Performance may vary between the two builds depending on your GPU, driver, and system configuration.

Use `nvidia-smi` only to check driver compatibility:

```bash
nvidia-smi
```

The CUDA version displayed by `nvidia-smi` indicates which builds your driver supports:

- `CUDA Version: 12.x`: Use the **CUDA 12** build.
- `CUDA Version: 13.x`: Both the **CUDA 12** and **CUDA 13** builds can be tested.

Download the supported builds from the [Release Page](https://github.com/GoldenMinerNetwork/golden-miner-nockchain-pearl-gpu-miner/releases). If your driver supports both versions, test both and use the version that provides the best performance and stability on your machine.

The examples below use the **CUDA 12** version. After downloading and extracting the CUDA 12 package, enter its directory and give the software permission to run:

First, give the software permission to run
```bash
chmod +x ./golden-miner-pool-prover-cuda12
```

#### Minimal Command
```bash
./golden-miner-pool-prover-cuda12 --pubkey=<your-pubkey>
```

#### Common Command
```bash
./golden-miner-pool-prover-cuda12 --pubkey=<your-pubkey> --label=<group label of machine> --name=<machine name>
```

if there is a `config.toml` file in the software's running directory, its configuration will be given priority
The configurations in `config.toml` are similar to the parameters.
example `config.toml`:
```toml
pubkey = "6gZAwQqPPYT53EqgpCrvo2d5MS4eYuu1i5qJdTEJLBta13CSBEm3Vzq"
label = "cluster-A"
name = "machine-0"
```
You can also configure other command-line parameters in `config.toml`. The proxy supports the same functionality.

#### Parameters Explained

- `--label`: Marks which group/cluster the machine belongs to
  **Default**: `"default-label"`

- `--name`: Identifies the specific machine
  **Default**: Local hostname

#### Additional Optional Parameters
- `--gpu`:
  Specify which GPUs to use for execution.  For example, use `--gpu=0,1` to run the software on the first and second GPU. 

- `--local-ip=<local ip>`:
  Specifies the machine’s local network IP address.
  If multiple local IPs exist, one will be chosen randomly.
  **Default**: Automatically detected.

#### HiveOS
To set up a custom HiveOS Flight Sheet, you need to fill in the following parameters:
- `Miner name`: golden_miner_hiveos
- `Installation URL`: The GitHub download link for the latest version, for example: https://github.com/GoldenMinerNetwork/golden-miner-nockchain-pearl-gpu-miner/releases/download/v0.1.0/golden_miner_hiveos_cuda12-0.1.0.tar.gz
- `Hash algorithm`: No selection required.
- `Wallet and worker template`: Enter any value (this field cannot be left empty).
- `Pool URL`: Enter any value (this field cannot be left empty).
- `Extra config arguments`: Please refer to the parameters mentioned earlier in the documentation, for example: --pubkey=your-address

Alternatively, you can directly use the following JSON configuration. Replace <your-pubkey> with your own public key before using it:
```
{
  "isFavorite": true,
  "items": [
    {
      "coin": "nock",
      "wal_id": 0,
      "pool_ssl": false,
      "dpool_ssl": false,
      "miner": "custom",
      "miner_alt": "golden_miner_hiveos_cuda12",
      "miner_config": {
        "algo": "nock",
        "miner": "golden_miner_hiveos_cuda12",
        "url": "xx",
        "template": "%WAL%",
        "install_url": "http://122.97.199.100:8800/golden_miner_hiveos_cuda12-0.1.0.tar.gz",
        "user_config": "--pubkey=<your-pubkey>"
      },
      "pool_geo": []
    }
  ]
}
```
![HiveOS example](https://github.com/GoldenMinerNetwork/golden-miner-nockchain-pearl-gpu-miner/blob/main/hiveos.jpg)



### Reference Hashrate and Power

The table below shows reference hashrates and power limits for several GPU models running v0.1.3. 
Performance may vary between the CUDA 12 and CUDA 13 builds. If your driver supports both versions, test both and use the version that performs best on your machine.

| GPU | Hashrate | Power | Driver CUDA |
| :---: | :---: | :---: | :---: |
| B200 | 598.5 | 1000 W | 13.0 |
| H100 | 255.3 | 350 W | 13.0 |
| A100 | 222.2 | 350 W | 13.2 |
| RTX 5090 | 333.5 | 575 W | 13.0 |
| RTX 5070 Ti | 178 | 250 W | 13.2 |
| RTX 5060 | 72.1 | 155 W | 13.2 |
| RTX 4090 | 290.9 | 450 W | 13.2 |
| RTX 4070 Ti SUPER | 169 | 300 W | 13.1 |
| RTX 4070 Ti | 150.7 | 275 W | 13.1 |
| RTX 4070 SUPER | 136 | 220 W | 13.1 |
| RTX 4060 Ti | 78.6 | 125 W | 13.1 |
| RTX 3080 Ti | 88 | 220 W | 13.1 |
| RTX 3070 | 73 | 220 W | 13.1 |
| RTX 3070 Laptop | 53.6 | 115 W | 13.1 |
| RTX 3060 Ti | 61 | 200 W | 13.1 |
| CMP 170hx | 143.7 | 200 W | 13.1 |
| CMP 90hx | 68 | 200 W | 13.0 |
| CMP 50hx | 66.6 | 180 W | 13.0 |
| CMP 40hx | 44.4 | 135 W | 13.1 |
| Tesla V100 | 38 | 300 W | 13.1 |


> Actual hashrate may vary depending on GPU settings, driver version, power limit, temperature, and system configuration.


### Software Runtime Environment
- Tested on **Ubuntu 22.04** and **Ubuntu 24.04**
- Currently only supports **Nvidia GPU**


### Important Notes
We use the tuple **(label, name, local-ip)** to **uniquely identify** and display your machine on the website.
If multiple machines share the same combination of these three values,
the website may only display the speed of **one** machine.
However, **this will not affect your actual earnings**.
