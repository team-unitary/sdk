# @unitary/sdk

[![Unitary on HEY Research Lab](https://heyresearch.xyz/api/badge/unitary)](https://heyresearch.xyz/project/unitary?utm_source=badge&utm_medium=readme)

Rent GPUs and host AI agents with **Unitary Compute Credits (CC)** from any TypeScript or JavaScript app.

The SDK signs in with a wallet, buys and sends credits, opens a rental onchain and waits until the machine is ready. An AI agent with its own wallet can use it to pay for its own compute.

- One dependency: [viem](https://viem.sh) (peer).
- Works in Node 20+ and in the browser.
- 1 CC = $0.01, fixed.

## Install

```bash
npm install github:team-unitary/sdk viem
```

The package is not on npm yet.

## Quick start

```ts
import { Unitary } from "@unitary/sdk";
import { createWalletClient, defineChain, http } from "viem";
import { privateKeyToAccount } from "viem/accounts";

const robinhoodChain = defineChain({
  id: 4663,
  name: "Robinhood Chain",
  nativeCurrency: { name: "Ether", symbol: "ETH", decimals: 18 },
  rpcUrls: { default: { http: ["https://rpc.mainnet.chain.robinhood.com"] } },
});

const wallet = createWalletClient({
  account: privateKeyToAccount(process.env.PRIVATE_KEY as `0x${string}`),
  chain: robinhoodChain,
  transport: http(),
});

const unitary = new Unitary({ api: "https://api.unitary.cloud", wallet });

await unitary.signIn();                       // one signature, no gas

const gpus = await unitary.listings();        // live GPUs with their CC price
const gpu = gpus.find((g) => g.available)!;

const job = await unitary.rent({
  listingId: gpu.listingId,
  minutes: 60,
  sshPublicKey: "ssh-ed25519 AAAA... you@laptop",
});

const access = await unitary.waitUntilRunning(job.jobId);
console.log(access.ssh);                      // ssh root@... -p ...

await unitary.stop(job.jobId);                // unused minutes are refunded
```

## How a rental works

1. `rent()` registers the job spec with the API, then calls `JobEscrow.openJob` from your wallet. The credits for the prepaid minutes are locked in escrow. Bonus credits are spent first.
2. The platform starts the machine. `waitUntilRunning()` polls until it is up and returns the access details.
3. Billing is per started minute, settled onchain every 15 minutes.
4. `stop()` shuts the machine down. The unused credits return to your wallet.

If the machine never starts, the job is cancelled and fully refunded.

## API

### Session

| Method | What it does |
|---|---|
| `new Unitary({ api, wallet, publicClient?, token? })` | `wallet` is a viem `WalletClient` with an account. |
| `signIn()` | Signs one message and stores a session token, valid for 7 days. |
| `address` | The wallet address. |

### Read

| Method | Returns |
|---|---|
| `listings()` | Every GPU listing: model, VRAM, region, `ccPerMinute`, `ccPerHour`, `available`. |
| `quote(listingId, minutes)` | The cost, and how much comes from bonus and from CC. |
| `me()` | Your credits, bonus balance and escrow allowance. |
| `jobs()`, `job(jobId)` | Your jobs with status and usage. |
| `access(jobId)` | SSH command and URLs of a running job. |
| `keys()` | Your connected LLM keys (never the key itself). |

### Credits

| Method | What it does |
|---|---|
| `buyCredits(usdgAmount)` | Buys CC with USDG. The amount is in USDG base units (6 decimals): `10_000_000n` is 10 USDG, which buys 1,000 CC. |
| `sendCredits(to, amount)` | Sends CC to any wallet. The amount is in CC base units (18 decimals). |
| `connectKey(provider, key)` | Connects your own LLM key (`openai`, `anthropic`, `openrouter`, `google`, `groq`) for use inside your jobs. |

### Jobs

| Method | What it does |
|---|---|
| `rent(options)` | Opens a job. Returns `{ jobId, txHash }`. |
| `waitUntilRunning(jobId, timeoutMs?)` | Resolves with the access details. Throws if the job fails or does not start in time (15 minutes by default). |
| `topUp(jobId, minutes)` | Adds minutes to a running job from your wallet. |
| `setAutoRenew(jobId, enabled)` | Keeps the job topped up automatically. |
| `stop(jobId)` | Stops the job and refunds the unused minutes. |

`rent` options:

| Option | Meaning |
|---|---|
| `listingId` | From `listings()`. |
| `minutes` | Minutes to prepay. |
| `kind` | `"gpu"` (default) or `"agent"` for a container that runs nonstop. |
| `image` | Container image to run. |
| `env` | Environment variables for the container. |
| `byokKeyId` | Id from `keys()`. Your LLM key is injected into the container. |
| `sshPublicKey` | Public key that gets SSH access. |
| `ports` | Ports to expose. |
| `autoRenew` | Top up automatically from your wallet. |

### Trustless exit

Your credits never depend on the platform being online.

```ts
await unitary.requestCloseOnchain(jobId);
// 30 minutes later, if the platform has not closed the job:
await unitary.forceCloseOnchain(jobId);
```

Both are plain contract calls from your wallet. The remaining credits come back either way.

### Errors

Failed calls throw `UnitaryError`, with the HTTP status in `status` and the reason in `message`.

## Host an agent 24/7

```ts
const job = await unitary.rent({
  listingId: gpu.listingId,
  minutes: 24 * 60,
  kind: "agent",
  image: "ghcr.io/you/your-agent:latest",
  byokKeyId: (await unitary.keys())[0].id,
  autoRenew: true,
});
```

## Develop

```bash
npm install
npm run typecheck
npm run build
```

## License

Proprietary, all rights reserved. See [LICENSE](LICENSE).
