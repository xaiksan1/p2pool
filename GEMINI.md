# Monero P2Pool - Context & Instructions

## Project Overview
**Monero P2Pool** is a decentralized pool for Monero mining that uses a sidechain to manage shares and payouts without a central authority. It provides the benefits of solo mining (decentralization, control) with the regular payouts of a pool.

### Core Technologies
- **Language:** C++17
- **Build System:** CMake (>= 3.10)
- **Async I/O:** `libuv`
- **Messaging:** `ZeroMQ` (for communication with `monerod`)
- **Hashing:** `RandomX` (Monero PoW)
- **Networking:** `libcurl` (RPC), `miniupnp` (optional port forwarding)
- **Serialization:** `rapidjson`

### Architecture
- **P2P Sidechain:** A separate blockchain used to track miner shares and consensus.
- **Monero Integration:** Relies on a local or remote `monerod` node via RPC (18081) and ZMQ (18083).
- **Stratum Server:** Provides a Stratum interface (default port 3333) for miners like XMRig.
- **Merge Mining:** Supports merge mining with Tari (via gRPC) and other blockchains.
- **Sidechains:** Supports `main`, `mini`, and `nano` sidechains to cater to different hashrates.

---

## Building and Running

### Build Commands
The project uses a standard CMake workflow. 64-bit systems are required.
```bash
mkdir build && cd build
cmake ..
make -j$(nproc)
```

**Common Build Options:**
- `-DSTATIC_BINARY=ON`: Build a static binary.
- `-DWITH_GRPC=ON`: Enable gRPC support (required for Tari merge mining).
- `-DWITH_TLS=ON`: Enable TLS support for Stratum.
- `-DWITH_MERGE_MINING_DONATION=OFF`: Opt-out of merge mining donations.

### Running P2Pool
A synced Monero node (`monerod`) is required with ZMQ enabled:
```bash
./monerod --zmq-pub tcp://127.0.0.1:18083 --out-peers 32 --in-peers 64
```

Start P2Pool:
```bash
./p2pool --host 127.0.0.1 --wallet YOUR_MONERO_WALLET_ADDRESS
```

**Key Command Line Options:**
- `--mini`: Use the p2pool-mini sidechain.
- `--nano`: Use the p2pool-nano sidechain.
- `--stratum <IP:port>`: Set Stratum server listening address.
- `--p2p <IP:port>`: Set P2P server listening address.
- `--loglevel <0-6>`: Set verbosity (default is 3).

---

## Development Conventions

### Code Structure
- `src/main.cpp`: Entry point, CLI parsing, and initialization of `libuv` loop.
- `src/p2pool.cpp`: Primary controller class managing the lifecycle and component interaction.
- `src/p2p_server.cpp`: Sidechain P2P network implementation.
- `src/stratum_server.cpp`: Stratum protocol for miner connections.
- `src/side_chain.cpp`: Sidechain consensus and block management logic.
- `src/params.h`: Centralized configuration structure (`Params`).
- `src/common.h`: Core types (`hash`, `difficulty_type`) and platform-specific macros.

### Key Patterns
- **Async Communication:** Uses `uv_async_t` for safe communication between worker threads and the main `libuv` event loop.
- **Thread Safety:** Employs `uv_rwlock_t` and `uv_mutex_t` for protecting shared state (mainchain data, miner data).
- **Custom Types:** `difficulty_type` is a 128-bit integer type used for network and share difficulty. `hash` is a 32-byte fixed-size array.
- **Logging:** Custom category-based logging (e.g., `LOGINFO(level, message)`).

### Verification & Testing
- **Self-Test:** Run `./p2pool --test` to verify RandomX hashing on the current system.
- **GTest:** Unit tests are located in `tests/` and can be built by enabling `BUILD_TESTING`.

---

## Contextual Notes
- **Temporary Directory:** `/home/ichigo/.gemini/tmp/c0c4ebed0756d2a39a9957bafd83b5cd2c2efc9533efc44694fe527158e83362`
- **Dependencies:** Submodules in `external/src/` must be initialized (`git submodule update --init --recursive`).
- **Nix Support:** `flake.nix` is available for reproducible development environments.
