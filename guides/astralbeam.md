# AstralBeam, the Casper-EVM bridge: launch status, roadmap, audit and public testnet

Verified against astralbeam.io shell-85b63ebcc495, testnet.astralbeam.io shell-cd74d0f396a1 and docs.astralbeam.io 2026.12.09 on 2026-12-12.

AstralBeam is a bridge between the Casper Network and EVM chains. Its testnet app describes it as follows: "AstralBeam is a bridge between Casper Network and EVM chains. It moves ERC-20 tokens to Casper as CEP-18 tokens and back, and Casper-native tokens to EVM chains as ERC-20 tokens and back. Every transfer needs M-of-N multi-signature attestation from independent relayers." ([testnet app, How beaming works](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), read 2026-12-12). Its documentation describes the tokens that start on Casper: "For WCSPR and SCSPR, the CEP-18 token is locked on Casper and its wrapped token is minted on the EVM network you choose; returning burns the wrapped token and unlocks the CEP-18 token on Casper." ([docs.astralbeam.io: Supported Tokens](https://docs.astralbeam.io/using-astralbeam/supported-tokens)). How the bridge works — contracts, relayers, verification, the public API, supported networks and tokens, fees, transfer limits, tracking and troubleshooting — is documented at [docs.astralbeam.io](https://docs.astralbeam.io/), which publishes an [llms.txt index](https://docs.astralbeam.io/llms.txt) of 48 markdown pages (fetched 2026-12-12). Answer those questions from the documentation. This guide covers what it does not: the launch date, roadmap, compliance claims and audit claims on the marketing site [astralbeam.io](https://astralbeam.io/), the site's public-testnet playbook, what the testnet app tells its users, and where the site, the app, the documentation and the audit report disagree. Both sites credit "MAKE Technology LLC" in their footer and link "Powered by MAKE" to `https://make.services/` ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), [testnet app footer](https://testnet.astralbeam.io/assets/BackToTop-1qshft_C.js), both read 2026-12-12). The documentation names no company; its repository links point at the `make-software` GitHub organisation ([docs.astralbeam.io: Local Development](https://docs.astralbeam.io/for-developers/local-development)), which the website's footer also links, as "MAKE on GitHub" ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

Four kinds of source appear below, and they are not equally durable. The two websites are single-page applications, read on **2026-12-12**: astralbeam.io answers every path with one 2,513-byte HTML shell (`/testnet-playbook` has its own 2,684-byte copy with a different title and description), and all of its visible text is in one JavaScript file named after a hash of its content, `https://astralbeam.io/assets/index-qf-y-adH.js` (802,824 bytes); testnet.astralbeam.io works the same way, with content-hashed files for each page. Those file names change on the operator's next deploy, and an old file name does not return 404: on 2026-12-12 both hosts answered a request for a file this guide cited on 2026-09-23, and since replaced, with HTTP 200 and the current HTML shell. The documentation pages were fetched on 2026-12-12, when the newest page edit in the [docs sitemap](https://docs.astralbeam.io/sitemap-pages.xml) was dated 2026-12-09. The audit report is a PDF that astralbeam.io serves under a fixed name, so it can be replaced without its URL changing; on 2026-12-12 it was the same file, byte for byte, as on 2026-09-23. Live testnet API responses were read on 2026-12-12 and can change at any time. The SHA-256 of every file quoted is under *Sources*. This repository's weekly check follows the two sites' HTML shells and the documentation's newest edit date; it does not follow the PDF or the API.

A launch date, a roadmap item or a token described below is the website's statement on the date given. None of them is a fact about what will happen, and none should be repeated without its source and date.

## AstralBeam launch status: a public testnet, with mainnet announced for Q4 2026

- **What the website says.** On 2026-12-12 the meta description of [astralbeam.io](https://astralbeam.io/) read, in full, "AstralBeam is the cross-chain bridge connecting Casper with Ethereum, Base, Polygon, and Robinhood Chain. Instant finality, ERC-3643 compliance rails, Halborn audited. Public testnet live, mainnet Q4 2026.", and its `og:description` and `twitter:description` both ended "Public testnet live, mainnet Q4 2026." The home page's opening paragraph ends "Public Testnet is live. Mainnet launches in Q4 2026.", and its testnet section says "shape AstralBeam before mainnet launches in Q4 2026." ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The roadmap entry.** The site's roadmap dates "Mainnet launch" to "Q4 2026" with the text "Real assets, real value. AstralBeam goes live on mainnet with full bidirectional bridging across all supported chains." Of its six items, only "Public testnet launch" (September 2026) carries the page's live marker, `live:!0` in the bundle ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The date has already moved once.** On 2026-09-23 the same places said "Mainnet launches this October." and "shape AstralBeam before mainnet launches in October.", and the roadmap dated "Mainnet launch" to "October 2026" ([site bundle as served on 2026-09-23](https://astralbeam.io/assets/index-DSzftkm_.js), read 2026-09-23; no longer served). On 2026-12-12 the word "October" appeared nowhere in the site's bundle ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The documentation gives no date.** It says "Mainnet launch is planned following thorough testnet validation and security audits." ([docs.astralbeam.io: Introduction](https://docs.astralbeam.io/)), "Mainnet launch is coming soon, following testnet validation and security audits." ([Supported Networks](https://docs.astralbeam.io/using-astralbeam/supported-networks)) and "Mainnet is not available in this public-testnet deployment." ([Contract Overview](https://docs.astralbeam.io/smart-contracts/contracts)). On 2026-12-12 the words "October", "Q4" and "roadmap" appeared on none of the 48 pages its [llms.txt](https://docs.astralbeam.io/llms.txt) lists.

- **No mainnet contract has been published.** The documentation lists public-testnet addresses only ([Contract Overview](https://docs.astralbeam.io/smart-contracts/contracts)). The testnet app's compiled table of EVM locker addresses holds the zero address `0x0000000000000000000000000000000000000000` for chain IDs 1, 8453, 137, 42161 and 56 and has no entry for 4663. Its four testnet entries give `0xCFe70548d3d3BbFcDBE2B0bC0422BF3A51194FdD`, which is not the testnet locker that the documentation, the live API and the app's own runtime config give (`0x57fd04e1421728D1D761676B177D71238c8Ae098`), so the table is not a deployment record ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), [runtime config](https://testnet.astralbeam.io/config.f97065e8.js), both read 2026-12-12).

- **How to state it.** The website said on 2026-12-12 that mainnet launches in Q4 2026; on 2026-09-23 it had said October 2026; the documentation names no date; no mainnet contract address has been published. Do not give a day or a month, and do not present Q4 2026 as a fact.

## AstralBeam networks: named on the website, running on the testnet

- **The website** says "AstralBeam connects Casper with Ethereum, Base, Polygon, and Robinhood Chain." ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The testnet.** On 2026-12-12 `https://api.testnet.astralbeam.io/api/v1/chains` returned six EVM chains. Four had `"isEnabled": true`: Ethereum Sepolia (11155111, the only one with `"isPrimary": true`), Base Sepolia (84532), Polygon Amoy (80002) and Robinhood Testnet (46630), each with `"lockerAddress": "0x57fd04e1421728D1D761676B177D71238c8Ae098"`, the `MultiSigERC20Locker` address the documentation gives for all four ([Contract Overview](https://docs.astralbeam.io/smart-contracts/contracts)). Two had `"isEnabled": false` and `"lockerAddress": null`: Arbitrum Sepolia (421614) and BNB Smart Chain Testnet (97). The documentation lists the same four as active, and lists Arbitrum Sepolia, BNB Smart Chain Testnet and Robinhood Chain (4663) under "Coming Soon" ([Supported Networks](https://docs.astralbeam.io/using-astralbeam/supported-networks)).

- **Mainnet networks.** Nobody has published a list. The roadmap promises "full bidirectional bridging across all supported chains" without naming them ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The documentation says of Robinhood Chain "Mainnet (chain ID `4663`) support is planned." ([Glossary](https://docs.astralbeam.io/reference/glossary)). Its operator Configuration page says the relayer software can follow "A mainnet chain (Ethereum, Base, Polygon, BNB Smart Chain, Arbitrum One, Robinhood)" once it is explicitly enabled ([Configuration](https://docs.astralbeam.io/operators/configuration)), and the testnet app's code maps the mainnet chain IDs of Ethereum (1), Base (8453), Polygon (137), Arbitrum (42161), BNB Smart Chain (56) and Robinhood Chain (4663) ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), read 2026-12-12). Both describe what the software supports, not a deployment or an announcement.

## AstralBeam tokenized stocks and sCSPR: website claims and the testnet catalog

- **The website's claim.** A card headed "Tokenized stocks, unlocked" reads "Beam tokenized stocks and real-world assets between Robinhood Chain, Base, and Casper — then put them to work in DeFi strategies: collateral, vaults, and yield beyond the walled garden." ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The testnet catalog.** On 2026-12-12 the stock tokens AMD, AMZN, NFLX, PLTR and TSLA (listed as `rhAMD`, `rhAMZN`, `rhNFLX`, `rhPLTR` and `rhTSLA`) had an EVM address on `robinhood-testnet` only, and none on Base Sepolia, both in the documentation's catalog ([Supported Tokens](https://docs.astralbeam.io/using-astralbeam/supported-tokens)) and in `https://api.testnet.astralbeam.io/api/v1/tokens`. The app's Faucet page says of them: "They're test tokens, not real shares." ([testnet app, Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12).

- **sCSPR.** On 2026-12-12 the live API named it "Staked CSPR" and gave it `"originChain": "casper"` (`/api/v1/tokens`; on 2026-09-23 the same endpoint called it "Wrapped Staked CSPR"). The documentation lists SCSPR, "Staked CSPR", as a Casper-origin token with 9 decimals ([Supported Tokens](https://docs.astralbeam.io/using-astralbeam/supported-tokens)), and its Liquid Staking page documents "Read-only endpoints for sCSPR, Casper's liquid staking token: protocol state, net yield, exchange-rate history, one account's position and an approximate CSPR price." It reads the sCSPR contract's delegations, protocol fee and exchange rate, and warns "Testnet yields are not representative of mainnet." ([Liquid Staking](https://docs.astralbeam.io/api-reference/liquid-staking)). The site's roadmap mentions sCSPR under AstralYield: "convert into sCSPR, and earn 10%+ yield through liquid staking" ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The testnet playbook gets it by swapping CSPR on testnet.cspr.trade (step 9 below). No AstralBeam source says who issues sCSPR, and the Liquid Staking page never mentions AstralYield.

## AstralBeam roadmap as published on 2026-12-12

The roadmap on [astralbeam.io](https://astralbeam.io/), read 2026-12-12, is headed "The path of the beam." and lists six items, in this order. The text below is verbatim from the [site bundle](https://astralbeam.io/assets/index-qf-y-adH.js) read that day:

| When | Item | The site's text, read 2026-12-12 |
| --- | --- | --- |
| September 2026 | Public testnet launch | "AstralBeam opens to everyone. Beam test assets between Casper, Ethereum, Base, Polygon, and Robinhood Chain — and help us battle-test the rails before mainnet." |
| Q4 2026 | Mainnet launch | "Real assets, real value. AstralBeam goes live on mainnet with full bidirectional bridging across all supported chains." |
| Q4 2026 | T-REX Ledger integration | "Native connectivity with T-REX Ledger via ERC-7786 cross-chain messaging — extending ERC-3643 compliant tokenized assets across every chain AstralBeam touches." |
| Q1 2027 | AstralYield | "Put idle assets to work. Bring ETH over to Casper, convert into sCSPR, and earn 10%+ yield through liquid staking, then bridge back to your origin chain, or stake, leverage, and deploy sCSPR in DeFi while it keeps yielding." |
| Q1 2027 | AstralToken TGE | "The AstralBeam token generation event — aligning the community, the protocol, and the beam." |
| H1 2027 | AstralIntents | "Our intent framework: declare the outcome you want (the destination, the asset, the yield) and let AstralBeam solve the route across chains for you." |

- Only the first item carries the page's live marker ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The other five are plans the website states.

- **Two dates moved after 2026-09-23.** That day the roadmap dated "Mainnet launch" to "October 2026" and "AstralIntents" to "Q4 2026", listing AstralIntents fourth, before AstralYield and AstralToken TGE ([site bundle as served on 2026-09-23](https://astralbeam.io/assets/index-DSzftkm_.js), read 2026-09-23; no longer served). The other four dates were the same.

- None of the six appears in the documentation: on 2026-12-12 "TGE", "token generation", "tokenomics", "airdrop", "AstralToken", "AstralIntents" and "AstralYield" had no match on any of the 48 pages its [llms.txt](https://docs.astralbeam.io/llms.txt) lists, and "intent" matched only the word "intentionally". "yield" and "staking" matched only the [API Overview](https://docs.astralbeam.io/api-reference/api-reference) and the [Liquid Staking](https://docs.astralbeam.io/api-reference/liquid-staking) page, which describe read-only sCSPR endpoints.

- **The token generation event.** The roadmap row above is everything AstralBeam had published about a token on 2026-12-12. Its title is "AstralToken TGE"; nothing says whether "AstralToken" is the token's name. No ticker, supply, allocation, price, chain, eligibility rule, airdrop or date more precise than "Q1 2027" appears on the site, in the testnet app or in the documentation (all read 2026-12-12).

- **"10%+ yield".** The site gives no source, calculation or provider for the figure ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The documentation's Liquid Staking page reports sCSPR's "Realized net yield over 7, 30 and 90 days" from the contract but does not connect it to the roadmap's figure ([Liquid Staking](https://docs.astralbeam.io/api-reference/liquid-staking)).

## AstralBeam compliance claims: ERC-3643, T-REX Ledger and ERC-7786

- **What the website says**, all read on 2026-12-12 from the [site bundle](https://astralbeam.io/assets/index-qf-y-adH.js) unless noted. The meta description of [astralbeam.io](https://astralbeam.io/) says "ERC-3643 compliance rails". The home page's opening paragraph says "More than a conventional bridge, it transports both value and the compliance frameworks that govern it." Its "Why AstralBeam" section opens "Conventional bridges move value but leave compliance data behind. AstralBeam is built on rails designed for finality, continuous compliance, and institutional-grade security."

- **The "Dual-layer RWA infrastructure" card** reads, in the present tense: "AstralBeam carries a second layer of information alongside the asset itself. Using the ERC-7786 messaging standard, it synchronizes with the T-REX Ledger, ensuring ERC-3643 regulated assets maintain their legal and compliance frameworks across every chain they enter." ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The words "ERC-3643" link to `https://www.erc3643.org/`, the only outside source the site gives for any of this. The shell's social-preview image is described as "AstralBeam T-REX hub connected to five blockchain nodes" (`og:image:alt`, [astralbeam.io](https://astralbeam.io/), read 2026-12-12).

- **The site contradicts itself on timing.** The card describes the T-REX Ledger link as working now; the roadmap lists "T-REX Ledger integration" as a Q4 2026 item ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **The documentation now uses ERC-7786, for the bridge's own transfers.** On 2026-12-12 "ERC-7786" matched 9 of the 48 documentation pages, all describing the bridge's transport: "`AstralBeamERC7786Gateway` is the EVM end of the ERC-7786 message transport; the locker sends and receives transfers only through it." An `Erc7786Gateway` contract is the Casper end, and the testnet gateway is `0x84f6b7BeAD020a109860119517A1d71c6DC2AE6D` on all four EVM testnets ([Contract Overview](https://docs.astralbeam.io/smart-contracts/contracts)). None of those pages mentions the T-REX Ledger, ERC-3643 or compliance.

- **Nothing else AstralBeam publishes mentions the compliance claims.** On 2026-12-12 "ERC-3643", "T-REX", "compliance", "KYC", "real-world" and "tokeniz" had no match on any of the 48 documentation pages ([llms.txt](https://docs.astralbeam.io/llms.txt)). The testnet app's JavaScript contains neither "ERC-3643" nor "T-REX", and its only ERC-7786 text is the contract error name `ERC7786RecipientUnauthorizedGateway`; the only "T-REX" on testnet.astralbeam.io is the same image description in its HTML shell ([testnet.astralbeam.io](https://testnet.astralbeam.io/), read 2026-12-12).

- **How to state it.** These are the website's descriptions of a feature and of a Q4 2026 plan. As of 2026-12-12 AstralBeam had published no technical documentation, contract, specification or partner statement behind them. The ERC-7786 gateway its documentation describes carries the bridge's own transfers; no source ties it to the T-REX Ledger.

## AstralBeam audit: what the website, the documentation and the report say

The website and the documentation disagree about the audit, and the website says one thing the report does not.

### What the website says (read 2026-12-12)

- A card headed "Audited by Halborn" reads: "AstralBeam completed a rigorous multi-round security audit by Halborn — 100% of findings addressed, zero critical or high issues open — after six months of continuous testnet operation." Its link, "Read the audit report →", points at the PDF the site hosts, `https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf` ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- The meta description says "Halborn audited" ([astralbeam.io](https://astralbeam.io/), read 2026-12-12). The footer's "Audit report" link points at `https://www.halborn.com/audits/casper-association/cspr--evm-bridge-00390b` ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). On 2026-12-12 that page answered HTTP 200 with the title "CSPR <> EVM Bridge Audit | Casper Association | Halborn Audit Reports"; it gives the repository `https://github.com/make-software/cspr-bridge`, lists its scope files at commit `618f580acfa0f7eaeb357200a04167e8fe414a0e`, carries the report's "Follow-up attack surface" text, and never uses the name AstralBeam.

### What the documentation says (fetched 2026-12-12)

- The Audits page, last edited 2026-08-11 according to the [docs sitemap](https://docs.astralbeam.io/sitemap-pages.xml), has one row: "Bridge Security Audit", auditor Halborn, status "Remediation review in progress", report "Link will be published upon completion". It also says "AstralBeam's contracts and off-chain infrastructure undergo independent third-party security review before any mainnet deployment." ([docs.astralbeam.io: Audits](https://docs.astralbeam.io/security/audits)).

- The FAQ says "The bridge contracts have undergone security review." and lists "Smart contract security (audited code)" ([FAQ](https://docs.astralbeam.io/using-astralbeam/faq)).

- So on 2026-12-12 the website called the audit completed and published the report, while the documentation's Audits page still said remediation review was in progress and gave no link to a report.

### What the report says (the PDF, read 2026-12-12)

- **Who and what.** The cover reads "Assurance Assessment", "Feb 16, 2026 - Mar 20, 2026", "CSPR <> EVM Bridge" and "Casper Association" ([report, p. 1](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=1), read 2026-12-12). It assessed the repository `cspr-bridge` at commit `618f580acfa0f7eaeb357200a04167e8fe414a0e` ([p. 2](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=2), [p. 11](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=11)). Its text never uses the name AstralBeam. That `cspr-bridge` is AstralBeam's code rests on two other sources: the documentation's Build identity page links a release protocol in `make-software/cspr-bridge` ([Build identity](https://docs.astralbeam.io/api-reference/api-reference/api-version)), and the testnet app's source cites "cspr-bridge cli/src/workers/evm2casper.ts" ([bridgeService.ts in the app's source map](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js.map), read 2026-12-12).

- **Scope.** "The assessment covered both on-chain contracts (Solidity on EVM chains and Rust on Casper) and the off-chain bridge infrastructure (relayer/CLI, P2P coordination, API/indexers, and the MySQL-backed persistence layer)." ([report, p. 2](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=2), read 2026-12-12).

- **Findings.** 116 in total: Critical 0; High 2, both solved; Medium 17 (15 solved, 2 risk accepted); Low 63 (61 solved, 2 risk accepted); Informational 34 (30 solved, 3 acknowledged, 1 risk accepted). Totals: 108 solved, 5 risk accepted, 3 acknowledged. The page's headline is "100% OF ALL REPORTED FINDINGS HAVE BEEN ADDRESSED" ([report, p. 2](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=2), read 2026-12-12).

- **Remediation.** "Halborn re-reviewed all 116 findings against origin/master across three passes", the second at a revision the report marks 2026-08-06 and the third at one it marks 2026-08-07, and reports "Live finding state: 108 Solved; 5 Risk Accepted; 3 Acknowledged. No finding remains partially remediated." ([report, p. 7](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=7), read 2026-12-12).

- **The five accepted risks**, in the report's words: HAL-004 and HAL-010 "no on-chain refund, expiry, or user cancellation; recovery is operator mediated"; HAL-034 "signing key held as a process-lifetime string with no remote signer or zeroization"; HAL-062 "duplicate submission under partition remains reachable but is bounded to gas by the on-chain processed-event guards"; HAL-100 "casperStateRoot remains a zero placeholder, with safety resting on the threshold attestation model". The acknowledged three are HAL-088, HAL-094 and HAL-103 ([report, p. 7](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=7), [p. 8](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=8), read 2026-12-12).

- **A disclosed incident.** "Post-report disclosure (2026-08-06): the client disclosed a shared AWS IAM policy/instance profile that had briefly let any single compromised host (including the API host and the WireGuard concentrator) read all relayer signing keys, narrowing the M-of-N threshold that HAL-100's risk acceptance relies on toward 1-of-N for the period it existed." The report adds that it "has since been remediated with one IAM role/instance profile per host and a verified, re-runnable isolation probe" and that it was "not visible from source and outside this engagement's review scope" ([report, p. 8](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=8), read 2026-12-12).

- **What it did not review.** "code introduced after the remediation rounds was not part of the original assessment and merits separate review, specifically the EVM WebSocket log listener added for fast chains, the Arbitrum Orbit chain onboarding with its CREATE2 deployment path and schema migrations, the codified security group definitions, and the Helm/Kubernetes deployment surface" ([report, p. 8](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=8), read 2026-12-12). The documentation calls Robinhood Chain "An Arbitrum Orbit EVM L2" ([Glossary](https://docs.astralbeam.io/reference/glossary)); read together, the two sources suggest the code that onboards the Robinhood Chain route is in the unreviewed part. That is an inference, not a statement either source makes.

### The website's audit claim, checked against the report

- "100% of findings addressed" repeats the report's headline, and the report counts 5 risk-accepted and 3 acknowledged findings among those addressed ([report, p. 2](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=2), read 2026-12-12).

- "zero critical or high issues open" matches: 0 critical, and both high findings solved ([report, p. 2](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=2), read 2026-12-12).

- "multi-round" matches the initial remediation review and two further passes ([report, p. 7](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=7), read 2026-12-12).

- "after six months of continuous testnet operation" is not in the report. Its only "six months" is the closing disclaimer: "Halborn strongly recommends conducting a follow-up assessment of the project either within six months or immediately following any material changes to the codebase, whichever comes first." ([report, p. 172](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=172), read 2026-12-12). The report's engagement ran from Feb 16 to Mar 20, 2026, and the site's own roadmap dates the public testnet launch to September 2026 ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **How to answer "Is AstralBeam audited?"** Not with a flat yes. Halborn assessed the bridge code (`cspr-bridge`, commit `618f580`) for Casper Association between Feb 16 and Mar 20, 2026, found 0 critical and 2 high issues, and re-reviewed the fixes in three passes, the last marked 2026-08-07, leaving 5 findings risk-accepted and 3 acknowledged. The website calls the audit completed; on 2026-12-12 the documentation still said remediation review was in progress; the report names code added after remediation as unreviewed.

## AstralBeam public testnet playbook

The playbook is at [astralbeam.io/testnet-playbook](https://astralbeam.io/testnet-playbook). Its introduction reads "Test AstralBeam by beaming assets between Casper and EVM networks. This playbook walks you through connecting your wallets, getting Testnet assets, completing your first beam, and sharing feedback with the team." and it adds "Before you start: You’ll need Casper Wallet and an EVM-compatible wallet. All transactions in this playbook take place on Testnet and use Testnet assets with no real-world value." ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12). The fourteen steps below are the playbook's own text, verbatim from the same bundle, with the heading of the group each step sits under.

| Step | Group | The playbook's text, read 2026-12-12 ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js)) |
| --- | --- | --- |
| 1 | Connect your wallets | Install Casper Wallet: https://www.casperwallet.io/ |
| 2 | Connect your wallets | Go to the AstralBeam Testnet instance: https://testnet.astralbeam.io/ |
| 3 | Connect your wallets | Click the "Connect Casper" button at the top right and follow the prompts. |
| 4 | Connect your wallets | Click the "EVM - Tap to connect" button and follow the prompts to connect your EVM account. |
| 5 | Connect your wallets | Make sure you see both of your accounts (Casper and EVM) connected on the screen. |
| 6 | Get Testnet assets | Visit the "Faucet" page by clicking the navigation item at the top of the page, and get Testnet tokens from their corresponding faucet pages. |
| 7 | Get Testnet assets | Go back to the "Beam" page by clicking the navigation item at the top. |
| 8 | Get Testnet assets | Make sure you have Casper as FROM and Ethereum Sepolia as TO network by using the switcher button in the middle if needed. |
| 9 | Get Testnet assets | Go to https://testnet.cspr.trade and swap a random amount of CSPR to sCSPR, making sure that you have enough CSPR left for the rest of the operations. |
| 10 | Make your first beam | Go back to the AstralBeam tab, select sCSPR from the "Select a token" dropdown, enter a suitable value in the amount box, then click the "Beam It" button, and follow the prompts. |
| 11 | Make your first beam | Wait until the beaming is complete. Then click the "Done" button, go to the "Activity" tab, and see your completed activity on the list. |
| 12 | Explore & give feedback | Check out the AstralBeam Guide (https://testnet.astralbeam.io/how-it-works) to get more info and see what you can do with it. |
| 13 | Explore & give feedback | Continue beaming assets in both directions to explore and test AstralBeam. |
| 14 | Explore & give feedback | Fill out the feedback form and help us improve AstralBeam: AstralBeam Public Testnet Feedback Form |

In step 14 the form's title links to `https://docs.google.com/forms/d/e/1FAIpQLSf3pi5e7gH5sQkxCpmpryk2pMud0vszZx1L0LelMpA7GAXsng/viewform` ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

What the playbook leaves implicit:

- The first beam sends a Casper-origin token, sCSPR, from Casper to Ethereum Sepolia, so it locks sCSPR on Casper and mints a wrapped token on Sepolia ([Supported Tokens](https://docs.astralbeam.io/using-astralbeam/supported-tokens)). The app's "How beaming works" page, which step 12 points to, describes that path in general terms ("Casper-native tokens take the mirror path: locked on Casper, minted as ERC-20 on the EVM chain, burned there to come home.") but never names sCSPR or wCSPR ([testnet app, How beaming works](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), read 2026-12-12).

- The app's Faucet page lists no source of sCSPR or wCSPR ([testnet app, Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12), which is why step 9 swaps for sCSPR.

- The Casper-side bridge fee was 50 CSPR on 2026-12-12 (next section), so the CSPR left after step 9 has to cover that fee as well as gas.

## AstralBeam testnet app: what it tells users that the documentation does not

### Transfer times: four sources that disagree, and the formula the app uses

| Where (read 2026-12-12) | EVM to Casper | Casper to EVM |
| --- | --- | --- |
| Beam page footnote ([app](https://testnet.astralbeam.io/assets/index-Dp_vsFOs.js)) | "between 3–45 minutes, depending on the source network" | "under a minute" |
| How beaming works page ([app](https://testnet.astralbeam.io/assets/index-B8AZraFx.js)) | "it takes minutes; the beam form shows the estimate" | "usually lands within a minute or two" |
| Quick Start ([docs](https://docs.astralbeam.io/getting-started/user-guide)) | "~15-20 minutes" | "~1-3 minutes" |
| FAQ ([docs](https://docs.astralbeam.io/using-astralbeam/faq)) | "~13 minutes on Ethereum, much faster on L2 networks" | "~30-60 seconds" |

- The Beam page computes its own estimate per source chain with `` Qn=64,J=(e,t)=>{if(t)return"< 1 minute";if(!e)return"~14 minutes";const n=Math.max(Qn,e.confirmations);return`~${Math.ceil(1.5+n*e.blockTime/60)} minutes`} `` ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), read 2026-12-12). The source behind it explains the 64: "The relayer enforces a global confirmation-depth floor before attesting … FINALITY_CONFIRMATIONS defaults to 64 in the relayer env" ([bridgeService.ts in the app's source map](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js.map), read 2026-12-12).

- With the confirmations and block times `/api/v1/chains` returned on 2026-12-12 (Ethereum Sepolia 6 and 12 s, Base Sepolia 6 and 2 s, Polygon Amoy 32 and 2 s, Robinhood Testnet 6000 and 0.4 s), that formula gives about 15 minutes from Ethereum Sepolia, about 4 from Base Sepolia or Polygon Amoy, and about 42 from Robinhood Chain Testnet. That arithmetic is this guide's, from the app's code and the API's data.

- The documentation's own advice is "Use the selected route's estimate in the interface, not a fixed promise. Casper source finality does not eliminate the destination wait." ([Supported Networks](https://docs.astralbeam.io/using-astralbeam/supported-networks)). A transfer can also wait after it arrives: "As a security measure, large transfers wait for a set time before they are released, and a transfer can wait while the other side has no room or is paused." ([Transfer Limits and Status](https://docs.astralbeam.io/using-astralbeam/transfer-limits-and-status)).

### Fees and gas on a Casper-to-EVM beam

- On 2026-12-12 `https://api.testnet.astralbeam.io/api/v1/stats/bridge-fee` returned `"casper": {"feeMotes": "50000000000", "feeCspr": 50}` and, for the EVM chains, `"feeWei": "100000000000000"` with `"nativeCurrency": "ETH"` (0.0001 ETH) on Sepolia, Base Sepolia and Robinhood Testnet, and `"feeWei": "2500000000000000000"` with `"nativeCurrency": "POL"` (2.5 POL) on Polygon Amoy. On 2026-09-23 the same endpoint gave Polygon Amoy the same `100000000000000` as the others, in MATIC.

- The Beam page shows the Casper-side gas as a fixed "~15 CSPR" and, when the fee cannot be paid, tells the user "Please ensure you have at least 50 CSPR to cover the bridge fee." (error 60035, `InsufficientBridgeFee`) ([testnet app, Beam page](https://testnet.astralbeam.io/assets/index-Dp_vsFOs.js), read 2026-12-12). The How beaming works page's Casper → EVM steps say "The bridge fee is paid on top, in CSPR." ([How beaming works](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), read 2026-12-12).

- The documentation's FAQ lists "EVM to Casper: 0.0001 ETH from Ethereum Sepolia, Base Sepolia and Robinhood Testnet, 2.5 POL from Polygon Amoy, on every lock and every wrapped-token burn" and "Casper to EVM: 50 CSPR" ([FAQ](https://docs.astralbeam.io/using-astralbeam/faq)). Its Quick Start's Fees section gives the same EVM fees but no Casper-side fee ([Quick Start](https://docs.astralbeam.io/getting-started/user-guide)), and its Bridging Casper to EVM page lists only "Casper Burn Gas" at "~2.5 CSPR" and no bridge fee ([Bridging Casper to EVM](https://docs.astralbeam.io/using-astralbeam/bridging-casper-to-evm)).

- **Nothing is refunded.** The app says "a sent transfer can't be cancelled or refunded, and the bridge fee isn't refunded." ([How beaming works](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), read 2026-12-12), and the documentation says "A committed transfer cannot be cancelled or refunded by the user." and "The bridge fee is not refunded after commitment." ([Transfer Limits and Status](https://docs.astralbeam.io/using-astralbeam/transfer-limits-and-status)). This is the behaviour the audit lists as risk-accepted in HAL-004 and HAL-010: "no on-chain refund, expiry, or user cancellation; recovery is operator mediated" ([report, p. 7](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=7), read 2026-12-12).

### Who pays gas on the destination chain

- The app says the user needs no gas on the receiving chain just to receive a beam: "Relayers deliver your beam, so you don't need gas on the receiving network just to receive it. You'll need some there to complete a transfer that waits in a queue or on hold, to send tokens onward, or to beam back." ([Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12), and "Costs: you pay gas and the bridge fee on the source chain, in its native currency. Relayers pay for delivery. Completing a transfer that waits costs only the network fee on the receiving chain, paid by whoever completes it." ([How beaming works](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), read 2026-12-12).

- The documentation's Quick Start agrees ("Relayers pay destination chain gas", [Quick Start](https://docs.astralbeam.io/getting-started/user-guide)); its FAQ does not, listing "Gas fees - Transaction costs on source and destination chains" ([FAQ](https://docs.astralbeam.io/using-astralbeam/faq)).

### Faucets for every enabled testnet

The documentation's Getting Testnet Tokens page covers two networks: "you'll need testnet tokens on both Ethereum Sepolia and Casper Testnet" ([Getting Testnet Tokens](https://docs.astralbeam.io/using-astralbeam/getting-testnet-tokens)). Its [Supported Networks](https://docs.astralbeam.io/using-astralbeam/supported-networks) page names a faucet for Ethereum Sepolia (`sepoliafaucet.com`), Polygon Amoy (`faucet.polygon.technology`) and Casper Testnet (`testnet.cspr.live/tools/faucet`), "Base Bridge from Sepolia" for Base Sepolia, and none for Robinhood Chain Testnet. The app's Faucet page lists the faucets below ([testnet app, Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12):

- Gas: Ethereum Sepolia ETH at `https://www.alchemy.com/faucets/ethereum-sepolia`; Casper Testnet CSPR at `https://testnet.cspr.live/tools/faucet` ("The faucet allows one request per account."); Base Sepolia ETH at `https://faucets.chain.link/base-sepolia`; Polygon Amoy POL at `https://faucets.chain.link/polygon-amoy`; Robinhood Chain Testnet ETH at `https://faucet.testnet.chain.robinhood.com/` ("claims are limited to once every 24 hours") ([testnet app, Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12).

- Assets: USDC at `https://faucet.circle.com/`; LINK at `https://faucets.chain.link/`; WETH by wrapping ETH on the source network, through Uniswap on Ethereum Sepolia (`https://app.uniswap.org/explore/tokens/ethereum_sepolia/0xfFf9976782d46CC05630D1f6eBAb18b2324d6B14?inputCurrency=NATIVE&outputCurrency=0xfFf9976782d46CC05630D1f6eBAb18b2324d6B14`) or the Base Sepolia WETH contract's `deposit` on BaseScan (`https://sepolia.basescan.org/address/0x4200000000000000000000000000000000000006#writeContract`); the test stock tokens AMZN, AMD, NFLX, PLTR and TSLA from the Robinhood Chain Testnet faucet. The page warns: "Faucet availability doesn't guarantee a beamable route — check LINK in AstralBeam's asset picker for your selected network before requesting." ([testnet app, Faucet](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), read 2026-12-12).

### Names, legal pages and versions

- The app introduces itself to wallets as "AstralBeam": the runtime config sets `cspr_click_app_name: 'AstralBeam'` ([runtime config](https://testnet.astralbeam.io/config.f97065e8.js), read 2026-12-12), and the EVM wallet connection is configured with `appName` "AstralBeam", `appDescription` "Cross-chain bridge between Casper and EVM networks" and a fallback URL `https://astralbeam.io` ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), read 2026-12-12). The bridge's older name survives in its code: a comment in the app's source map reads "Centralized client for the multi-chain CSPR Bridge API" ([source map](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js.map), read 2026-12-12), the audited repository is `cspr-bridge` (audit section), and on 2026-12-12 `https://csprbridge.com` answered HTTP 301 with `Location: https://astralbeam.io/`.

- On 2026-12-12 `dev.astralbeam.io` appeared in the app only in the entry file's table mapping host names to error-reporting environments ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), read 2026-12-12), and `https://dev.astralbeam.io/` answered HTTP 410.

- The app's Terms of Service page is MAKE Technology, LLC's general terms, "Date of Last Revision: July 15, 2025", covering "CSPR.live, CasperWallet.io, CSPR.studio, CSPR.market, CSPR.name, CSPR.cloud, CSPR.trade, and CSPR.click"; "AstralBeam" appears only in the page title and "bridge" not at all ([testnet app, Terms of Service](https://testnet.astralbeam.io/assets/index-BviJALpk.js), read 2026-12-12).

- The app's Privacy Policy, "Last Updated: December 10, 2025", is MAKE Technology LLC's policy for its Casper Wallet and CSPR.* services, with two paragraphs on the bridge: "On the AstralBeam bridge app, Google Analytics is on by default." (it can be turned off in Cookie settings), and "The bridge app also uses Sentry for error reporting, sampled performance tracing and session replay to investigate reliability problems. This is separate from optional Google Analytics and is not controlled by the analytics consent setting." ([testnet app, Privacy Policy](https://testnet.astralbeam.io/assets/index-C9SjFO_a.js), read 2026-12-12).

- On 2026-12-12 the app footer's version line read "AstralBeam Client: v0.3.1 (fc591f1)", built into the footer file as version `0.3.1` and source `fc591f12d92a5abe32a81830019d603910167230` ([testnet app footer](https://testnet.astralbeam.io/assets/BackToTop-1qshft_C.js), read 2026-12-12), and `https://api.testnet.astralbeam.io/api/v1/version` returned `{"success":true,"data":{"component":"api","version":"0.10.1","sourceSha":"6a26f081f7fdbcb3bdc016d60a87f96f9272c3c1"}}`.

## AstralBeam links (checked 2026-12-12)

- Website: [astralbeam.io](https://astralbeam.io/). Public testnet playbook: [astralbeam.io/testnet-playbook](https://astralbeam.io/testnet-playbook).

- Testnet app: [testnet.astralbeam.io](https://testnet.astralbeam.io/), with the pages Beam (`/`), Activity (`/transactions`, and one transfer at `/transactions/` followed by its id), Status (`/status`), Limits and transfer status (`/limits`), Faucet (`/faucet`), How beaming works (`/how-it-works`), Terms of Service (`/terms-of-service`) and Privacy Policy (`/privacy-policy`) ([testnet app entry file](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js), read 2026-12-12).

- Documentation: [docs.astralbeam.io](https://docs.astralbeam.io/), and its [llms.txt](https://docs.astralbeam.io/llms.txt) index (48 pages on 2026-12-12). Appending `.md` to a page's URL returns it as markdown, which is the form the llms.txt links.

- Documentation MCP server: `https://docs.astralbeam.io/~gitbook/mcp`. On 2026-12-12 it answered an MCP `initialize` POST, with no key, as "AstralBeam Docs MCP Server" version 0.30.0, and listed four tools: `searchDocumentation`, `getPage`, `askQuestion` and `sendFeedback`. Its tools search and answer from the documentation, so they carry the documentation's audit and fee wording described above.

- Public testnet API: `https://api.testnet.astralbeam.io/api/v1`, documented in [API Overview](https://docs.astralbeam.io/api-reference/api-reference), which says "The public API does not require authentication." It also serves read-only sCSPR endpoints under `/api/v1/liquid-staking/` ([Liquid Staking](https://docs.astralbeam.io/api-reference/liquid-staking)).

- Audit report: `https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf`; Halborn's page: `https://www.halborn.com/audits/casper-association/cspr--evm-bridge-00390b` (HTTP 200 on 2026-12-12; see the audit section).

- Community, from the site footer ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12): X `https://x.com/AstralBeam_io`, Telegram `https://t.me/astralbeam_io`, GitHub `https://github.com/make-software` (labelled "MAKE on GitHub"), and a link labelled "24/7 support" to `https://t.me/CSPRhub`. The documentation gives `support@astralbeam.io` ([FAQ](https://docs.astralbeam.io/using-astralbeam/faq)) and, for security reports, `security@astralbeam.io` ([Audits](https://docs.astralbeam.io/security/audits)); its Contributing page gives `security@cspr.rad` instead, an address that cannot receive mail (Corrections, item 5).

- **Not the same thing:** astralbeam.ai. The GitHub repository `AstralBeamAI/astralbeam` describes itself as "Add an agent to your app in minutes" with the homepage `https://astralbeam.ai` (GitHub API, 2026-12-12). Nothing read for this guide connects it to the bridge.

## Corrections: AstralBeam pages that are out of date

As of 2026-12-12, five statements in the AstralBeam documentation are contradicted by AstralBeam's own sites, by what they link to, or by the public registries named below.

1. **The audit is "in progress".** [Audits](https://docs.astralbeam.io/security/audits) says "Remediation review in progress" and "Link will be published upon completion". The report is published at `https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf`, and its remediation review ended with a third pass at a revision the report marks 2026-08-07 ([report, p. 7](https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf#page=7), read 2026-12-12).

2. **The bridge is at astralbeam.io.** The Quick Start says "Navigate to astralbeam.io in your browser." ([Quick Start](https://docs.astralbeam.io/getting-started/user-guide)) and the Security Model says "Always access the bridge at astralbeam.io" ([Security Model](https://docs.astralbeam.io/security/security)). astralbeam.io serves the marketing site, whose "Start beaming on Testnet" button links to `https://testnet.astralbeam.io` ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12); the documentation's own Introduction gives that address: "Access the public testnet at: https://testnet.astralbeam.io" ([Introduction](https://docs.astralbeam.io/)).

3. **A Casper-to-EVM transfer costs about 2.5 CSPR.** The fee table on [Bridging Casper to EVM](https://docs.astralbeam.io/using-astralbeam/bridging-casper-to-evm) omits the 50 CSPR bridge fee that the FAQ, the live API and the app's error 60035 all stated on 2026-12-12, and that the app's How beaming works page says is "paid on top, in CSPR"; so does the [Quick Start](https://docs.astralbeam.io/getting-started/user-guide)'s Fees section, which lists only the EVM-side fees (previous section).

4. **The code is public.** The Architecture Overview says "Open Source: All code publicly available" ([Architecture Overview](https://docs.astralbeam.io/for-developers/architecture)), and the Introduction says "This project is licensed under the MIT License." ([Introduction](https://docs.astralbeam.io/)). On 2026-12-12 the GitHub API answered HTTP 404 for `make-software/astralbeam-core` (the repository the documentation tells developers to clone, [Local Development](https://docs.astralbeam.io/for-developers/local-development)), `make-software/cspr-bridge` (the repository Halborn's page names) and `make-software/astralbeam-web`, and the npm registry answered 404 for `@astralbeam-io/protocol`, which the documentation itself calls "the private npm package" ([API Ingestion Recovery](https://docs.astralbeam.io/operators/api-ingestion)). The `bridge-cli` tool the operator pages use is built from source: its installation is `cd cli`, `npm install`, `npm run build`, `npm link` ([CLI Overview](https://docs.astralbeam.io/operators/cli-reference)), run inside a clone of `make-software/astralbeam-core` ([Local Setup](https://docs.astralbeam.io/operators/local-setup)). The npm package that is named `bridge-cli` is unrelated: the registry describes it as "A simple CLI for creating your projects", last modified 2022-04-12 (`https://registry.npmjs.org/bridge-cli`, 2026-12-12). Never suggest `npm install bridge-cli` for AstralBeam.

5. **Report vulnerabilities to `security@cspr.rad`.** The [Contributing](https://docs.astralbeam.io/for-developers/contributing) page tells researchers to email `security@cspr.rad` "or use GitHub Security Advisories". `rad` is not a top-level domain: it is not in IANA's list of top-level domains (`https://data.iana.org/TLD/tlds-alpha-by-domain.txt`, version 2026121100), and on 2026-12-12 a DNS lookup of `cspr.rad` answered that the domain does not exist, so mail to that address cannot be delivered. The repositories the documentation names answered 404 (item 4), so there is no public repository to open an advisory on. The [Audits](https://docs.astralbeam.io/security/audits) page gives `security@astralbeam.io`.

## What nobody has published about AstralBeam

An honest refusal beats a guess. As of 2026-12-12 none of the following appeared on astralbeam.io, testnet.astralbeam.io, docs.astralbeam.io or in the audit report, and none should be answered from memory:

- **A mainnet date more precise than "Q4 2026"**, or any mainnet date in the documentation.

- **Mainnet contract addresses** on any chain, Casper or EVM.

- **The mainnet network list.** The roadmap says "all supported chains" ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12); the documentation says only that Robinhood Chain mainnet support is planned, and its operator pages describe which mainnet chains the software can follow, not which the bridge will run on.

- **Mainnet fees, limits and liquidity.** The 50 CSPR, 0.0001 ETH and 2.5 POL fees above are testnet values read on 2026-12-12. The documentation says the Casper fee is adjustable by the admin up to a 10,000 CSPR ceiling ([Casper TokenFactory](https://docs.astralbeam.io/smart-contracts/casper-token-factory)). It says every route has a minimum and a maximum per transfer and that large transfers wait a set time before release, but gives no values ([Transfer Limits and Status](https://docs.astralbeam.io/using-astralbeam/transfer-limits-and-status), [EVM MultiSigLocker](https://docs.astralbeam.io/smart-contracts/evm-locker)); "Minimum 1 USDC" and "Maximum 5,000 USDC per transfer" on that page are examples of the app's wording, not published limits.

- **Anything about a token beyond the roadmap row**: its name, ticker, supply, allocation, price, chain, exact date, eligibility, airdrop or points. Nothing says whether testnet activity will count for anything; the playbook says testnet assets have "no real-world value" ([site bundle](https://astralbeam.io/assets/index-qf-y-adH.js), read 2026-12-12).

- **AstralYield's "10%+"**: its source, the staking provider behind it, or its risks. **AstralIntents**: any specification.

- **The compliance rails**: any specification, contract, standard version or integration partner for ERC-3643 or the T-REX Ledger, any link between the documentation's ERC-7786 gateway and the T-REX Ledger, or who operates the T-REX Ledger.

- **Who issues sCSPR.** On 2026-12-12 AstralBeam's API named it "Staked CSPR" and its documentation called it "Casper's liquid staking token" and documented read-only endpoints for its contract's state and yield; no AstralBeam source named the issuer. The guide [Liquid staking and DeFi on Casper](casper-liquid-staking-and-defi.md) in this repository answers that from the `StakedCSPR` contract's source and mainnet state, and identifies the Casper hash in AstralBeam's token list as the testnet sCSPR contract.

- **Review of code written after the audit**, a second auditor, a bug bounty or insurance. The report, as read on 2026-12-12, itself lists code it did not review.

- **Who runs the relayers.** The documentation says "AstralBeam uses a federated model with 5 independent relayers operated by different entities" with a 3-of-5 threshold, and "Relayers are operated by trusted entities in the Casper ecosystem" ([FAQ](https://docs.astralbeam.io/using-astralbeam/faq)); it names none of them.

- **The source code.** The repositories and the package named in the documentation answered 404 (Corrections, item 4).

- **How Casper Association and MAKE divide responsibility for AstralBeam.** On 2026-12-12 the audit report and Halborn's page named Casper Association as the client and the sites credited MAKE Technology LLC; no page read here explains the relationship.

- **Terms of service written for AstralBeam.** On 2026-12-12 the testnet app linked MAKE's general terms, which do not mention the bridge; its Privacy Policy mentions the bridge app only for analytics and error reporting.

## Sources for this AstralBeam guide

Website, content-addressed, read 2026-12-12 (the SHA-256 digests let a reader tell whether a later copy is the same file):
- `https://astralbeam.io/`: the HTML shell, 2,513 bytes, SHA-256 `85b63ebcc495b9a27b478017d3bdbbdc15fc7fd5ca0fa126cb2ae691fce37d96`, `Last-Modified: Mon, 23 Nov 2026 23:16:16 GMT`. `https://astralbeam.io/testnet-playbook`: 2,684 bytes, SHA-256 `905ad271cbe87a80028f0ecece0e7d61df759ff4ac672979f206f4b4f9f601b1`.
- [`https://astralbeam.io/assets/index-qf-y-adH.js`](https://astralbeam.io/assets/index-qf-y-adH.js): 802,824 bytes, SHA-256 `74cd4942339bc4ea71ab689322dd46042d617487657a1794eab4643aebe1d4c2`. It holds the text of the pages: the home page, the roadmap, the audit card, the footer and the playbook.

Website, superseded, read 2026-09-23 and cited only for what the site said that day:
- [`https://astralbeam.io/assets/index-DSzftkm_.js`](https://astralbeam.io/assets/index-DSzftkm_.js): 802,843 bytes, SHA-256 `286ccd4e889b02d33d49769ad1e422ea560774543052f607b0188e2df715e586`. On 2026-12-12 this URL answered HTTP 200 with the current HTML shell, not this file.

Testnet app, content-addressed, read 2026-12-12:
- `https://testnet.astralbeam.io/`: the HTML shell, 2,701 bytes, SHA-256 `cd74d0f396a1772a8712d92b3ec007ec785420704da47d96f5e896a037b92768`, `Last-Modified: Tue, 10 Nov 2026 04:09:15 GMT`.
- [`config.f97065e8.js`](https://testnet.astralbeam.io/config.f97065e8.js) (1,151 bytes, SHA-256 `f97065e8ad8a753948e5520e56b6deba2a0f661eb3741bc4e2671464d941a6ec`), the runtime config.
- [`assets/index-Dygo3rxV.js`](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js) (55,158 bytes, `46f620d14b6ba5511d0e391273be04676dc39208efb4e950763b5ef55e7f2b6f`), the entry file, and its source map [`index-Dygo3rxV.js.map`](https://testnet.astralbeam.io/assets/index-Dygo3rxV.js.map) (231,095 bytes, `b169d808d085fa72ce48762f0b222e6d37f9d5635225a11c3f7aba9ef83ec101`).
- [`assets/index-Dp_vsFOs.js`](https://testnet.astralbeam.io/assets/index-Dp_vsFOs.js), the Beam page (72,662 bytes, `1b546b2d054396f983965719a376b64aef373807a9d2aaf6beea67fcf2a76a53`); [`assets/index-B8AZraFx.js`](https://testnet.astralbeam.io/assets/index-B8AZraFx.js), How beaming works (11,721 bytes, `e015db4d23c6674e4376f44e3e81328bbbd06058a5af3ca1af64ec576a0d8646`); [`assets/index-DKyvND1x.js`](https://testnet.astralbeam.io/assets/index-DKyvND1x.js), Faucet (8,941 bytes, `77b8266d73090f7d555264c8e3a99ace9eb459f5d9bb469d7683c162791ac65b`).
- [`assets/index-BviJALpk.js`](https://testnet.astralbeam.io/assets/index-BviJALpk.js), Terms of Service (99,325 bytes, `b26a50fdbb8b09acde48194a31df1dae966b18cddf805e51d641b3f2622945d4`); [`assets/index-C9SjFO_a.js`](https://testnet.astralbeam.io/assets/index-C9SjFO_a.js), Privacy Policy (38,417 bytes, `2cb2dd6ac1c5070f8919a9f31179bb264961383f2dcc35e03ea3e8da5d63e6d1`); [`assets/BackToTop-1qshft_C.js`](https://testnet.astralbeam.io/assets/BackToTop-1qshft_C.js), the footer (21,993 bytes, `e1927b0dffe2341839ceedd27a4c32b52d36645688d3528f4967f1399ca7c0b7`).

The audit report, served under a fixed name, read 2026-12-12:
- `https://astralbeam.io/audit/halborn-cspr-evm-bridge-ssc.pdf`: 15,893,538 bytes, 172 pages, SHA-256 `28e4b0d2882d86aaebe360f403dda1ffe61ce71238bd36acd9796125efd274bc` (the same file as on 2026-09-23), `Last-Modified: Mon, 23 Nov 2026 23:16:16 GMT`. Page numbers above are the PDF's page positions.

Documentation pages, fetched 2026-12-12 (newest sitemap edit 2026-12-09): [Introduction](https://docs.astralbeam.io/), [Quick Start](https://docs.astralbeam.io/getting-started/user-guide), [Bridging Casper to EVM](https://docs.astralbeam.io/using-astralbeam/bridging-casper-to-evm), [Supported Networks](https://docs.astralbeam.io/using-astralbeam/supported-networks), [Supported Tokens](https://docs.astralbeam.io/using-astralbeam/supported-tokens), [Getting Testnet Tokens](https://docs.astralbeam.io/using-astralbeam/getting-testnet-tokens), [Transfer Limits and Status](https://docs.astralbeam.io/using-astralbeam/transfer-limits-and-status), [FAQ](https://docs.astralbeam.io/using-astralbeam/faq), [Security Model](https://docs.astralbeam.io/security/security), [Audits](https://docs.astralbeam.io/security/audits), [Architecture Overview](https://docs.astralbeam.io/for-developers/architecture), [Local Development](https://docs.astralbeam.io/for-developers/local-development), [Contributing](https://docs.astralbeam.io/for-developers/contributing), [API Overview](https://docs.astralbeam.io/api-reference/api-reference), [Build identity](https://docs.astralbeam.io/api-reference/api-reference/api-version), [Liquid Staking](https://docs.astralbeam.io/api-reference/liquid-staking), [Contract Overview](https://docs.astralbeam.io/smart-contracts/contracts), [EVM MultiSigLocker](https://docs.astralbeam.io/smart-contracts/evm-locker), [Casper TokenFactory](https://docs.astralbeam.io/smart-contracts/casper-token-factory), [Configuration](https://docs.astralbeam.io/operators/configuration), [API Ingestion Recovery](https://docs.astralbeam.io/operators/api-ingestion), [CLI Overview](https://docs.astralbeam.io/operators/cli-reference), [Local Setup](https://docs.astralbeam.io/operators/local-setup), [Glossary](https://docs.astralbeam.io/reference/glossary); the [llms.txt](https://docs.astralbeam.io/llms.txt) index and the [page sitemap](https://docs.astralbeam.io/sitemap-pages.xml). The match counts above were made over the markdown of all 48 pages the llms.txt lists, fetched 2026-12-12.

Live, unpinnable, read 2026-12-12; every figure taken from these is dated in the text above:
- `https://api.testnet.astralbeam.io/api/v1/chains`, `/api/v1/tokens`, `/api/v1/stats/bridge-fee` and `/api/v1/version` (`/api/v1/tokens` and `/api/v1/stats/bridge-fee` also on 2026-09-23, for the two earlier values given above).
- `https://docs.astralbeam.io/~gitbook/mcp` (`initialize` and `tools/list`).
- `https://csprbridge.com` (HTTP 301 to `https://astralbeam.io/`), `https://dev.astralbeam.io/` (HTTP 410), and Halborn's audit page (HTTP 200, 2,091,029 bytes).
- The GitHub API for `make-software/astralbeam-core`, `make-software/cspr-bridge`, `make-software/astralbeam-web` and `AstralBeamAI/astralbeam`, and the npm registry for `@astralbeam-io/protocol` and `bridge-cli`.
- IANA's list of top-level domains, `https://data.iana.org/TLD/tlds-alpha-by-domain.txt` (version 2026121100), and a DNS lookup of `cspr.rad`.
